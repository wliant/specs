# Deployment

Infrastructure, Docker Compose configuration, environment variables, and operational setup.

---

## 1. Docker Compose Files

The system uses 4 compose files, all sharing an external Docker network.

| File | Services |
|---|---|
| `docker-compose.infra.yml` | postgres, minio |
| `docker-compose.app.yml` | web, api, control-plane |
| `docker-compose.agents.yml` | agent-python-projects |
| `docker-compose.sandboxes.yml` | sandbox-python-projects |

### External Network

All compose files reference:
```yaml
networks:
  crescendo-network:
    external: true
    name: ${APP_NAME}-network
```

Must be created before starting services:
```bash
docker network create crescendo-network
```

---

## 2. Infrastructure (`docker-compose.infra.yml`)

### PostgreSQL 17

| Setting | Value |
|---|---|
| Image | `postgres:17` |
| Host port | `15832` |
| Internal port | `5432` |
| Volume | `postgres-data:/var/lib/postgresql/data` |

Environment variables (from `.env`):
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `POSTGRES_DB`

### MinIO

| Setting | Value |
|---|---|
| Image | `minio/minio` |
| API host port | `19400` |
| Console host port | `19401` |
| Internal API port | `9000` |
| Internal console port | `9001` |
| Volume | `minio-data:/data` |
| Command | `server /data --console-address ":9001"` |

Environment variables (from `.env`):
- `MINIO_ROOT_USER`
- `MINIO_ROOT_PASSWORD`

---

## 3. Application Services (`docker-compose.app.yml`)

### Web (Next.js)

| Setting | Value |
|---|---|
| Build context | `./web` |
| Host port | `3400` → container `3000` |
| Build arg | `NEXT_PUBLIC_API_URL=http://localhost:8400` |
| Runtime env | `API_URL=http://api:8000` |

### API (FastAPI)

| Setting | Value |
|---|---|
| Build context | `./api` |
| Host port | `8400` → container `8000` |
| Runtime env | `POSTGRES_HOST=postgres`, `POSTGRES_PORT=5432` |

Inside Docker, the API connects to `postgres:5432` (internal network). On the host, it connects to `localhost:15832`.

### Control Plane (FastAPI)

| Setting | Value |
|---|---|
| Build context | `./control-plane` |
| Host port | `8401` → container `8000` |
| Runtime env | `POSTGRES_HOST=postgres`, `POSTGRES_PORT=5432`, `SCHEDULER_POLL_INTERVAL_SECONDS=5` |

The poll interval is set to 5 seconds in Docker for fast E2E test cycles (default is 60 seconds).

---

## 4. Agent Service (`docker-compose.agents.yml`)

### agent-python-projects

| Setting | Value |
|---|---|
| Build context | `.` (root, with `agent-python-projects/Dockerfile`) |
| Host port | `8405` → container `8000` |

Environment variables:
- `AGENT_ID=agent-python-projects-01`
- `AGENT_NAME=Python Projects Agent`
- `AGENT_BASE_URL=http://agent-python-projects:8000`
- `CONTROL_PLANE_URL=http://control-plane:8000`
- `MAX_CONCURRENT_TASKS=1`
- `ANTHROPIC_API_KEY` (from `.env`)
- `LLM_MODEL=${LLM_MODEL:-claude-sonnet-4-20250514}`

---

## 5. Sandbox Service (`docker-compose.sandboxes.yml`)

### sandbox-python-projects

| Setting | Value |
|---|---|
| Build context | `.` (root, with `sandbox-python-projects/Dockerfile`) |
| Host port | `8404` → container `8000` |
| MCP ports | `8410` (workspace), `8411` (python_build) |

Environment variables:
- `SANDBOX_ID=sandbox-python-projects-01`
- `SANDBOX_NAME=Python Projects Sandbox`
- `SANDBOX_HOST=sandbox-python-projects`
- `SANDBOX_BASE_URL=http://sandbox-python-projects:8000`
- `CONTROL_PLANE_URL=http://control-plane:8000`
- `MAX_SESSIONS` (from `.env`, default `5`)
- `WORKSPACES_DIR=/tmp/workspaces`

Volume mount: `./.volume/sandbox-workspaces:/tmp/workspaces`

MCP servers run inside the sandbox container on ports 8410 (workspace) and 8411 (python_build).

---

## 6. Port Mapping Summary

| Service | Host Port | Container Port |
|---|---|---|
| Web | 3400 | 3000 |
| API | 8400 | 8000 |
| Control Plane | 8401 | 8000 |
| Sandbox | 8404 | 8000 |
| Agent | 8405 | 8000 |
| Sandbox MCP (workspace) | 8410 | 8410 |
| Sandbox MCP (python_build) | 8411 | 8411 |
| PostgreSQL | 15832 | 5432 |
| MinIO API | 19400 | 9000 |
| MinIO Console | 19401 | 9001 |

---

## 7. Environment Variables

### `.env` File

```bash
# Application
APP_NAME=crescendo

# PostgreSQL
POSTGRES_USER=postgres
POSTGRES_PASSWORD=changeme
POSTGRES_DB=crescendo
POSTGRES_HOST=localhost
POSTGRES_PORT=15832

# MinIO
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=changeme

# Web Frontend
NEXT_PUBLIC_API_URL=http://localhost:8400

# Logging
LOG_LEVEL=INFO

# Control Plane
SCHEDULER_POLL_INTERVAL_SECONDS=60

# Agent
MAX_CONCURRENT_TASKS=1

# Sandbox
MAX_SESSIONS=5
SANDBOX_EXEC_TIMEOUT_SECONDS=120
SANDBOX_SESSION_INACTIVITY_TIMEOUT_SECONDS=300

# Agent Python Projects (LLM)
ANTHROPIC_API_KEY=your-api-key-here
LLM_MODEL=claude-sonnet-4-20250514

# Sandbox Python Projects
WORKSPACES_DIR=/tmp/workspaces
WORKSPACE_MCP_PORT=8410
PYTHON_BUILD_MCP_PORT=8411
```

### Configuration by Service

| Variable | Service | Default | Description |
|---|---|---|---|
| `POSTGRES_HOST` | API, Control Plane | `localhost` | PostgreSQL host |
| `POSTGRES_PORT` | API, Control Plane | `15832` | PostgreSQL port |
| `POSTGRES_USER` | API, Control Plane | `postgres` | PostgreSQL user |
| `POSTGRES_PASSWORD` | API, Control Plane | `changeme` | PostgreSQL password |
| `POSTGRES_DB` | API, Control Plane | `crescendo` | PostgreSQL database name |
| `LOG_LEVEL` | All Python services | `INFO` | Logging level |
| `SCHEDULER_ENABLED` | Control Plane | `true` | Enable/disable scheduler |
| `SCHEDULER_POLL_INTERVAL_SECONDS` | Control Plane | `60` | Poll interval |
| `HEALTH_CHECK_TIMEOUT_SECONDS` | Control Plane | `5` | Liveness check timeout |
| `CONTROL_PLANE_BASE_URL` | Control Plane | `http://control-plane:8000` | Base URL for callback URLs |
| `AGENT_NAME` | Agent | `""` | Agent display name |
| `MAX_CONCURRENT_TASKS` | Agent | `1` | Max concurrent tasks |
| `SANDBOX_NAME` | Sandbox | `""` | Sandbox display name |
| `MAX_SESSIONS` | Sandbox | `5` | Max concurrent sessions |
| `SANDBOX_EXEC_TIMEOUT_SECONDS` | Sandbox | `120` | Per-command timeout |
| `SANDBOX_SESSION_INACTIVITY_TIMEOUT_SECONDS` | Sandbox | `300` | Session inactivity timeout |
| `SANDBOX_CAPABILITIES` | Sandbox | `[]` | JSON array of capabilities |
| `API_URL` | Web (server) | `http://localhost:8400` | Server-side API URL |
| `NEXT_PUBLIC_API_URL` | Web (client) | `http://localhost:8400` | Client-side API URL |

---

## 8. Database Migrations

Migrations are owned by the API service and managed with Alembic.

```bash
# Run migrations
cd api && uv run alembic upgrade head

# Generate a new migration after model changes
cd api && uv run alembic revision --autogenerate -m "description"

# Downgrade one step
cd api && uv run alembic downgrade -1
```

---

## 9. Getting Started

```bash
# 1. Configure environment
cp .env.example .env
# Edit .env with your values (especially ANTHROPIC_API_KEY)

# 2. Create Docker network
docker network create crescendo-network

# 3. Start infrastructure
docker compose -f docker-compose.infra.yml up -d

# 4. Run database migrations
cd api && uv run alembic upgrade head && cd ..

# 5. Start application services
docker compose -f docker-compose.app.yml up -d

# 6. Start agent(s)
docker compose -f docker-compose.agents.yml up -d

# 7. Start sandbox(es)
docker compose -f docker-compose.sandboxes.yml up -d
```

---

## 10. Package Management

| Service | Tool | Install Command |
|---|---|---|
| Python services | [uv](https://docs.astral.sh/uv/) | `cd <service> && uv sync` |
| Web frontend | npm | `cd web && npm install` |

---

## 11. Testing

```bash
# API unit tests
cd api && uv run pytest tests/ -v

# Control-plane unit tests
cd control-plane && uv run pytest tests/ -v

# Agent-base unit tests
cd agent-base && uv run pytest tests/ -v

# Sandbox-base unit tests
cd sandbox-base && uv run pytest tests/ -v

# Web frontend tests
cd web && npm test

# E2E tests (requires all services running)
cd e2e-test && uv run pytest tests/ -v
```

### Test Patterns

**Python services**: FastAPI `TestClient` with `app.dependency_overrides[get_db]` injecting an in-memory SQLite session (`StaticPool` for thread safety). Factory functions (`make_agent`, `make_task_def`, `make_sandbox`, `make_submission`) create test data. Control-plane tests disable the scheduler (`SCHEDULER_ENABLED=false`) for isolation.

**Agent-base / Sandbox-base**: Tests create a separate FastAPI app without lifespan. State injected via `app.state`. HTTP calls mocked with `respx`. Async tests use `pytest-asyncio` with `asyncio_mode = "auto"`.

**Web frontend**: Vitest + React Testing Library + jsdom. Explicit `cleanup()` in `afterEach`. `next/navigation` mocked. Container queries for MUI components.

**E2E**: `httpx.Client` against live Docker Compose services. `wait_for_status()` helper polls submissions. Scheduler set to 5s poll interval in Docker for fast cycles.

---

## 12. Structured Logging

All Python services use `python-json-logger` for structured JSON log output. Each service has a `logging_config.py` with `setup_logging()` called at module load.

| Variable | Default | Description |
|---|---|---|
| `LOG_LEVEL` | `INFO` | Logging level |

Log fields: `timestamp`, `name`, `level`, `message` + structured `extra` fields.
