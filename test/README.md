# Crescendo Engineering

Multi-service platform for defining, submitting, and executing tasks through AI agents with optional sandbox environments. Built with FastAPI (Python) and Next.js (TypeScript).

## Services

| Service | Directory | Tech | Host Port | Internal Port | Compose File |
|---|---|---|---|---|---|
| Web frontend | `web/` | Next.js 15 + MUI 6 | 3400 | 3000 | `docker-compose.app.yml` |
| API | `api/` | FastAPI + SQLAlchemy + psycopg2 | 8400 | 8000 | `docker-compose.app.yml` |
| Control Plane | `control-plane/` | FastAPI + SQLAlchemy + psycopg2 | 8401 | 8000 | `docker-compose.app.yml` |
| Agent (concrete) | `agent-python-projects/` | FastAPI + LangGraph | 8405 | 8000 | `docker-compose.agents.yml` |
| Sandbox (concrete) | `sandbox-python-projects/` | FastAPI + MCP | 8404 | 8000 | `docker-compose.sandboxes.yml` |

Base libraries (`agent-base/`, `sandbox-base/`) are shared Python packages installed as dependencies by concrete services. They are not deployed standalone.

## Infrastructure

| Component | Host Port | Internal Port | Compose File |
|---|---|---|---|
| PostgreSQL 17 | 15832 | 5432 | `docker-compose.infra.yml` |
| MinIO | 19400 (API), 19401 (Console) | 9000, 9001 | `docker-compose.infra.yml` |

All compose files share an external network `${APP_NAME}-network` (default: `crescendo-network`).

## Specification Documents

Comprehensive specs for reimplementation are in [`specs/`](specs/):

| Spec | Description |
|---|---|
| [01-architecture.md](specs/01-architecture.md) | System overview, services, communication matrix, infrastructure |
| [02-data-model.md](specs/02-data-model.md) | PostgreSQL schema: 5 tables, all columns, types, constraints, indexes |
| [03-api-service.md](specs/03-api-service.md) | API service (port 8400): 16 endpoints with exact request/response JSON |
| [04-control-plane.md](specs/04-control-plane.md) | Control plane (port 8401): callback endpoint, scheduler algorithm, lease sweep |
| [05-agent-framework.md](specs/05-agent-framework.md) | Agent base library: manifest, trigger, executor, task registry, config |
| [06-sandbox-framework.md](specs/06-sandbox-framework.md) | Sandbox base library: manifest, sessions, session manager, config |
| [07-execution-lifecycle.md](specs/07-execution-lifecycle.md) | State machine, scheduling, leases, retries, progress reporting |
| [08-web-frontend.md](specs/08-web-frontend.md) | Pages, components, theme, API client, TypeScript types, testing |
| [09-deployment.md](specs/09-deployment.md) | Docker compose, environment variables, networking, getting started |
| [10-design-decisions.md](specs/10-design-decisions.md) | 17 architecture decision records with rationale and status |

## Getting Started

```bash
cp .env.example .env
docker network create crescendo-network
docker compose -f docker-compose.infra.yml up -d
cd api && uv run alembic upgrade head && cd ..
docker compose -f docker-compose.app.yml up -d
docker compose -f docker-compose.agents.yml up -d
docker compose -f docker-compose.sandboxes.yml up -d
```

## Database Migrations

Migrations are owned by the API service and managed with Alembic.

```bash
cd api && uv run alembic upgrade head              # Run migrations
cd api && uv run alembic revision --autogenerate -m "description"  # Generate migration
cd api && uv run alembic downgrade -1              # Downgrade one step
```

## Testing

```bash
cd api && uv run pytest tests/ -v                  # API unit tests
cd control-plane && uv run pytest tests/ -v        # Control-plane unit tests
cd agent-base && uv run pytest tests/ -v           # Agent-base unit tests
cd sandbox-base && uv run pytest tests/ -v         # Sandbox-base unit tests
cd web && npm test                                 # Web frontend tests
cd e2e-test && uv run pytest tests/ -v             # E2E tests (requires all services)
```

## Package Management

- **Python services**: [uv](https://docs.astral.sh/uv/) — `uv sync` in each service directory
- **Web frontend**: npm — `npm install` in `web/`

## API Endpoints (port 8400)

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Liveness probe |
| GET | `/tasks` | List task definitions (summary) |
| GET | `/tasks/{task_type}` | Get task with full input_schema |
| POST | `/tasks/{task_type}/submit` | Submit task for execution (201) |
| GET | `/submissions` | List submissions (filterable, paginated) |
| GET | `/submissions/{submission_id}` | Get submission details with result |
| POST | `/agents` | Add agent service (fetches manifest, 201/409/502) |
| GET | `/agents` | List configured agents |
| GET | `/agents/{agent_id}` | Get agent details with task definitions |
| DELETE | `/agents/{agent_id}` | Remove agent (409 if in-flight submissions) |
| POST | `/agents/{agent_id}/sync` | Re-fetch agent manifest |
| POST | `/sandboxes` | Add sandbox service (fetches manifest, 201/409/502) |
| GET | `/sandboxes` | List configured sandboxes |
| GET | `/sandboxes/{sandbox_id}` | Get sandbox details with capabilities |
| DELETE | `/sandboxes/{sandbox_id}` | Remove sandbox |
| POST | `/sandboxes/{sandbox_id}/sync` | Re-fetch sandbox manifest |

## Control Plane Endpoints (port 8401)

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Liveness probe (checks DB + scheduler status) |
| POST | `/submissions/{submission_id}/status` | Agent callback: progress, completion, or failure |

## Agent Endpoints (port 8405)

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Liveness probe |
| GET | `/manifest` | Returns agent name + task definitions |
| POST | `/tasks/{task_type}/trigger` | Accept/reject task trigger from scheduler (202/409) |

## Sandbox Endpoints (port 8404)

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Liveness probe |
| GET | `/manifest` | Returns sandbox name + capabilities |
| POST | `/sessions` | Create execution session (201/400/503) |
| POST | `/sessions/{session_id}/exec` | Execute command in session |
| DELETE | `/sessions/{session_id}` | Destroy session (optional) |

## Code Structure

### API (`api/src/api/`)
```
main.py, logging_config.py, database.py, models.py, schemas.py, errors.py
routes/: tasks.py, submissions.py, agents.py, sandboxes.py
```

### Control Plane (`control-plane/src/control_plane/`)
```
main.py, logging_config.py, database.py, models.py, schemas.py, errors.py, retry.py, scheduler.py, utils.py
routes/: submissions.py
```

### Agent Base (`agent-base/src/agent_base/`)
```
main.py, logging_config.py, config.py, schemas.py, errors.py, task_registry.py, executor.py
routes/: tasks.py
```

### Sandbox Base (`sandbox-base/src/sandbox_base/`)
```
main.py, logging_config.py, config.py, schemas.py, errors.py, session_manager.py
routes/: sessions.py
```

### Web Frontend (`web/src/`)
```
theme.ts
app/: layout.tsx, page.tsx, tasks/, submissions/, agents/, sandboxes/
components/: Sidebar, MobileAppBar, Providers, JsonView, TaskCard, DynamicForm, SubmissionStatus, fields/
lib/: types.ts, api.ts
```

## Architecture Notes

- **DB schema ownership**: API service owns all migrations (Alembic). Control plane has independent SQLAlchemy models mapping to the same tables — direct DB access, no internal API calls.
- **Model duplication**: `api/src/api/models.py` and `control-plane/src/control_plane/models.py` are intentionally duplicated. Changes must be synced manually.
- **Port remapping**: Infrastructure ports use a `1` prefix (15832, 19400, 19401). Application service ports are offset (API 8400, CP 8401, Sandbox 8404, Agent 8405). Inside Docker, all Python services use port 8000.
- **Error format**: All services use `{"error": {"code": "ERROR_CODE", "message": "..."}}`. Use `AppError` from `errors.py`, not raw `HTTPException`.
- **Input validation**: Task submission validates input against `input_schema` using `jsonschema`. Submission IDs: `sub_` + ULID.
- **Output validation**: Optional `completion_schema` and `failure_schema` on task definitions. Control plane validates callback data against them (422 on mismatch). The `error` field is a JSON dict, not a string.
- **Scheduler**: Background polling loop in control plane. Checks agent/sandbox liveness via `GET /health` before triggering. Configurable poll interval (default 60s, 5s in Docker for E2E). Disable with `SCHEDULER_ENABLED=false`.
- **Lease mechanism**: Running tasks have `lease_expiry_ts`. Any callback refreshes the lease. Expired leases treated as retryable failures.
- **Retry policy**: Per task type — fixed or exponential backoff. Agent signals `retry: true/false` in failure callbacks.
- **Pull-based discovery**: Admins configure agents/sandboxes by providing name + base_url. API fetches manifest. No self-registration or heartbeats.
- **Agent-driven sandbox selection**: Scheduler passes all matching sandboxes. Agent tries each, falling back on 503/failure.
- **CORS**: API has `allow_origins=["*"]`. Restrict for production.
- **Structured logging**: All Python services use `python-json-logger`. Configurable via `LOG_LEVEL`.

## Test Patterns

- **API/Control Plane**: FastAPI `TestClient` with in-memory SQLite (`StaticPool`). Factory functions in `conftest.py` / `tests/helpers.py`.
- **Agent-base/Sandbox-base**: Separate FastAPI app without lifespan. HTTP mocked with `respx`. `pytest-asyncio` with `asyncio_mode = "auto"`.
- **Web**: Vitest + React Testing Library + jsdom. `next/navigation` mocked. Explicit `cleanup()` in `afterEach`.
- **E2E**: `httpx.Client` against live Docker services. `wait_for_status()` helper. Unique inputs per test for isolation.
