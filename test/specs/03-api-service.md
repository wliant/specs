# API Service

The web-facing REST API. Reads from and writes to PostgreSQL. Serves data to the web frontend. Fetches manifests from agents and sandboxes when administrators configure them.

**Internal port**: 8000  
**Host port**: 8400  
**Tech stack**: FastAPI, SQLAlchemy, psycopg2, jsonschema, python-ulid, httpx  
**CORS**: `CORSMiddleware` with `allow_origins=["*"]`, `allow_methods=["*"]`, `allow_headers=["*"]`

---

## 1. Error Response Format

All error responses use a standardized envelope:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable description"
  }
}
```

| Error Code | HTTP Status | Description |
|---|---|---|
| `NOT_FOUND` | 404 | Resource does not exist |
| `VALIDATION_ERROR` | 400 | Semantic/business validation failure |
| `VALIDATION_ERROR` | 422 | FastAPI request body/path validation failure |
| `INPUT_SCHEMA_VALIDATION_ERROR` | 422 | Task input does not match the task's `input_schema` |
| `CONFLICT` | 409 | Duplicate resource or state conflict |
| `BAD_GATEWAY` | 502 | Upstream service (agent/sandbox) unreachable |

FastAPI's built-in `RequestValidationError` is intercepted and reformatted into the same envelope with code `VALIDATION_ERROR` (422).

---

## 2. Health

### GET /health

**Response: 200 OK**
```json
{
  "status": "ok"
}
```

**Response: 503 Service Unavailable** (database unreachable)
```json
{
  "status": "degraded",
  "database": "unavailable"
}
```

Checks database connectivity via `SELECT 1`.

---

## 3. Tasks

### GET /tasks

List all registered task definitions (summary view, no `input_schema`).

**Response: 200 OK**
```json
{
  "tasks": [
    {
      "task_type": "code_review",
      "name": "Code Review",
      "description": "Reviews code for best practices and potential issues.",
      "sandbox_requirements": ["python3"],
      "agent_id": "agt_01JQ8XYZABC"
    }
  ]
}
```

### GET /tasks/{task_type}

Get a single task definition with full details.

**Response: 200 OK**
```json
{
  "task_type": "code_review",
  "name": "Code Review",
  "description": "Reviews code for best practices and potential issues.",
  "input_schema": {
    "type": "object",
    "properties": {
      "language": {
        "type": "string",
        "enum": ["python", "javascript", "go"],
        "title": "Language"
      },
      "code": {
        "type": "string",
        "format": "textarea",
        "title": "Code"
      }
    },
    "required": ["language", "code"]
  },
  "completion_schema": {
    "type": "object",
    "properties": {
      "summary": { "type": "string" }
    },
    "required": ["summary"]
  },
  "failure_schema": null,
  "sandbox_requirements": ["python3"],
  "retry_policy": {
    "max_retries": 3,
    "strategy": "exponential",
    "base_delay_seconds": 60,
    "max_delay_seconds": 3600
  },
  "lease_duration_seconds": 300,
  "agent_id": "agt_01JQ8XYZABC"
}
```

`completion_schema` and `failure_schema` are `null` when not defined.

**Error: 404 NOT_FOUND** — task type not found

### POST /tasks/{task_type}/submit

Submit a task for execution. Validates input against the task's `input_schema` using the `jsonschema` library.

**Request:**
```json
{
  "input": {
    "language": "python",
    "code": "def hello():\n  print('hello')"
  }
}
```

**Response: 201 Created**
```json
{
  "submission_id": "sub_01JQ8XYZABC",
  "task_type": "code_review",
  "status": "pending",
  "created_at": "2026-03-31T10:00:00Z"
}
```

**Side effects**: Creates a `task_submissions` record with `status="pending"`, `retry_count=0`.

**Error: 404 NOT_FOUND** — task type not found  
**Error: 422 INPUT_SCHEMA_VALIDATION_ERROR** — input fails schema validation
```json
{
  "error": {
    "code": "INPUT_SCHEMA_VALIDATION_ERROR",
    "message": "Missing required field: 'language'"
  }
}
```

---

## 4. Submissions

### GET /submissions

List submissions with optional filters and pagination.

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `status` | `string` | No | — | Filter by status (`pending`, `running`, `completed`, `failed`) |
| `task_type` | `string` | No | — | Filter by task type |
| `limit` | `integer` | No | `50` | Max results (max 100) |
| `offset` | `integer` | No | `0` | Pagination offset |

**Response: 200 OK**
```json
{
  "submissions": [
    {
      "submission_id": "sub_01JQ8XYZABC",
      "task_type": "code_review",
      "status": "running",
      "agent_id": "agt_01JQ8XYZABC",
      "progress_percentage": 45,
      "progress_message": "Analyzing code structure...",
      "retry_count": 0,
      "created_at": "2026-03-31T10:00:00Z",
      "started_at": "2026-03-31T10:00:45Z"
    }
  ],
  "total": 1,
  "limit": 50,
  "offset": 0
}
```

Fields `agent_id`, `progress_percentage`, `progress_message`, and `started_at` may be `null`.

### GET /submissions/{submission_id}

Get full submission details including input and result.

**Response: 200 OK (completed)**
```json
{
  "submission_id": "sub_01JQ8XYZABC",
  "task_type": "code_review",
  "status": "completed",
  "input": {
    "language": "python",
    "code": "def hello():\n  print('hello')"
  },
  "result": {
    "summary": "Code looks good with minor style issues.",
    "issues": [
      {"line": 2, "severity": "warning", "message": "Use 4-space indentation"}
    ]
  },
  "error": null,
  "agent_id": "agt_01JQ8XYZABC",
  "progress_percentage": 100,
  "progress_message": "Review complete",
  "retry_count": 0,
  "created_at": "2026-03-31T10:00:00Z",
  "started_at": "2026-03-31T10:00:45Z",
  "completed_at": "2026-03-31T10:00:50Z"
}
```

**Response: 200 OK (failed)**
```json
{
  "submission_id": "sub_01JQ8XYZABC",
  "task_type": "code_review",
  "status": "failed",
  "input": { "language": "python", "code": "..." },
  "result": null,
  "error": {
    "message": "Max retries exceeded. Last error: Sandbox connection refused"
  },
  "agent_id": "agt_01JQ8XYZABC",
  "progress_percentage": null,
  "progress_message": null,
  "retry_count": 3,
  "created_at": "2026-03-31T10:00:00Z",
  "started_at": "2026-03-31T10:00:45Z",
  "completed_at": null
}
```

The `error` field is a structured JSON object (not a plain string).

**Error: 404 NOT_FOUND** — submission not found

---

## 5. Agents

### POST /agents

Add an agent service. The API fetches the agent's manifest to discover task definitions.

**Request:**
```json
{
  "name": "Code Tools Agent",
  "base_url": "http://agent-service:8000"
}
```

Both fields require `min_length=1`.

**Response: 201 Created**
```json
{
  "agent_id": "agt_01JQ8XYZABC",
  "name": "Code Tools Agent",
  "base_url": "http://agent-service:8000",
  "task_types": ["code_review", "code_format"],
  "synced_at": "2026-04-01T10:00:00Z"
}
```

**Side effects:**
1. Validates `base_url` is not already configured (UNIQUE constraint).
2. Fetches `GET {base_url}/manifest` from the agent service via httpx.
3. Validates that returned task types don't conflict with other configured agents.
4. Generates ID: `agt_` + ULID.
5. Stores agent record and task definition records in PostgreSQL.

**Error: 409 CONFLICT** — `base_url` already configured or task type conflict
```json
{
  "error": {
    "code": "CONFLICT",
    "message": "Task type 'code_review' is already registered by agent 'agt_01AAABBB'"
  }
}
```

**Error: 502 BAD_GATEWAY** — agent unreachable
```json
{
  "error": {
    "code": "BAD_GATEWAY",
    "message": "Failed to fetch manifest from http://agent-service:8000/manifest"
  }
}
```

### GET /agents

List configured agents.

**Response: 200 OK**
```json
{
  "agents": [
    {
      "agent_id": "agt_01JQ8XYZABC",
      "name": "Code Tools Agent",
      "base_url": "http://agent-service:8000",
      "created_at": "2026-04-01T09:00:00Z",
      "synced_at": "2026-04-01T10:00:00Z",
      "task_types": ["code_review", "code_format"]
    }
  ]
}
```

### GET /agents/{agent_id}

Get agent details including full task definitions.

**Response: 200 OK**
```json
{
  "agent_id": "agt_01JQ8XYZABC",
  "name": "Code Tools Agent",
  "base_url": "http://agent-service:8000",
  "created_at": "2026-04-01T09:00:00Z",
  "synced_at": "2026-04-01T10:00:00Z",
  "task_definitions": [
    {
      "task_type": "code_review",
      "name": "Code Review",
      "description": "Reviews code for best practices.",
      "input_schema": { "..." : "..." },
      "completion_schema": null,
      "failure_schema": null,
      "sandbox_requirements": ["python3"],
      "retry_policy": { "max_retries": 3, "strategy": "exponential", "base_delay_seconds": 60, "max_delay_seconds": 3600 },
      "lease_duration_seconds": 300,
      "agent_id": "agt_01JQ8XYZABC"
    }
  ]
}
```

**Error: 404 NOT_FOUND** — agent not found

### DELETE /agents/{agent_id}

Remove an agent configuration. Blocked if agent has in-flight (non-terminal) submissions.

**Response: 200 OK**
```json
{
  "id": "agt_01JQ8XYZABC",
  "status": "removed"
}
```

**Error: 404 NOT_FOUND** — agent not found  
**Error: 409 CONFLICT** — agent has in-flight submissions

### POST /agents/{agent_id}/sync

Re-fetch the agent's manifest and update stored task definitions.

**Response: 200 OK**
```json
{
  "agent_id": "agt_01JQ8XYZABC",
  "name": "Code Tools Agent",
  "task_types": ["code_review", "code_format"],
  "synced_at": "2026-04-01T10:30:00Z"
}
```

**Error: 404 NOT_FOUND** — agent not found  
**Error: 502 BAD_GATEWAY** — agent unreachable  
**Error: 409 CONFLICT** — task type conflict with another agent

---

## 6. Sandboxes

### POST /sandboxes

Add a sandbox service. The API fetches the sandbox's manifest to discover capabilities.

**Request:**
```json
{
  "name": "Python Sandbox",
  "base_url": "http://sandbox-service:8000"
}
```

Both fields require `min_length=1`.

**Response: 201 Created**
```json
{
  "sandbox_id": "sbx_01JQ8XYZDEF",
  "name": "Python Sandbox",
  "base_url": "http://sandbox-service:8000",
  "capabilities": ["python3", "filesystem"],
  "synced_at": "2026-04-01T10:00:00Z"
}
```

**Side effects:**
1. Validates `base_url` is not already configured (UNIQUE constraint).
2. Fetches `GET {base_url}/manifest` from the sandbox service via httpx.
3. Generates ID: `sbx_` + ULID.
4. Stores sandbox record and capability records in PostgreSQL.

**Error: 409 CONFLICT** — `base_url` already configured  
**Error: 502 BAD_GATEWAY** — sandbox unreachable

### GET /sandboxes

List configured sandboxes with full capability details.

**Response: 200 OK**
```json
{
  "sandboxes": [
    {
      "sandbox_id": "sbx_01JQ8XYZDEF",
      "name": "Python Sandbox",
      "base_url": "http://sandbox-service:8000",
      "created_at": "2026-04-01T09:00:00Z",
      "synced_at": "2026-04-01T10:00:00Z",
      "capabilities": [
        {
          "capability": "python3",
          "name": "Python 3 Runtime",
          "description": "Execute Python 3.12 code in an isolated environment",
          "metadata": {"version": "3.12"}
        },
        {
          "capability": "filesystem",
          "name": "Temporary Filesystem",
          "description": null,
          "metadata": null
        }
      ]
    }
  ]
}
```

### GET /sandboxes/{sandbox_id}

Get sandbox details with full capabilities. Same shape as list item.

**Error: 404 NOT_FOUND** — sandbox not found

### DELETE /sandboxes/{sandbox_id}

Remove a sandbox configuration.

**Response: 200 OK**
```json
{
  "id": "sbx_01JQ8XYZDEF",
  "status": "removed"
}
```

**Error: 404 NOT_FOUND** — sandbox not found

### POST /sandboxes/{sandbox_id}/sync

Re-fetch the sandbox's manifest and update stored capabilities.

**Response: 200 OK**
```json
{
  "sandbox_id": "sbx_01JQ8XYZDEF",
  "name": "Python Sandbox",
  "capabilities": ["python3", "filesystem"],
  "synced_at": "2026-04-01T10:30:00Z"
}
```

**Error: 404 NOT_FOUND** — sandbox not found  
**Error: 502 BAD_GATEWAY** — sandbox unreachable

---

## 7. Endpoint Summary

| Method | Path | Description | Success |
|---|---|---|---|
| `GET` | `/health` | Liveness probe | 200 |
| `GET` | `/tasks` | List task definitions (summary) | 200 |
| `GET` | `/tasks/{task_type}` | Get task with full input_schema | 200 |
| `POST` | `/tasks/{task_type}/submit` | Submit task for execution | 201 |
| `GET` | `/submissions` | List submissions (filterable, paginated) | 200 |
| `GET` | `/submissions/{submission_id}` | Get submission details with result | 200 |
| `POST` | `/agents` | Add agent service (fetches manifest) | 201 |
| `GET` | `/agents` | List configured agents | 200 |
| `GET` | `/agents/{agent_id}` | Get agent details with task definitions | 200 |
| `DELETE` | `/agents/{agent_id}` | Remove agent | 200 |
| `POST` | `/agents/{agent_id}/sync` | Re-fetch agent manifest | 200 |
| `POST` | `/sandboxes` | Add sandbox service (fetches manifest) | 201 |
| `GET` | `/sandboxes` | List configured sandboxes | 200 |
| `GET` | `/sandboxes/{sandbox_id}` | Get sandbox details with capabilities | 200 |
| `DELETE` | `/sandboxes/{sandbox_id}` | Remove sandbox | 200 |
| `POST` | `/sandboxes/{sandbox_id}/sync` | Re-fetch sandbox manifest | 200 |

---

## 8. Input Schema Specification

The `input_schema` field on task definitions follows a restricted subset of JSON Schema (draft 2020-12).

### Constraints

- Top-level `type` is always `"object"`.
- `properties` is a flat map — no nested objects.
- Each property uses one of the supported field types below.
- `required` is an array of property names that must be provided.
- No `$ref`, `allOf`, `anyOf`, `oneOf`, `if/then/else`, or `dependencies`.
- Field order in the UI follows property order in the schema.

### Supported Field Types

| JSON Schema | UI Rendering |
|---|---|
| `{"type": "string"}` | Single-line text input |
| `{"type": "string", "format": "textarea"}` | Multiline text area |
| `{"type": "number"}` | Numeric input (decimal) |
| `{"type": "integer"}` | Numeric input (whole numbers) |
| `{"type": "boolean"}` | Toggle switch |
| `{"type": "string", "enum": [...]}` | Dropdown select |
| `{"type": "array", "items": {"type": "string"}}` | Multi-value chip input |
| `{"type": "array", "items": {"type": "integer"}}` | Multi-value numeric input |

### Property Annotations

| Keyword | Purpose |
|---|---|
| `title` | Label displayed in the form. Falls back to property name if omitted. |
| `description` | Help text shown below the input. |
| `default` | Pre-filled value. |
| `enum` | For `string` type: renders as a dropdown. |
| `minimum` / `maximum` | For `number` / `integer`: validation bounds. |
| `minLength` / `maxLength` | For `string`: validation bounds. |
| `minItems` / `maxItems` | For `array`: validation bounds. |
