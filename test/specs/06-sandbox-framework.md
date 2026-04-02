# Sandbox Framework

The sandbox base library (`sandbox-base/`) provides HTTP endpoints, session management, and command execution that concrete sandbox services build on. Concrete sandboxes (e.g., `sandbox-python-projects/`) install `sandbox-base` as a dependency and configure their capabilities.

**Internal port**: 8000  
**Tech stack**: FastAPI, asyncio (subprocess execution)

---

## 1. Configuration

| Environment Variable | Default | Description |
|---|---|---|
| `SANDBOX_NAME` | `""` | Human-readable sandbox name (returned in manifest) |
| `MAX_SESSIONS` | `5` | Maximum concurrent sessions |
| `SANDBOX_EXEC_TIMEOUT_SECONDS` | `120` | Per-command execution timeout (seconds) |
| `SANDBOX_SESSION_INACTIVITY_TIMEOUT_SECONDS` | `300` | Session inactivity timeout before auto-cleanup (seconds) |
| `SANDBOX_CAPABILITIES` | `"[]"` | JSON string defining capabilities (parsed at startup) |

### Capabilities Format

`SANDBOX_CAPABILITIES` is a JSON array of capability objects:

```json
[
  {
    "capability": "python3",
    "name": "Python 3",
    "description": "Python 3 runtime",
    "metadata": {"version": "3.12"}
  },
  {
    "capability": "filesystem",
    "name": "Filesystem",
    "description": "Writable temporary filesystem"
  }
]
```

---

## 2. Startup Behavior

On startup, the sandbox:
1. Creates the FastAPI application.
2. Initializes the `SessionManager` with configured limits and timeouts.
3. Starts the session auto-cleanup background loop (runs every 30 seconds).
4. Begins serving requests immediately.

**No outbound calls are made on startup.** The sandbox is configured by an admin through the API service, which fetches `GET /manifest` to discover capabilities.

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

Returns the sandbox's name and capabilities. Called by the API service when an admin configures this sandbox.

**Response: 200 OK**
```json
{
  "name": "Python Projects Sandbox",
  "capabilities": [
    {
      "capability": "python3",
      "name": "Python 3 Runtime",
      "description": "Execute Python 3.12 code in an isolated environment",
      "metadata": {"version": "3.12", "packages": ["numpy", "pandas"]}
    },
    {
      "capability": "filesystem",
      "name": "Temporary Filesystem",
      "description": "Provides a writable /tmp directory",
      "metadata": {"max_size_mb": 512}
    }
  ]
}
```

**Capability fields:**

| Field | Type | Required | Description |
|---|---|---|---|
| `capability` | `string` | Yes | Unique capability identifier (e.g., `python3`) |
| `name` | `string` | Yes | Human-readable name |
| `description` | `string` | No | What this capability provides |
| `metadata` | `object` | No | Arbitrary key-value metadata |

### POST /sessions

Create an execution session. Called by agents.

**Request:**
```json
{
  "capabilities": ["python3", "filesystem"]
}
```

The sandbox validates that all requested capabilities are a subset of its registered capabilities.

**Response: 201 Created**
```json
{
  "session_id": "sess_a1b2c3d4e5f6",
  "expires_at": "2026-03-31T10:05:00Z"
}
```

| Field | Type | Description |
|---|---|---|
| `session_id` | `string` | Format: `sess_` + 12 random hex characters |
| `expires_at` | `string` | ISO 8601 timestamp of initial expiry (now + inactivity timeout) |

**Error: 400 VALIDATION_ERROR** — requested capabilities not supported
**Error: 503 SANDBOX_UNAVAILABLE** — at maximum session capacity
```json
{
  "error": {
    "code": "SANDBOX_UNAVAILABLE",
    "message": "Sandbox at maximum session capacity"
  }
}
```

### POST /sessions/{session_id}/exec

Execute a command in a session. Synchronous — blocks until the command finishes or the exec timeout elapses. Each call resets the session's inactivity timer.

**Request:**
```json
{
  "command": "python3 -c \"print('hello')\""
}
```

**Response: 200 OK**
```json
{
  "stdout": "hello\n",
  "stderr": "",
  "exit_code": 0,
  "expires_at": "2026-03-31T10:10:05Z"
}
```

| Field | Type | Description |
|---|---|---|
| `stdout` | `string` | Standard output from the command |
| `stderr` | `string` | Standard error from the command |
| `exit_code` | `int` | Process exit code. `0` = success, `-1` = killed by timeout |
| `expires_at` | `string` | Refreshed session expiry after this exec call |

**Timeout behavior**: If the command exceeds `SANDBOX_EXEC_TIMEOUT_SECONDS` (default 120s), the process is killed. Returns `stdout=""`, `stderr="Command timed out"`, `exit_code=-1`.

**Error: 404 NOT_FOUND** — session not found or expired

### DELETE /sessions/{session_id}

Explicitly destroy a session. Optional — sessions auto-cleanup on inactivity. Agents may call this for immediate resource release.

**Response: 200 OK**
```json
{
  "session_id": "sess_a1b2c3d4e5f6",
  "status": "destroyed"
}
```

**Error: 404 NOT_FOUND** — session not found or already destroyed

---

## 4. Session Manager

The `SessionManager` tracks sessions in-memory using an `asyncio.Lock` for thread safety.

### Session State

Each session tracks:

| Field | Type | Description |
|---|---|---|
| `session_id` | `string` | `sess_` + 12 random hex characters |
| `capabilities` | `list[str]` | Requested capabilities |
| `created_at` | `datetime` | UTC creation time |
| `last_activity_at` | `datetime` | UTC time of last `/exec` call |
| `expires_at` | `datetime` | UTC expiry time (refreshed on each `/exec`) |

### Capacity

- `can_service`: Returns `True` if `len(sessions) < max_sessions`.
- `active_count`: Returns current number of active sessions.

### Command Execution

Commands are executed via `asyncio.create_subprocess_shell`. The subprocess runs with the configured exec timeout. If the timeout is exceeded:
1. The process is killed.
2. Returns `("", "Command timed out", -1)`.
3. Each successful exec updates `last_activity_at` and `expires_at` to `now() + inactivity_timeout`.

### Auto-Cleanup

A background loop runs every 30 seconds:
1. Scans all sessions for `expires_at < now()`.
2. Destroys expired sessions and frees resources.
3. Returns the count of cleaned-up sessions.

This handles the case where an agent crashes or disconnects without explicitly destroying the session.

---

## 5. Endpoint Summary

| Method | Path | Called By | Description |
|---|---|---|---|
| `GET` | `/health` | Infrastructure, Control Plane | Liveness check |
| `GET` | `/manifest` | API | Capabilities discovery |
| `POST` | `/sessions` | Agent | Create execution session |
| `POST` | `/sessions/{session_id}/exec` | Agent | Execute command in session |
| `DELETE` | `/sessions/{session_id}` | Agent | Destroy session (optional) |
