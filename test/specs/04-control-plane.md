# Control Plane

The orchestrator service. Runs a background scheduler that polls for pending tasks and triggers agents. Provides a callback endpoint for agents to report execution status. Accesses PostgreSQL directly (no API calls).

**Internal port**: 8000  
**Host port**: 8401  
**Tech stack**: FastAPI, SQLAlchemy, psycopg2, httpx, jsonschema

---

## 1. Health

### GET /health

Returns service health including scheduler status.

**Response: 200 OK**
```json
{
  "status": "ok",
  "scheduler": "running"
}
```

**Response: 503 Service Unavailable**
```json
{
  "status": "degraded",
  "database": "unavailable",
  "scheduler": "stopped"
}
```

Checks database connectivity via `SELECT 1`. Reports scheduler status as `"running"` or `"stopped"`.

---

## 2. Agent Callback Endpoint

### POST /submissions/{submission_id}/status

Agent callback for reporting progress, completion, or failure. **Any successful call refreshes the lease** (`lease_expiry_ts = now() + lease_duration_seconds`).

#### Request Schema

```json
{
  "status": "running" | "completed" | "failed",
  "progress": { "percentage": 0-100, "message": "string" },
  "result": { ... },
  "error": { ... },
  "retry": true | false
}
```

**Field exclusivity rules (validated on request):**

| Status | Required Fields | Forbidden Fields |
|---|---|---|
| `running` | `progress` (optional) | `result`, `error`, `retry` |
| `completed` | `result` | `progress`, `error`, `retry` |
| `failed` | `error`, `retry` (optional) | `progress`, `result` |

#### 2.1 Progress Update

**Request:**
```json
{
  "status": "running",
  "progress": {
    "percentage": 45,
    "message": "Analyzing code structure..."
  }
}
```

**Response: 200 OK**
```json
{
  "acknowledged": true,
  "lease_expiry_ts": "2026-03-31T10:05:45Z"
}
```

**Side effects:**
- Updates `progress_percentage` and `progress_message` in DB.
- Refreshes `lease_expiry_ts = now() + lease_duration_seconds`.

#### 2.2 Completion

**Request:**
```json
{
  "status": "completed",
  "result": {
    "summary": "Code review complete.",
    "issues": [
      {"line": 2, "severity": "warning", "message": "Use 4-space indentation"}
    ]
  }
}
```

**Validation**: If the task definition has a `completion_schema`, the control plane validates `result` against it using `jsonschema`. Returns 422 `RESULT_SCHEMA_VALIDATION_ERROR` if the result doesn't match.

**Response: 200 OK**
```json
{
  "acknowledged": true
}
```

**Side effects:**
- Updates submission: `status="completed"`, `result={...}`, `completed_at=now()`, `progress_percentage=100`.

#### 2.3 Failure

**Request:**
```json
{
  "status": "failed",
  "error": {
    "message": "Sandbox connection timed out"
  },
  "retry": true
}
```

**Validation**: If the task definition has a `failure_schema`, the control plane validates `error` against it using `jsonschema`. Returns 422 `RESULT_SCHEMA_VALIDATION_ERROR` if the error doesn't match.

The `error` field is a structured JSON object. At minimum it should contain a `message` key. Additional fields may be included per the task's `failure_schema`.

**Response: 200 OK (will retry)**
```json
{
  "acknowledged": true,
  "will_retry": true,
  "retry_count": 1,
  "next_retry_ts": "2026-03-31T10:06:50Z"
}
```

**Response: 200 OK (terminal failure)**
```json
{
  "acknowledged": true,
  "will_retry": false
}
```

**Retry logic:**
- If `retry: true` and `retry_count < max_retries`: submission returns to `pending` with computed `next_retry_ts`.
- If `retry: true` but `retry_count >= max_retries`: submission goes to `failed` (terminal). Error set to `{"message": "Max retries exceeded. Last error: {original_message}"}`.
- If `retry: false` (or omitted): submission goes to `failed` (terminal) immediately.

#### Error Responses

**404 NOT_FOUND** — submission not found

**409 INVALID_STATUS_TRANSITION** — submission already in terminal state
```json
{
  "error": {
    "code": "INVALID_STATUS_TRANSITION",
    "message": "Submission 'sub_01' is already in status 'completed'"
  }
}
```

**409 LEASE_EXPIRED** — agent's lease has expired
```json
{
  "error": {
    "code": "LEASE_EXPIRED",
    "message": "Lease for submission 'sub_01' expired at 2026-03-31T10:05:00Z"
  }
}
```

**422 RESULT_SCHEMA_VALIDATION_ERROR** — result/error doesn't match schema
```json
{
  "error": {
    "code": "RESULT_SCHEMA_VALIDATION_ERROR",
    "message": "Result validation failed: 'summary' is a required property"
  }
}
```

---

## 3. Scheduler

The scheduler runs as a background async task within the control plane process. It polls PostgreSQL for pending submissions and triggers agents.

### Configuration

| Environment Variable | Default | Description |
|---|---|---|
| `SCHEDULER_ENABLED` | `"true"` | Enable/disable scheduler (case-insensitive) |
| `SCHEDULER_POLL_INTERVAL_SECONDS` | `60` | Seconds between poll cycles |
| `HEALTH_CHECK_TIMEOUT_SECONDS` | `5` | Timeout for liveness checks |
| `CONTROL_PLANE_BASE_URL` | `"http://control-plane:8000"` | Base URL used in callback URLs sent to agents |

### Poll Cycle Algorithm

Each cycle runs sequentially (no overlap with previous cycle):

```
1. Process pending submissions:
   a. Query DB for submissions WHERE status='pending'
      AND (next_retry_ts IS NULL OR next_retry_ts <= now())
   b. For each pending submission:
      i.   Look up task_definition → find agent (via agent_id)
      ii.  Check agent liveness: GET {agent.base_url}/health
           - Timeout: HEALTH_CHECK_TIMEOUT_SECONDS (default 5s)
           - If not 200: skip this submission, will retry next cycle
      iii. If task has sandbox_requirements (non-empty list):
           - Query all sandboxes whose capabilities are a superset of requirements
           - Check liveness of each matching sandbox: GET {sandbox.base_url}/health
           - Collect all reachable sandboxes into a list
           - If no reachable sandboxes: skip, will retry next cycle
      iv.  Update submission in DB:
           - status = "running"
           - agent_id = agent.id
           - started_at = now()
           - lease_expiry_ts = now() + task_def.lease_duration_seconds
      v.   POST {agent.base_url}/tasks/{task_type}/trigger with payload:
           {
             "submission_id": "sub_...",
             "input": { ... },
             "callback_url": "{CONTROL_PLANE_BASE_URL}/submissions/{id}/status",
             "lease_duration_seconds": 300,
             "sandboxes": [ { "sandbox_id": "...", "base_url": "...", "capabilities": [...] } ]
           }
      vi.  If agent returns 202: task is running, move to next
      vii. If agent returns 409: handle rejection (see below)

2. Sweep expired leases:
   a. Query for submissions WHERE status='running' AND lease_expiry_ts < now()
   b. For each expired submission:
      - Atomic DB update: UPDATE ... WHERE status='running' AND lease_expiry_ts < now()
        (prevents race with agent callback that may have already updated status)
      - Treat as retryable failure: apply retry policy
```

### Sandbox Matching

For a task with `sandbox_requirements: ["python3", "network_access"]`, the scheduler finds sandboxes whose capabilities are a **superset** of the requirements. The matching is done via SQL query against the `sandbox_capabilities` table, grouping by sandbox and checking that the count of matching capabilities equals the requirements count.

### Trigger Rejection Handling

When the agent returns 409:

```json
{
  "error": {
    "code": "TASK_NOT_ACCEPTED",
    "message": "Agent at maximum concurrent task capacity"
  },
  "retry": true
}
```

- Extract `retry` flag from response body (defaults to `true` if missing).
- Apply retry policy: increment `retry_count`, compute `next_retry_ts`, reset to `pending`.
- If `retry: false` or max retries exceeded: set to `failed`.

### Sequential Execution

A new poll cycle does not start until the previous one completes. If a cycle takes longer than `SCHEDULER_POLL_INTERVAL_SECONDS`, the next cycle starts immediately after with no overlap.

### Startup Recovery

On startup, the first poll cycle detects running submissions with expired leases and applies the retry policy. This handles recovery from control plane restarts.

---

## 4. Endpoint Summary

| Method | Path | Called By | Description |
|---|---|---|---|
| `GET` | `/health` | Infrastructure | Liveness check with scheduler status |
| `POST` | `/submissions/{submission_id}/status` | Agent | Callback for progress, completion, or failure |
