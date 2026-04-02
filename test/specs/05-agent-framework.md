# Agent Framework

The agent base library (`agent-base/`) provides the HTTP endpoints, task registry, and executor that concrete agent services build on. Concrete agents (e.g., `agent-python-projects/`) install `agent-base` as a dependency and register task handlers.

**Internal port**: 8000  
**Tech stack**: FastAPI, httpx, asyncio

---

## 1. Configuration

| Environment Variable | Default | Description |
|---|---|---|
| `AGENT_NAME` | `""` | Human-readable agent name (returned in manifest) |
| `MAX_CONCURRENT_TASKS` | `1` | Maximum concurrent task executions |

---

## 2. Startup Behavior

On startup, the agent:
1. Creates the FastAPI application.
2. Initializes the `TaskExecutor` with `MAX_CONCURRENT_TASKS` and a shared `httpx.AsyncClient`.
3. Stores the executor on `app.state.executor`.
4. Begins serving requests immediately.

**No outbound calls are made on startup.** The agent is configured by an admin through the API service, which fetches `GET /manifest` to discover task definitions.

---

## 3. Endpoints

### GET /health

**Response: 200 OK**
```json
{
  "status": "ok"
}
```

### GET /manifest

Returns the agent's name and task definitions. Called by the API service when an admin configures this agent.

**Response: 200 OK**
```json
{
  "name": "Python Projects Agent",
  "task_definitions": [
    {
      "task_type": "echo",
      "name": "Echo",
      "description": "Echoes the input back.",
      "input_schema": {
        "type": "object",
        "properties": {
          "message": { "type": "string", "title": "Message" }
        },
        "required": ["message"]
      },
      "completion_schema": {
        "type": "object",
        "properties": {
          "echo": { "type": "object" }
        },
        "required": ["echo"]
      },
      "failure_schema": null,
      "sandbox_requirements": [],
      "retry_policy": {
        "max_retries": 3,
        "strategy": "exponential",
        "base_delay_seconds": 60,
        "max_delay_seconds": 3600
      },
      "lease_duration_seconds": 300
    }
  ]
}
```

**Task definition fields in manifest:**

| Field | Type | Required | Default |
|---|---|---|---|
| `task_type` | `string` | Yes | — |
| `name` | `string` | Yes | — |
| `description` | `string` | Yes | — |
| `input_schema` | `object` | Yes | — |
| `completion_schema` | `object` | No | `null` |
| `failure_schema` | `object` | No | `null` |
| `sandbox_requirements` | `string[]` | No | `[]` |
| `retry_policy` | `object` | No | default policy |
| `lease_duration_seconds` | `int` | No | `300` |

### POST /tasks/{task_type}/trigger

Called by the control plane scheduler to trigger task execution.

**Request:**
```json
{
  "submission_id": "sub_01JQ8XYZABC",
  "input": {
    "message": "hello"
  },
  "callback_url": "http://control-plane:8000/submissions/sub_01JQ8XYZABC/status",
  "lease_duration_seconds": 300,
  "sandboxes": [
    {
      "sandbox_id": "sbx_01JQ8XYZDEF",
      "base_url": "http://sandbox-1:8000",
      "capabilities": ["python3", "filesystem"]
    }
  ]
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `submission_id` | `string` | — | Unique submission ID |
| `input` | `object` | — | Validated user input |
| `callback_url` | `string` | — | Control plane callback URL |
| `lease_duration_seconds` | `int` | `300` | Lease duration (agent should report within this window) |
| `sandboxes` | `array` | `[]` | Matching sandboxes. Empty if no sandbox requirements. |
| `sandboxes[].sandbox_id` | `string` | — | Sandbox identifier |
| `sandboxes[].base_url` | `string` | — | Sandbox base URL |
| `sandboxes[].capabilities` | `string[]` | — | Capabilities on this sandbox |

**Response: 202 Accepted**
```json
{
  "accepted": true
}
```

**Response: 409 Conflict** (retryable rejection)
```json
{
  "error": {
    "code": "TASK_NOT_ACCEPTED",
    "message": "Agent at maximum concurrent task capacity"
  },
  "retry": true
}
```

**Response: 409 Conflict** (non-retryable rejection)
```json
{
  "error": {
    "code": "TASK_NOT_ACCEPTED",
    "message": "Task type 'unknown_type' is not supported by this agent"
  },
  "retry": false
}
```

The `retry` field is a top-level boolean alongside the ADR-013 error envelope (not nested inside `error`).

---

## 4. Task Registry

Task handlers are registered using the `@register_task` decorator.

### Decorator Parameters

| Parameter | Type | Required | Default |
|---|---|---|---|
| `task_type` | `string` | Yes | — |
| `name` | `string` | Yes | — |
| `description` | `string` | Yes | — |
| `input_schema` | `dict` | Yes | — |
| `completion_schema` | `dict` | No | `None` |
| `failure_schema` | `dict` | No | `None` |
| `sandbox_requirements` | `list[str]` | No | `[]` |
| `retry_policy` | `dict` | No | `None` (uses default) |
| `lease_duration_seconds` | `int` | No | `300` |

### Handler Signature

Handlers are async functions with two or three parameters:

**Two-parameter form:**
```python
@register_task(task_type="echo", name="Echo", ...)
async def echo_handler(input: dict, sandboxes: list[SandboxInfo]) -> dict:
    return {"echo": input}
```

**Three-parameter form (with progress callback):**
```python
@register_task(task_type="long_task", name="Long Task", ...)
async def long_handler(input: dict, sandboxes: list[SandboxInfo], progress_callback) -> dict:
    await progress_callback(50, "Halfway done...")
    return {"result": "done"}
```

The executor detects the handler arity using `inspect.signature`. If the handler accepts 3+ parameters, a `progress_callback(percentage: int, message: str)` is injected.

### SandboxInfo Schema

```python
class SandboxInfo:
    sandbox_id: str
    base_url: str
    capabilities: list[str]
```

### Return Value

Handlers return a `dict` which becomes the `result` in the completion callback. If the task definition has a `completion_schema`, the control plane validates this result.

---

## 5. Task Executor

The `TaskExecutor` manages concurrent task execution with atomic capacity tracking.

### Constructor

| Parameter | Default | Description |
|---|---|---|
| `max_concurrent` | `1` | Maximum concurrent tasks |
| `http_client` | `None` | Shared `httpx.AsyncClient` (created if not provided) |

### Capacity Management

- `can_accept_task() -> bool`: Returns `True` if `active_tasks < max_concurrent`.
- `try_acquire() -> bool`: Atomically increments `active_tasks` under `asyncio.Lock`. Returns `False` if at capacity.
- `release()`: Decrements `active_tasks` under lock.

### Execution Flow

When `execute(task_type, request)` is called:

1. Look up handler in task registry by `task_type`.
2. If handler accepts 3 parameters: create a `progress_callback` that posts to `callback_url`.
3. Call handler with `(input, sandboxes)` or `(input, sandboxes, progress_callback)`.
4. On success: post completion callback with `{status: "completed", result: {...}}`.
5. On `TaskError`: post failure callback with `{status: "failed", error: error_data, retry: retry_flag}`.
6. On unhandled exception: post failure callback with `{status: "failed", error: {"message": str(exc)}, retry: true}`.
7. Always: call `release()` to free capacity.

### TaskError Exception

Allows handlers to raise structured error data:

```python
class TaskError(Exception):
    def __init__(self, message: str, error: dict = None, retry: bool = True):
        self.error_data = error or {"message": message}
        if "message" not in self.error_data:
            self.error_data["message"] = message
        self.retry = retry
```

### Callback Reporting

The executor posts callbacks to the control plane using `_report_status(callback_url, payload)`. The payload follows the `CallbackRequest` schema:

```json
{
  "status": "running" | "completed" | "failed",
  "progress": { "percentage": 45, "message": "..." },
  "result": { ... },
  "error": { ... },
  "retry": true | false
}
```

---

## 6. Sample Task Handlers

### Echo (no sandbox)

```
task_type: "echo"
name: "Echo"
input_schema: { type: object, properties: { message: { type: string } }, required: [message] }
completion_schema: { type: object, properties: { echo: { type: object } }, required: [echo] }
sandbox_requirements: []
lease_duration_seconds: 300
```

Returns `{"echo": input}`.

### Run Python (requires sandbox)

```
task_type: "run_python"
name: "Run Python Code"
input_schema: { type: object, properties: { code: { type: string, format: textarea } }, required: [code] }
sandbox_requirements: ["python3"]
lease_duration_seconds: 600
```

---

## 7. Endpoint Summary

| Method | Path | Called By | Description |
|---|---|---|---|
| `GET` | `/health` | Infrastructure, Control Plane | Liveness check |
| `GET` | `/manifest` | API | Task definitions discovery |
| `POST` | `/tasks/{task_type}/trigger` | Control Plane | Trigger task execution |
