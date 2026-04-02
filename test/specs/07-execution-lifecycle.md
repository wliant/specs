# Execution Lifecycle

Defines what happens after a task submission is created: scheduling, agent triggering, lease management, retries, progress reporting, and sandbox session lifecycle.

---

## 1. State Machine

```
                  ┌─────────────────────────────────┐
                  │          retry                   │
                  │   (retry_count < max_retries)    │
                  ▼                                  │
┌─────────┐   trigger   ┌─────────┐             ┌───┴───┐
│ pending  │ ─────────►  │ running │ ──────────► │ failed │
└─────────┘              └─────────┘             └───────┘
                              │
                              │ success
                              ▼
                         ┌───────────┐
                         │ completed │
                         └───────────┘
```

### States

| Status | Description | Key Fields Set |
|---|---|---|
| `pending` | Waiting to be picked up. May have `next_retry_ts` if this is a retry. | `created_at`, possibly `next_retry_ts`, `retry_count` |
| `running` | Agent is actively working. | `agent_id`, `started_at`, `lease_expiry_ts` |
| `completed` | Agent finished successfully. Terminal state. | `result`, `completed_at`, `progress_percentage=100` |
| `failed` | Execution failed and max retries exhausted (or non-retryable). Terminal state. | `error` |

### Transitions

| From | To | Trigger |
|---|---|---|
| `pending` | `running` | Scheduler triggers agent and agent accepts (202) |
| `running` | `completed` | Agent reports success via callback |
| `running` | `failed` | Agent reports non-retryable failure, or max retries exhausted |
| `running` | `pending` | Agent reports retryable failure (retries remain), or lease expires (retries remain) |
| `pending` | `failed` | Agent rejects trigger (409) and max retries exhausted |

---

## 2. Scheduling

The control plane scheduler runs a polling loop against PostgreSQL. See [04-control-plane.md](04-control-plane.md) Section 3 for the full algorithm.

### Trigger Payload

The scheduler sends this to the agent:

```json
{
  "submission_id": "sub_01JQ8XYZABC",
  "input": {
    "language": "python",
    "code": "def hello():\n  print('hello')"
  },
  "callback_url": "http://control-plane:8000/submissions/sub_01JQ8XYZABC/status",
  "lease_duration_seconds": 300,
  "sandboxes": [
    {
      "sandbox_id": "sbx_01JQ8XYZDEF",
      "base_url": "http://sandbox-1:8000",
      "capabilities": ["python3", "filesystem"]
    },
    {
      "sandbox_id": "sbx_02JQ8XYZGHI",
      "base_url": "http://sandbox-2:8000",
      "capabilities": ["python3", "filesystem", "network_access"]
    }
  ]
}
```

The `sandboxes` array contains all configured sandboxes that:
1. Have capabilities that are a **superset** of the task's `sandbox_requirements`.
2. Passed the liveness check (`GET /health` returned 200).

The array is empty `[]` if the task has no sandbox requirements.

---

## 3. Lease Mechanism

Every running task has a lease timer. If the lease expires without any callback, the control plane treats it as a retryable failure.

### How Leases Work

1. When the scheduler triggers an agent, it sets `lease_expiry_ts = now() + lease_duration_seconds`.
2. **Every callback** (progress, completion, or failure) refreshes the lease: `lease_expiry_ts = now() + lease_duration_seconds`.
3. The scheduler's lease expiry sweep checks for `status='running' AND lease_expiry_ts < now()`.
4. Expired leases are treated as retryable failures (apply retry policy).

### Lease Duration

Configured per task type via `lease_duration_seconds` (default: 300 seconds / 5 minutes).

### Keeping Leases Alive

- Agents sending frequent progress updates naturally keep the lease alive.
- Long-running tasks with no intermediate progress should still send periodic progress updates (e.g., `{status: "running", progress: {percentage: 0, message: "Still working..."}}`) to avoid lease expiry.

### Atomic Lease Expiry

The sweep uses an atomic DB update:
```sql
UPDATE task_submissions
SET status = 'pending', ...
WHERE status = 'running' AND lease_expiry_ts < NOW()
```

If the agent's callback already moved the submission to `completed` or `failed`, the update matches zero rows and the sweep safely skips it. This prevents race conditions.

---

## 4. Retry Policy

Retry behavior is defined **per task type** in the task definition.

### Configuration

| Field | Type | Default | Description |
|---|---|---|---|
| `retry_policy.max_retries` | `int` | `3` | Maximum retry attempts. `0` means no retries. |
| `retry_policy.strategy` | `string` | `"exponential"` | `"fixed"` or `"exponential"` |
| `retry_policy.base_delay_seconds` | `int` | `60` | Base delay between retries |
| `retry_policy.max_delay_seconds` | `int` | `3600` | Maximum delay cap (for exponential) |

### Delay Calculation

**Fixed strategy:**
```
delay = base_delay_seconds
```

**Exponential strategy:**
```
delay = min(base_delay_seconds * 2^(retry_count - 1), max_delay_seconds)
```

Example with `base_delay_seconds: 60`, `max_delay_seconds: 3600`:
- Retry 1: 60s
- Retry 2: 120s
- Retry 3: 240s

### Retry Flow

When a retryable failure occurs (agent callback with `retry: true`, agent rejection with `retry: true`, or lease expiry):

```
1. Increment retry_count
2. If retry_count >= max_retries:
   - Set status = "failed"
   - Set error = {"message": "Max retries exceeded. Last error: {last_error_message}"}
   - Terminal state — done.
3. Else:
   - Compute delay from retry_policy
   - Set status = "pending"
   - Set next_retry_ts = now() + delay
   - Clear agent_id, lease_expiry_ts, progress_percentage, progress_message
   - Scheduler picks it up after next_retry_ts
```

### Non-Retryable Failures

If the agent reports failure with `retry: false`, the submission goes directly to `failed` regardless of `retry_count`.

---

## 5. Progress Reporting

Agents report progress via the callback endpoint:

```json
{
  "status": "running",
  "progress": {
    "percentage": 45,
    "message": "Analyzing code structure..."
  }
}
```

- `percentage`: integer 0–100.
- `message`: human-readable status text.
- Both are persisted on the submission and visible in the web UI.
- Each progress update refreshes the lease.
- On completion, `progress_percentage` is automatically set to `100`.

---

## 6. Sandbox Session Lifecycle

When a task requires sandbox capabilities, the agent manages the session.

### Flow

```
1. Scheduler passes list of matching, reachable sandboxes in trigger payload
2. Agent iterates through sandbox list:
   a. POST {sandbox.base_url}/sessions {"capabilities": ["python3", "filesystem"]}
   b. If 201: session created, proceed with this sandbox
   c. If 503 (at capacity) or unreachable: try next sandbox
   d. If all fail: report failure with retry: true (transient)
3. Agent uses sandbox during execution:
   POST {sandbox.base_url}/sessions/{session_id}/exec {"command": "python3 script.py"}
4. Agent completes work and reports result to control plane
5. Sandbox detects session inactivity and cleans up automatically (after 300s default)
6. Agent MAY call DELETE /sessions/{session_id} for immediate cleanup (optional)
```

### Failure Handling

- Failed session initialization is transient. Agent reports with `retry: true`.
- Control plane applies the task's retry policy normally.

---

## 7. End-to-End Example: Happy Path

```
Time  Action
─────────────────────────────────────────────────────────────
0:00  User submits "run_python" task via Web → API creates submission (pending)
      submission: { id: "sub_01", status: "pending", retry_count: 0 }

0:45  Scheduler poll cycle:
      - Finds sub_01 (pending, next_retry_ts is NULL)
      - Looks up run_python → agt_01
      - GET agt_01/health → 200 ✓
      - Task requires ["python3", "filesystem"]
      - Finds 2 matching sandboxes, both healthy
      - Updates sub_01: status="running", agent_id="agt_01", lease_expiry_ts=now()+300
      - POST agt_01/tasks/run_python/trigger {..., sandboxes: [sbx_01, sbx_02]}
      - Agent returns 202 ✓

0:46  Agent creates sandbox session (tries first sandbox)
      POST sbx_01/sessions → 201 { session_id: "sess_abc" }

0:47  Agent reports progress
      POST control-plane/submissions/sub_01/status
      { status: "running", progress: { percentage: 30, message: "Executing code..." } }
      → lease refreshed

0:48  Agent executes code
      POST sbx_01/sessions/sess_abc/exec { command: "python3 user_code.py" }

0:49  Agent reports completion
      POST control-plane/submissions/sub_01/status
      { status: "completed", result: { stdout: "hello\n", exit_code: 0 } }
      → sub_01: status="completed", completed_at=now(), progress_percentage=100

0:54  Sandbox auto-cleans up sess_abc (inactivity timeout)

1:00  Web polls GET /submissions/sub_01 → sees completed with result
```

## 8. End-to-End Example: Retry Scenario

```
Time  Action
─────────────────────────────────────────────────────────────
0:00  Submission created (pending, retry_count: 0)
      retry_policy: { max_retries: 3, strategy: "exponential", base_delay_seconds: 60 }

0:45  Scheduler triggers agent → agent accepts (202)
      Agent tries sandbox-1: POST /sessions → 503 (at capacity)
      Agent tries sandbox-2: POST /sessions → connection refused
      Agent reports failure:
      { status: "failed", error: {"message": "All sandboxes unavailable"}, retry: true }
      → retry_count: 1, delay: 60s
      → status: "pending", next_retry_ts: now() + 60s

1:45  Next scheduler cycle (after next_retry_ts)
      Scheduler triggers agent → agent accepts
      Agent creates session on sandbox-1 ✓
      Agent executes task...
      Agent reports failure:
      { status: "failed", error: {"message": "Execution error"}, retry: true }
      → retry_count: 2, delay: 120s
      → status: "pending", next_retry_ts: now() + 120s

3:45  Next scheduler cycle (after next_retry_ts)
      Scheduler triggers agent → agent accepts
      Agent reports failure again:
      { status: "failed", error: {"message": "Execution timeout"}, retry: true }
      → retry_count: 3, 3 >= max_retries (3)
      → status: "failed", error: {"message": "Max retries exceeded. Last error: Execution timeout"}
      → Terminal state
```
