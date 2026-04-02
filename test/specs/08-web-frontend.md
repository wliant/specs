# Web Frontend

Next.js 15 App Router application with Material UI 6 for the admin/user interface. Provides task browsing, submission, status tracking, and agent/sandbox management.

**Internal port**: 3000  
**Host port**: 3400

---

## 1. Technology Stack

| Technology | Version | Purpose |
|---|---|---|
| Next.js | 15 | App Router, server/client components, SSR |
| React | 19 | UI rendering |
| MUI | 6 | Component library, theming, dark mode via CSS variables |
| Emotion | 11 | CSS-in-JS (MUI dependency) |
| prism-react-renderer | 2 | JSON syntax highlighting |
| Vitest | 4 | Test runner |
| React Testing Library | 16 | Component testing |

---

## 2. Architecture Principles

- **Server components by default**: All data-fetching pages (dashboard, agents, sandboxes, task catalog, submissions list) are server components. Only interactive features (forms, polling, search/filter, pagination) use client components.
- **API boundary**: The web frontend communicates exclusively with the API service (port 8400). It never contacts the control plane, agents, or sandboxes directly.
- **No backend changes**: The frontend consumes existing API endpoints only.

---

## 3. Theme

### Color Palette

| Token | Light | Dark |
|---|---|---|
| `primary.main` | `#4338CA` (indigo) | `#6366F1` (lighter indigo) |
| `secondary.main` | `#0D9488` (teal) | `#0D9488` (teal) |
| `background.default` | `#F8FAFC` | `#0a1929` |
| `background.paper` | `#FFFFFF` | `#0d2137` |
| `text.primary` | MUI default (dark) | `rgba(255,255,255,0.87)` |
| `text.secondary` | MUI default | `rgba(255,255,255,0.6)` |
| `success.main` | `#16A34A` | `#16A34A` |
| `error.main` | `#DC2626` | `#DC2626` |
| `warning.main` | `#D97706` | `#D97706` |
| `info.main` | `#2563EB` | `#2563EB` |

### Sidebar Colors (constant)

| Token | Value |
|---|---|
| `SIDEBAR_BG` | `#1E1B4B` (dark indigo) |
| `SIDEBAR_TEXT` | `#E0E7FF` (light indigo) |
| `SIDEBAR_WIDTH` | `260px` |

### Typography

- Font family: `"Inter", "Roboto", "Helvetica", "Arial", sans-serif`
- Font loading: `next/font/google` with `Inter({ subsets: ["latin"] })`, applied via `className` on `<body>`
- Button text: `textTransform: "none"` (no all-caps)

### Shape & Overrides

- `borderRadius: 10` (global)
- `MuiButton`: `disableElevation: true`
- `MuiPaper`: `elevation: 0`, border `1px solid var(--mui-palette-divider)`
- `MuiCard`: `variant: "outlined"`

### Dark Mode

- Uses MUI 6 CSS variables mode (`cssVariables: true`)
- SSR flash prevention: `<InitColorSchemeScript attribute="data-mui-color-scheme" />` before `<AppRouterCacheProvider>` in `layout.tsx`
- Toggle: `useColorScheme()` hook in sidebar footer (sun/moon IconButton)
- Persistence: automatic via MUI's `localStorage` key `mui-mode`

---

## 4. Layout

### Desktop (breakpoint `md` and above)

```
┌──────────┬──────────────────────────────────────┐
│          │                                      │
│ Sidebar  │  Container (maxWidth="lg")           │
│ 260px    │  mt: 4, mb: 4                        │
│ fixed    │                                      │
│          │  {page content}                      │
│          │                                      │
│ [toggle] │                                      │
└──────────┴──────────────────────────────────────┘
```

- Sidebar: MUI `Drawer variant="permanent"`, `position: fixed`
- Main content: `marginLeft: 260px` on desktop, `0` on mobile

### Mobile (below `md`)

```
┌──────────────────────────────────────────────────┐
│ [☰]  Crescendo                      (AppBar)    │
├──────────────────────────────────────────────────┤
│                                                  │
│  Container (maxWidth="lg")                       │
│  {page content}                                  │
│                                                  │
└──────────────────────────────────────────────────┘
```

- AppBar: visible only on mobile (`display: { xs: "flex", md: "none" }`)
- Hamburger opens `Drawer variant="temporary"` with same nav content
- CSS-only visibility switching to avoid SSR hydration mismatches

### Navigation Items

| Label | Route | Icon | Active Match |
|---|---|---|---|
| Dashboard | `/` | `DashboardOutlined` | `pathname === "/"` |
| Tasks | `/tasks` | `AssignmentOutlined` | `pathname.startsWith("/tasks")` |
| Submissions | `/submissions` | `ListAltOutlined` | `pathname.startsWith("/submissions")` |
| Agents | `/agents` | `SmartToyOutlined` | `pathname.startsWith("/agents")` |
| Sandboxes | `/sandboxes` | `TerminalOutlined` | `pathname.startsWith("/sandboxes")` |

Active state: `bgcolor: rgba(255,255,255,0.12)`, `borderLeft: 4px solid primary.main`, `fontWeight: 600`.

---

## 5. Pages

### 5.1 Dashboard (`/`)

**Type**: Server component

**Data** (fetched in parallel via `Promise.allSettled`):
- `getTasks()` → task count
- `getAgents()` → agent count
- `getSandboxes()` → sandbox count
- `getSubmissions({ limit: 5 })` → submission total + recent list

**Layout**:
1. Summary cards: 4-column responsive grid (`xs: repeat(2)`, `md: repeat(4)`). Each shows icon (secondary color), count (h4 bold), label.
2. Recent submissions table: Last 5. Columns: Status (Chip), Task Type, Created, View link.

**Resilience**: `Promise.allSettled` ensures partial failures don't break the page. Failed sections show `"—"`.

### 5.2 Task Catalog (`/tasks`)

**Type**: Server + client (`TaskCatalogClient.tsx`)

**Server**: Fetches `getTasks()`, passes to client.

**Client**:
- Search: `TextField` with `SearchOutlined` adornment. Filters by `name`, `description`, `task_type` (case-insensitive).
- Agent filter: `Select` dropdown from unique `agent_id` values. Shown only when `agentIds.length > 1`.
- Grid: Responsive (`xs: 1fr`, `sm: repeat(2)`, `md: repeat(3)`). Renders `TaskCard` per task.
- Empty state: "No tasks match your search."

### 5.3 Task Form (`/tasks/[taskType]`)

**Type**: Server + client (`TaskFormClient.tsx`)

**Server**: Fetches `getTask(taskType)`. `NOT_FOUND` → `notFound()`.

**Client**:
- Displays task name, description, sandbox requirement chips.
- Renders `DynamicForm` inside a `Paper` container.
- Shows `completion_schema` and `failure_schema` as read-only JSON views (via `JsonView`) below the form when defined.
- On submit: calls `submitTask(task_type, values)`, then `router.push(/submissions/{id})`.

### 5.4 Submissions List (`/submissions`)

**Type**: Server + client (`SubmissionsClient.tsx`)

**Server**: Fetches `getSubmissions({ limit: 20 })`, passes as `initialData`.

**Client**:
- Status filter: `Select` (All, Pending, Running, Completed, Failed). Re-fetches on change, resets to page 0.
- Table columns: Status (Chip), Task Type, Agent (or "—"), Progress (percentage or "—"), Retries, Created (`toLocaleString`), View link.
- Pagination: `TablePagination` with `rowsPerPage=20`, backed by API `limit`/`offset`/`total`.
- Loading: `LinearProgress` during page changes.
- Empty state: "No submissions found." (colSpan=7, centered)

**Status chip colors**:

| Status | MUI Color |
|---|---|
| `pending` | `default` |
| `running` | `info` |
| `completed` | `success` |
| `failed` | `error` |

### 5.5 Submission Detail (`/submissions/[submissionId]`)

**Type**: Client component (polling)

- Polls `getSubmission(submissionId)` every 3 seconds via `setInterval`.
- Stops on terminal statuses (`completed`, `failed`).
- Uses cancellation flag and interval cleanup on unmount.
- Shows `Skeleton` during initial load.

**Layout**:
1. Header: "Submission" title + "Back to Task" button
2. Metadata: ID, task type, timestamps (created, started, completed)
3. `SubmissionStatus` component: status chip, progress bar, result/error (via `JsonView`)
4. Input section: `JsonView` showing submission input

### 5.6 Agents (`/agents`)

**Type**: Server + client (`AgentsClient.tsx`)

**Server**: Fetches `getAgents()`, passes as `initialAgents`.

**Client**:
- Header: "Agents" + "Add Agent" button (variant=contained).
- Table: Name, Base URL (monospace), Task Types (outlined chips), Registered (`created_at`), View link, Delete (IconButton).
- Add dialog: Name + Base URL fields. Calls `addAgent()`, refreshes list. Shows errors (409, 502).
- Delete dialog: Confirmation by name. Calls `deleteAgent()`, refreshes. Shows error on 409 (in-flight).
- Error display: Dismissible `Alert severity="error"`.
- Empty state: "No agents registered."

### 5.7 Agent Detail (`/agents/[agentId]`)

**Type**: Server component

- Fetches `getAgent(agentId)`. `NOT_FOUND` → `notFound()`.
- Shows agent name, ID, base URL (monospace), created/synced timestamps.
- Task definitions: each in a `Paper` card with name, description, sandbox chips, "Open Task" link.

### 5.8 Sandboxes (`/sandboxes`)

**Type**: Server + client (`SandboxesClient.tsx`)

**Server**: Fetches `getSandboxes()`, passes as `initialSandboxes`.

**Client**:
- Header: "Sandboxes" + "Add Sandbox" button.
- Table: Name, Base URL (monospace), Capabilities (chips with `Tooltip` showing description), Registered, Delete.
- Add/Delete dialogs: Same pattern as agents.
- Empty state: "No sandboxes registered."

---

## 6. Components

### 6.1 DynamicForm

Schema-driven form renderer. Accepts `InputSchema` and generates fields.

**Field type mapping**:

| Schema Type | Condition | Component | MUI Element |
|---|---|---|---|
| `boolean` | — | `BooleanField` | `Switch` |
| `string` | `enum` present | `EnumField` | `Select` with `MenuItem` |
| `string` | `format: "textarea"` | `TextareaField` | `TextField multiline` (minRows=2, auto-resize) |
| `number` / `integer` | — | `NumberField` | `TextField type="number"` (scroll guard, range hint) |
| `array` | — | `ArrayField` | `Autocomplete multiple freeSolo` (styled chips, limitTags) |
| `string` | default | `StringField` | `TextField` |

**Validation** (client-side, on submit):
- Required: checks empty string, null, undefined, empty array
- String: `minLength`, `maxLength`
- Number/Integer: `minimum`, `maximum`, integer check for `integer` type
- Array: `minItems`, `maxItems`

**Features**:
- Divider inserted every 5 fields (when total > 5)
- Default values from schema `default` property
- Number type coercion on output
- `noValidate` on form element (bypasses browser native validation)
- Submit error display via `Alert`

### 6.2 JsonView

Syntax-highlighted JSON display with copy-to-clipboard.

- Renders `JSON.stringify(data, null, 2)` via `prism-react-renderer` `<Highlight>`
- Theme-aware: `themes.vsDark` in dark mode, `themes.vsLight` in light mode
- Copy button: `IconButton` with `ContentCopyIcon`, top-right corner
- Copied feedback: `Tooltip` shows "Copied!" for 1.5 seconds

### 6.3 SubmissionStatus

- Status chip (color-coded by status)
- Progress bar: `determinate` when `progress_percentage` available or completed (100%), `indeterminate` when running without percentage
- Progress message below bar
- Result: rendered via `JsonView` (completed)
- Error: rendered via `JsonView` (failed) — error is a structured JSON object

### 6.4 TaskCard

Card for task catalog grid. `CardActionArea` links to `/tasks/[taskType]`. Shows name, description (3-line clamp), sandbox requirement chips.

---

## 7. API Client

Typed fetch wrapper in `api.ts`. Base URL: `API_URL` (server-side) or `NEXT_PUBLIC_API_URL` (client-side), fallback `http://localhost:8400`. All GET requests use `cache: "no-store"`.

### Functions

| Function | Method | Path |
|---|---|---|
| `getTasks()` | GET | `/tasks` |
| `getTask(taskType)` | GET | `/tasks/{taskType}` |
| `submitTask(taskType, input)` | POST | `/tasks/{taskType}/submit` |
| `getSubmissions(params?)` | GET | `/submissions` |
| `getSubmission(submissionId)` | GET | `/submissions/{submissionId}` |
| `getAgents()` | GET | `/agents` |
| `getAgent(agentId)` | GET | `/agents/{agentId}` |
| `addAgent(request)` | POST | `/agents` |
| `deleteAgent(agentId)` | DELETE | `/agents/{agentId}` |
| `getSandboxes()` | GET | `/sandboxes` |
| `getSandbox(sandboxId)` | GET | `/sandboxes/{sandboxId}` |
| `addSandbox(request)` | POST | `/sandboxes` |
| `deleteSandbox(sandboxId)` | DELETE | `/sandboxes/{sandboxId}` |

### Error Handling

`ApiRequestError` extends `Error` with a `code` property. On non-OK response, parses the ADR-013 error body. Falls back to `REQUEST_FAILED` code.

---

## 8. TypeScript Types

All types mirror the API's Pydantic response schemas. Key types:

| Type | Key Fields |
|---|---|
| `TaskSummary` | `task_type`, `name`, `description`, `sandbox_requirements`, `agent_id` |
| `TaskDetail` | extends summary + `input_schema`, `completion_schema?`, `failure_schema?`, `retry_policy`, `lease_duration_seconds` |
| `SubmissionSummary` | `submission_id`, `task_type`, `status`, `agent_id?`, `progress_percentage?`, `progress_message?`, `retry_count`, `created_at`, `started_at?` |
| `SubmissionDetail` | extends summary + `input`, `result?`, `error?`, `completed_at?` |
| `AgentListItem` | `agent_id`, `name`, `base_url`, `created_at`, `synced_at`, `task_types` |
| `AgentDetail` | same but `task_definitions: TaskDetail[]` instead of `task_types` |
| `SandboxListItem` | `sandbox_id`, `name`, `base_url`, `created_at`, `synced_at`, `capabilities: SandboxCapability[]` |
| `SandboxCapability` | `capability`, `name`, `description?`, `metadata?` |
| `InputSchema` | `type: "object"`, `properties: Record<string, JSONSchemaProperty>`, `required?: string[]` |
| `JSONSchemaProperty` | `type`, `format?`, `title?`, `description?`, `default?`, `enum?`, min/max constraints |
| `AddAgentRequest` / `AddSandboxRequest` | `name`, `base_url` |
| `RemoveResponse` | `id`, `status` |

The `error` field on `SubmissionDetail` is `Record<string, unknown> | null` (structured JSON object, not a string).

---

## 9. Testing

**Framework**: Vitest + React Testing Library + jsdom

**Setup**: `afterEach` runs explicit `cleanup()` for MUI component isolation.

| Test File | Count | Coverage |
|---|---|---|
| `DynamicForm.test.tsx` | 9 | All 6 field types, defaults, validation, submission, error display |
| `SubmissionStatus.test.tsx` | 5 | Status chips, progress bar, result/error display |
| `TaskCard.test.tsx` | 4 | Rendering, links, sandbox chips |
| `SubmissionsTable.test.tsx` | 5 | Table rows, agent display, empty state, links |
| `TaskCatalogClient.test.tsx` | 4 | Cards, search filtering, empty states |
| `AgentsClient.test.tsx` | 7 | Table, add/delete dialogs, error handling |
| `SandboxesClient.test.tsx` | 7 | Table, capability chips, add/delete dialogs |
| **Total** | **41** | |

**Mocking**: `next/navigation` mocked for `useRouter`/`usePathname`.

---

## 10. Build & Deployment

- **Dockerfile base image**: `node:24-alpine`
- **Build output**: Next.js `standalone` mode (`output: "standalone"` in `next.config.ts`)
- **Container port**: 3000 (mapped to 3400 on host)
- **Environment variables**:
  - `API_URL` — server-side API base URL (Docker: `http://api:8000`)
  - `NEXT_PUBLIC_API_URL` — client-side API base URL (default: `http://localhost:8400`)

---

## 11. File Structure

```
web/src/
├── theme.ts
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── tasks/
│   │   ├── page.tsx
│   │   ├── TaskCatalogClient.tsx
│   │   └── [taskType]/
│   │       ├── page.tsx
│   │       └── TaskFormClient.tsx
│   ├── submissions/
│   │   ├── page.tsx
│   │   ├── SubmissionsClient.tsx
│   │   └── [submissionId]/
│   │       └── page.tsx
│   ├── agents/
│   │   ├── page.tsx
│   │   ├── AgentsClient.tsx
│   │   └── [agentId]/
│   │       └── page.tsx
│   └── sandboxes/
│       ├── page.tsx
│       └── SandboxesClient.tsx
├── components/
│   ├── Sidebar.tsx
│   ├── MobileAppBar.tsx
│   ├── Providers.tsx
│   ├── JsonView.tsx
│   ├── TaskCard.tsx
│   ├── DynamicForm.tsx
│   ├── SubmissionStatus.tsx
│   └── fields/
│       ├── StringField.tsx
│       ├── TextareaField.tsx
│       ├── NumberField.tsx
│       ├── BooleanField.tsx
│       ├── EnumField.tsx
│       ├── ArrayField.tsx
│       └── index.ts
├── lib/
│   ├── types.ts
│   └── api.ts
└── __tests__/
    ├── setup.ts
    └── components/
        ├── DynamicForm.test.tsx
        ├── SubmissionStatus.test.tsx
        ├── TaskCard.test.tsx
        ├── SubmissionsTable.test.tsx
        ├── TaskCatalogClient.test.tsx
        ├── AgentsClient.test.tsx
        └── SandboxesClient.test.tsx
```
