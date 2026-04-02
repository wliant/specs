# Design Decisions

Consolidated architecture decision records. Decisions marked **superseded** are included for historical context — the replacement decision reflects the current system.

---

## Decision Index

| # | Decision | Status |
|---|---|---|
| 001 | JSON Schema for task input specification | **Active** |
| 002 | Task type globally unique across agents | **Active** |
| 003 | DB-driven work queue for task execution | **Active** |
| 004 | No claimed state in submission lifecycle | **Active** |
| 005 | Lease mechanism with callback-based renewal | **Active** |
| 006 | Heartbeat-based agent/sandbox availability | **Superseded** by 015, 016 |
| 007 | Retry policy defined per task type | **Active** |
| 008 | Control plane passes sandbox info to agent | **Superseded** by 017 |
| 009 | Agent manages sandbox session, sandbox self-cleans | **Active** |
| 010 | Control plane has direct database access | **Active** |
| 011 | Web communicates only with API service | **Active** |
| 012 | No explicit agent/sandbox deregistration | **Superseded** by 015 |
| 013 | Standardized error response format | **Active** |
| 014 | MVP scope boundaries | **Active** |
| 015 | Pull-based service discovery | **Active** (replaces 006, 012) |
| 016 | On-demand liveness checks replace heartbeats | **Active** (replaces 006) |
| 017 | Agent selects sandbox from provided list | **Active** (replaces 008) |

---

## Active Decisions

### ADR-001: JSON Schema for Task Input Specification

**Decision**: Use a restricted subset of JSON Schema (draft 2020-12) with flat properties only to define task inputs.

**Rationale**: Leverages the existing JSON Schema ecosystem (validators, form renderers) rather than inventing a custom format. The restricted subset (no nesting, no `$ref`, no `allOf`/`anyOf`/`oneOf`) keeps the form renderer simple while covering all MVP input patterns. Property order in the schema controls field order in the UI.

**Supported types**: `string`, `string+textarea`, `number`, `integer`, `boolean`, `string+enum`, `array` of primitives.

---

### ADR-002: Task Type Globally Unique Across Agents

**Decision**: Each `task_type` belongs to exactly one agent. Registering a conflicting task type returns 409 Conflict.

**Rationale**: Eliminates routing ambiguity — the scheduler always knows which agent handles a task type. Load balancing is achieved via agent replica scaling (multiple pods behind one URL), not duplicate task type registrations. Simpler data model and scheduler logic.

---

### ADR-003: DB-Driven Work Queue for Task Execution

**Decision**: The API writes submissions to PostgreSQL. The control plane scheduler polls the database for pending tasks at a configurable interval (default: 60 seconds). No message broker.

**Rationale**: Uses existing PostgreSQL infrastructure with no new dependencies. Crash-recoverable: on restart, the control plane detects stuck `running` tasks via lease expiry. Natural backpressure via N tasks per cycle. Polling latency up to 60s is acceptable for MVP. PostgreSQL `LISTEN/NOTIFY` can optimize later if needed.

---

### ADR-004: No Claimed State in Submission Lifecycle

**Decision**: Submissions go directly from `pending` to `running`. No intermediate `claimed` state.

**Rationale**: Fewer states means simpler logic in the scheduler, UI, and monitoring. The lease mechanism already handles the case where an agent doesn't respond — the lease expires and the task retries. The `agent_id` field provides observability into which agent is working on a task.

---

### ADR-005: Lease Mechanism with Callback-Based Renewal

**Decision**: Running submissions track `lease_expiry_ts`. Every callback (progress, completion, failure) resets the lease to `now() + lease_duration_seconds`. Lease duration is configurable per task type (default: 300s).

**Rationale**: Agents sending progress updates naturally keep the lease alive with no extra work. Long tasks without progress milestones must call the status endpoint periodically. Lease expiry is treated as a retryable failure. Per-task-type duration enables short leases for quick tasks and long leases for long tasks.

---

### ADR-007: Retry Policy Defined Per Task Type

**Decision**: Each task definition includes a `retry_policy` with `max_retries`, `strategy` (fixed/exponential), `base_delay_seconds`, and `max_delay_seconds`. The control plane computes retry timing. Agents signal `retry: true/false` in failure callbacks.

**Rationale**: Different task types have different failure characteristics (a network-dependent task fails differently from a CPU-bound one). The policy lives with the task definition because the agent author knows the task best. The control plane owns the scheduling. `retry: false` bypasses the policy for non-retryable failures.

---

### ADR-009: Agent Manages Sandbox Session, Sandbox Self-Cleans

**Decision**: The agent creates sessions (`POST /sessions`), executes commands, and may optionally destroy sessions. The sandbox auto-destroys sessions after an inactivity timeout (default: 300s).

**Rationale**: Keeps the control plane focused on scheduling, not session lifecycle. Agents have full control over sandbox usage patterns. Self-cleanup handles the crash case: if the agent dies, the session times out and resources are freed. No need for the control plane to track sessions.

---

### ADR-010: Control Plane Has Direct Database Access

**Decision**: The control plane connects to PostgreSQL directly for both reads and writes. The API service has no internal endpoints.

**Rationale**: Eliminates HTTP overhead on the scheduler's critical path (polling every 60s, status updates on trigger/callback). Removes an entire category of internal API endpoints. Both services share the same DB schema; consistency is enforced at the database level. The API focuses on web-facing operations; the control plane on orchestration.

---

### ADR-011: Web Communicates Only with API Service

**Decision**: The web frontend talks only to the API service. The API exposes all needed data endpoints.

**Rationale**: Single point of contact simplifies CORS, networking, and error handling. Agent/sandbox data is in the shared database, so the API can serve it directly. Avoids exposing the control plane to external traffic.

---

### ADR-013: Standardized Error Response Format

**Decision**: All services use the error envelope `{"error": {"code": "ERROR_CODE", "message": "..."}}`. Codes are UPPER_SNAKE_CASE (machine-readable). Messages are human-readable.

**Rationale**: Consistent parsing logic across all clients. Machine-readable `code` enables programmatic error handling (e.g., the web frontend checks `code` to decide what to display). Human-readable `message` aids debugging and user-facing error display.

---

### ADR-014: MVP Scope Boundaries

**Decision**: The MVP includes JSON Schema forms, task submission, DB-driven scheduler, async agent trigger + callback, lease mechanism, retry with policy, progress reporting, agent-managed sandbox sessions, and freeform JSON results.

**Deferred**: Authentication/authorization, streaming results (WebSocket/SSE), task cancellation, multiple agents per task type (load balancing), file uploads, conditional fields (`if/then/else`), nested objects in input schema.

**Rationale**: MVP runs on a trusted internal network (no auth needed). Polling is sufficient (streaming adds complexity). Single agent with replica scaling is sufficient. Flat input properties cover MVP use cases.

---

### ADR-015: Pull-Based Service Discovery

**Decision**: Admins configure agents/sandboxes through the API by providing `name` + `base_url`. The API fetches `GET /manifest` to discover capabilities. IDs are auto-generated (`agt_`/`sbx_` + ULID). Explicit add/remove replaces implicit heartbeat-based registration.

**Replaces**: ADR-006 (heartbeat-based availability), ADR-012 (no explicit deregistration).

**Rationale**: Gives admins explicit control over configured services. Works naturally with Kubernetes services (one URL, many pods). The manifest endpoint keeps capability declaration on the service side. Explicit add/remove is easier to observe and debug than heartbeat timeout.

---

### ADR-016: On-Demand Liveness Checks Replace Heartbeats

**Decision**: The scheduler calls `GET /health` on agents and sandboxes before each trigger attempt. No push-based heartbeats. Capacity is handled via agent rejection (409 `TASK_NOT_ACCEPTED`) rather than availability flags.

**Replaces**: ADR-006 (heartbeat-based availability).

**Rationale**: Eliminates all push-based communication from agents/sandboxes (except status callbacks during task execution). Uses the standard liveness probe pattern (Docker, Kubernetes). The cost of a wasted trigger attempt (agent alive but busy) is low compared to the complexity of tracking availability state.

---

### ADR-017: Agent Selects Sandbox from Provided List

**Decision**: The scheduler passes all matching, reachable sandboxes to the agent in the trigger payload. The agent iterates through the list, attempting to create a session on each. If all fail, the agent reports a retryable failure.

**Replaces**: ADR-008 (control plane selects single sandbox).

**Rationale**: Moves sandbox selection to the agent, which has direct knowledge of reachability at execution time. Provides natural fallback: if one sandbox is at capacity, the agent tries the next without a full scheduler retry cycle. Eliminates the need for the control plane to track sandbox capacity.

---

## Superseded Decisions (Historical)

### ADR-006: Heartbeat-Based Availability (Superseded)

Originally, agents sent `POST /agents/{id}/heartbeat` with `{can_accept_task: bool}` every 30s, and sandboxes sent similar heartbeats. Timeout was 120s. This was replaced by pull-based discovery (ADR-015) and on-demand liveness checks (ADR-016).

### ADR-008: Control Plane Passes Single Sandbox (Superseded)

Originally, the control plane selected a single sandbox and passed it in the trigger payload as a `sandbox` object. This was replaced by passing a list of all matching sandboxes (ADR-017), letting the agent select.

### ADR-012: No Explicit Deregistration (Superseded)

Originally, there was no way to remove agents/sandboxes — they were implicitly unavailable after heartbeat timeout. This was replaced by explicit add/remove via the API (ADR-015).
