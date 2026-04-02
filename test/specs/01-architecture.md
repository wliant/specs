# Architecture

## 1. Overview

Crescendo Engineering is a multi-service platform for defining, submitting, and executing tasks through AI agents with optional sandbox environments. The system follows a pull-based service discovery model where administrators configure agents and sandboxes through a web UI, and a control plane scheduler orchestrates task execution.

## 2. Services

| Service | Tech Stack | Internal Port | Host Port | Description |
|---|---|---|---|---|
| **Web** | Next.js 15 + MUI 6 | 3000 | 3400 | Admin/user frontend |
| **API** | FastAPI + SQLAlchemy + psycopg2 | 8000 | 8400 | Web-facing REST API, persists all data |
| **Control Plane** | FastAPI + SQLAlchemy + psycopg2 | 8000 | 8401 | Scheduler, agent callbacks, lease management |
| **Agent** (concrete: agent-python-projects) | FastAPI + LangGraph | 8000 | 8405 | Executes tasks, reports results via callbacks |
| **Sandbox** (concrete: sandbox-python-projects) | FastAPI + MCP | 8000 | 8404 | Provides isolated execution environments |

**Base libraries** (`agent-base/`, `sandbox-base/`) are shared Python packages installed as dependencies by concrete agent/sandbox services. They are not deployed as standalone services.

## 3. Communication Matrix

```
Web (3400) ──HTTP──► API (8400) ──DB──► PostgreSQL ◄──DB── Control Plane (8401)
                       │                                       │
                manifest│                          health +    │
                 fetch  │                          trigger     │
                       ▼                                       ▼
                  Agent (8405)                            Agent (8405)
                  Sandbox (8404)                               │
                                                        session│
                                                               ▼
                                                         Sandbox (8404)
```

| Caller | Callee | Protocol | Purpose |
|---|---|---|---|
| Web | API | HTTP | All user-facing operations (tasks, submissions, agent/sandbox management) |
| API | Agent | HTTP | Fetch manifest on agent configuration (`GET /manifest`) |
| API | Sandbox | HTTP | Fetch manifest on sandbox configuration (`GET /manifest`) |
| Control Plane | PostgreSQL | Direct DB | Read pending submissions, write status/lease updates |
| API | PostgreSQL | Direct DB | Read/write all data (tasks, submissions, agents, sandboxes) |
| Control Plane | Agent | HTTP | Liveness check (`GET /health`) + trigger task execution |
| Control Plane | Sandbox | HTTP | Liveness check (`GET /health`) |
| Agent | Control Plane | HTTP | Status callbacks (progress, completion, failure) |
| Agent | Sandbox | HTTP | Create sessions, execute commands, destroy sessions |

## 4. Request Flows

### Configuration Flow (Admin)

```
1. Admin opens Web UI → navigates to Agents or Sandboxes page
2. Admin provides name + base_url → Web calls POST /agents (or /sandboxes) on API
3. API fetches GET {base_url}/manifest from the agent/sandbox service
4. API validates uniqueness (base_url, task_type conflicts) and stores in PostgreSQL
5. API returns the new agent/sandbox record to Web
```

### Submission Flow (User)

```
1. User browses task catalog → Web calls GET /tasks on API
2. User selects task → Web calls GET /tasks/{task_type} on API
3. Web renders dynamic form from input_schema
4. User fills form and submits → Web calls POST /tasks/{task_type}/submit on API
5. API validates input against input_schema (jsonschema library)
6. API creates task_submission record (status: "pending") in PostgreSQL
7. API returns submission_id → Web redirects to submission detail page
8. Web polls GET /submissions/{submission_id} every 3 seconds
```

### Execution Flow (Scheduler)

```
1. Control Plane scheduler polls PostgreSQL for pending submissions
2. For each pending submission (where next_retry_ts is NULL or <= now()):
   a. Look up task_definition → find agent
   b. Check agent liveness: GET {agent_base_url}/health (5s timeout)
   c. If task has sandbox_requirements: find matching sandboxes, check liveness
   d. Update submission: status="running", set agent_id, set lease_expiry_ts
   e. Call POST {agent_base_url}/tasks/{task_type}/trigger with payload
3. Agent accepts (202) and begins async execution
4. Agent optionally creates sandbox session: POST {sandbox_base_url}/sessions
5. Agent reports progress via POST {callback_url} (refreshes lease)
6. Agent reports completion or failure via POST {callback_url}
7. Control Plane updates submission in PostgreSQL
```

## 5. Infrastructure

| Component | Version | Host Port | Internal Port | Purpose |
|---|---|---|---|---|
| PostgreSQL | 17 | 15832 | 5432 | Primary data store for all services |
| MinIO | latest | 19400 (API), 19401 (Console) | 9000, 9001 | S3-compatible object storage |

All services share a single PostgreSQL database. The API service owns schema migrations (Alembic). The control plane has independent SQLAlchemy models mapping to the same tables (no API calls between them).

## 6. Key Architectural Properties

- **Shared database**: API and control plane both access PostgreSQL directly. No internal HTTP APIs between them. This eliminates HTTP overhead on the scheduler's critical path.
- **Pull-based discovery**: Agents and sandboxes do not self-register. Admins configure them via the API, which fetches manifests. Services make no outbound calls on startup.
- **On-demand liveness**: No push-based heartbeats. The scheduler checks `GET /health` before each trigger attempt. Capacity is handled via agent rejection (409) rather than availability flags.
- **Lease-based fault detection**: Running tasks have a lease timer. Any callback (progress, completion, failure) refreshes the lease. Expired leases are treated as retryable failures.
- **Agent-driven sandbox selection**: The scheduler passes all matching sandboxes to the agent. The agent selects one, creating a session and falling back to the next on failure.
- **DB-driven work queue**: No message broker. The scheduler polls PostgreSQL for pending submissions at a configurable interval (default: 60 seconds).

## 7. Port Convention

Host ports use a consistent offset to avoid conflicts with local services:

| Range | Purpose |
|---|---|
| 3400 | Web frontend |
| 8400–8405 | Application services (API=8400, Control Plane=8401, Sandbox=8404, Agent=8405) |
| 15832 | PostgreSQL (1-prefix + 5432) |
| 19400–19401 | MinIO (1-prefix + 9000/9001) |

Inside the Docker network, all services use standard port 8000 (Python services) or 3000 (web).

## 8. Docker Networking

All compose files share an external Docker network named `${APP_NAME}-network` (default: `crescendo-network`). This must be created before starting any services:

```bash
docker network create crescendo-network
```
