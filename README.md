# TraceMind

**TraceMind** is a runtime-aware debugging platform for agentic software engineering. It executes code in isolated sandboxes, captures structured runtime traces, exposes selective trace queries over REST and MCP, and uses that evidence for AI-assisted diagnosis, repair, and evaluation.

---

## Overview

TraceMind is built around a simple idea: debugging agents should not need the full source file and a full execution trace by default. Instead, the system records runtime evidence during execution and lets tools (or an agent) retrieve only the context that is relevant to the current debugging state.

The project currently includes:

- A web playground for running **Python 3** and **Java 17** code
- Docker-sandboxed execution with structured runtime results
- Runtime tracing and an in-memory trace store
- Selective trace-query APIs (REST)
- An MCP server that exposes the same trace-query capabilities as tools
- A debugging agent for diagnosis (`/debug/diagnose`)
- A fixer agent for automated repair attempts (`/debug/fix`)
- Evaluation workflows for baseline vs. dynamic-context experiments
- A React frontend for execution, diagnosis, fix review, and evaluation

---

## Key Capabilities

### Code execution playground
- Monaco-based editor with language selection and starter templates
- Python and Java sandbox execution
- Captures `stdout`, `stderr`, `exit_code`, `execution_time`, and `status`
- Includes an interactive terminal UI; a WebSocket execution route (`/ws/execute`) is implemented in the backend (see note in API section)

### Runtime tracing and query
- Each execution gets an `execution_id`
- Traces are stored in a replaceable in-memory trace store
- Query only the evidence you need:
  - execution metadata
  - error context
  - stack / frames
  - frame variables
  - source context window
  - bounded execution path
  - event lookup and filtered search

### MCP debugging interface
- MCP endpoint mounted at `http://localhost:8000/mcp` (Streamable HTTP)
- Reuses the same read-only `TraceQueryService` as the REST API
- Exposes debugging tools for selective runtime inspection
- Designed for future/agent-driven debugging workflows

### AI debugging and repair
- `POST /debug/diagnose`: produces a structured diagnosis from runtime evidence
- `POST /debug/fix`: runs diagnosis + repair attempts and validates results
- Supports `dynamic` (curated context) and `baseline` (full-context style) modes

### Evaluation (Milestone 8)
- Fixed benchmark tasks (Python/Java)
- Single-run and paired baseline-vs-dynamic experiment endpoints
- Experiment logging/export (`CSV`) and evaluation summaries/events

---

## Architecture

```text
User Code (Python / Java)
        │
        ▼
React + Monaco Frontend
        │
        ├─ POST /execute (REST)
        └─ WS /ws/execute (interactive stdin)
        │
        ▼
FastAPI Backend
        │
        ▼
CodeExecutionService
        │
   ┌────┴────┐
   ▼         ▼
Python     Java
Executor   Executor
   │         │
   └────┬────┘
        ▼
 Docker Sandbox Container
 (network disabled, memory/CPU limits, timeout)
        │
        ▼
 stdout / stderr / exit code / timing
        │
        ▼
 TraceBuilder  ──►  In-Memory Trace Store
                         │
                         ▼
                  TraceQueryService
                    │          │
                    ▼          ▼
                REST API      MCP Server (/mcp)
                    │          │
                    └────┬─────┘
                         ▼
               Debugging / Fixer Agents
                         │
                         ▼
               Diagnosis / Repair / Evaluation
```

---

## Repository Structure

```text
.
├── backend/
│   ├── app/
│   │   ├── main.py                 # FastAPI app, CORS, MCP mount, routers
│   │   ├── logging_config.py
│   │   ├── models/                 # Execution/trace request-response models
│   │   ├── routes/                 # execute, traces, debug, fix, websocket
│   │   ├── services/
│   │   │   ├── executor.py         # Language dispatch + trace persistence
│   │   │   ├── executors/          # Docker sandbox executors (Python/Java)
│   │   │   ├── tracing/            # Trace builder
│   │   │   ├── trace_store/        # In-memory trace store abstraction
│   │   │   ├── trace_query_service.py
│   │   │   └── mcp_telemetry.py
│   │   ├── mcp/                    # MCP server and tool definitions
│   │   ├── agent/                  # Curator, debugger, fixer, LLM client, models
│   │   └── evaluation/             # Benchmarks, logging, routes, evaluation service
│   ├── docker/
│   │   ├── python/Dockerfile
│   │   └── java/Dockerfile
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/             # Editor, output, diagnosis, diff, evaluation UI
│   │   ├── services/               # API clients (execution/debug/fix/evaluation)
│   │   └── utils/
│   ├── package.json
│   └── .env.example
├── docs/                           # Project papers/slides/assets
├── docker-compose.yml
└── README.md
```

---

## Technology Stack

### Frontend
- React 18 + Vite
- Monaco Editor (`@monaco-editor/react`)
- Axios
- Lucide React
- Vanilla CSS

### Backend
- FastAPI (Python)
- Uvicorn
- Pydantic v2
- Docker SDK for Python
- MCP Python SDK (`mcp`)

### AI / Agent Layer
- LangChain + OpenRouter/Google GenAI integrations (provider-configurable via env)
- Custom context curator and trace-query-driven debugging/fixing workflow

### Execution Sandbox
- Docker Engine / Docker Desktop
- Python 3.11 runtime image
- Eclipse Temurin / OpenJDK 17 runtime image

---

## Prerequisites

- Python 3.11+
- Node.js 18+ and npm
- Docker Engine / Docker Desktop (running)
- An LLM API key configured in `backend/.env` for `/debug/*` and evaluation agent runs (execution/tracing can run without it)

---

## Setup

### Option A: Run with Docker Compose (recommended)

1. Build the sandbox executor images (required by the backend execution service):

```bash
docker build -t runtime-debugger-python ./backend/docker/python
docker build -t runtime-debugger-java ./backend/docker/java
```

2. Create environment files (optional but recommended):

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

3. Start the app:

```bash
docker-compose up --build
```

Services:
- Frontend: `http://localhost:5173`
- Backend: `http://localhost:8000`
- Health check: `http://localhost:8000/health`

> Note: The compose setup runs the backend/frontend containers, but code execution still launches sandbox containers via the Docker socket. The `runtime-debugger-python` and `runtime-debugger-java` images must exist locally.

### Option B: Run locally (manual)

#### 1. Build sandbox images

```bash
docker build -t runtime-debugger-python ./backend/docker/python
docker build -t runtime-debugger-java ./backend/docker/java
```

#### 2. Backend setup

```bash
cd backend
python -m venv venv

# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
# Linux/macOS
# source venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
```

Set at least `OPENROUTER_API_KEY` in `backend/.env` if you plan to use diagnosis/fix/evaluation agent features.

#### 3. Frontend setup

```bash
cd frontend
npm install
cp .env.example .env
```

---

## Running the Application

### Start backend

From `backend/`:

```bash
uvicorn app.main:app --reload --port 8000
```

### Start frontend

From `frontend/`:

```bash
npm run dev
```

Open `http://localhost:5173`.

---

## Configuration

### Backend (`backend/.env`)

| Variable | Purpose | Default (example) |
|---|---|---|
| `PORT` / `HOST` | API bind settings | `8000` / `0.0.0.0` |
| `CORS_ORIGINS` | Allowed frontend origins (comma-separated) | local Vite origins |
| `PYTHON_IMAGE` | Python sandbox image name | `runtime-debugger-python` |
| `JAVA_IMAGE` | Java sandbox image name | `runtime-debugger-java` |
| `EXECUTION_TIMEOUT` | Sandbox timeout (seconds) | `5.0` |
| `MAX_MEMORY` | Container memory limit | `256m` |
| `MAX_CPUS` | Container CPU limit | `1.0` |
| `TRACE_MAX_EVENTS` | Max trace events captured per execution | `2000` |
| `TRACE_MAX_SOURCE_RADIUS` | Max source radius for trace queries | `50` |
| `TRACE_MAX_QUERY_EVENTS` | Max events returned by query paths | `500` |
| `OPENROUTER_API_KEY` | API key for LLM-backed agent features | (required for agent features) |
| `LLM_MODEL` | Model identifier | `openrouter/free` |
| `MAX_CONTEXT_CALLS` | Curator tool-call budget | `10` |
| `MAX_CONTEXT_EVENTS` | Curator event budget | `50` |
| `MAX_CONTEXT_LINES` | Curator source-line budget | `100` |

### Frontend (`frontend/.env`)

| Variable | Purpose | Default |
|---|---|---|
| `VITE_API_URL` | Backend base URL used by the browser | `http://localhost:8000` |

---

## API Summary

### Execution
- `POST /execute` — execute Python/Java code in a sandbox and return structured output + `execution_id`
- `WS /ws/execute` (implemented in `backend/app/routes/ws_execution.py`) — interactive execution WebSocket for streamed stdout/stderr/stdin/exit events. **Note:** this router is not currently registered in `backend/app/main.py`, so it is not exposed by the default FastAPI app unless wired in.

### Trace queries
- `GET /executions/{execution_id}`
- `GET /executions/{execution_id}/error`
- `GET /executions/{execution_id}/stack`
- `GET /executions/{execution_id}/frames/{frame_id}/variables`
- `GET /executions/{execution_id}/source?file=...&line=...&radius=...`
- `GET /executions/{execution_id}/path?before_event=&after_event=&max_events=...`
- `GET /executions/{execution_id}/events/{event_id}`
- `POST /executions/{execution_id}/search`

### Debugging and repair
- `POST /debug/diagnose` — generate a structured diagnosis from execution trace evidence
- `POST /debug/fix` — attempt automated fix generation/validation for a traced execution

### Evaluation
- `GET /evaluation/benchmarks`
- `GET /evaluation/benchmarks/{bug_id}`
- `POST /evaluation/run`
- `POST /evaluation/run-paired`
- `GET /evaluation/experiments`
- `GET /evaluation/experiments/{evaluation_id}/summary`
- `GET /evaluation/experiments/{evaluation_id}/events`
- `GET /evaluation/export/csv`
- `POST /evaluation/import`
- `DELETE /evaluation/results` (alias: `DELETE /evaluation/experiments`)

### Health
- `GET /health`

---

## Example: Execute Code

### Request

`POST /execute`

```json
{
  "language": "python",
  "code": "def divide(a, b):\n    return a / b\n\nprint(divide(10, 0))",
  "stdin": ""
}
```

### Response (shape)

```json
{
  "status": "runtime_error",
  "language": "python",
  "stdout": "",
  "stderr": "Traceback ... ZeroDivisionError: division by zero",
  "exit_code": 1,
  "execution_time": 0.12,
  "execution_id": "..."
}
```

The trace is stored separately and queried via `/executions/{execution_id}/...` or MCP tools.

---

## MCP Server

TraceMind exposes trace-query tools through MCP so an agent can inspect runtime evidence selectively.

### Start (recommended for shared trace store)

Run the FastAPI app (MCP is mounted in-process at `/mcp`):

```bash
uvicorn app.main:app --reload --port 8000
```

This is important because the trace store is in-memory. Running MCP inside the same FastAPI process allows MCP tools to query executions created by `POST /execute`.

### MCP endpoint

- Streamable HTTP: `http://localhost:8000/mcp`

### Standalone stdio mode (development)

```bash
python -m app.mcp.server
```

This mode is useful for MCP client development, but it uses a separate in-process memory store and will not see executions created by a separately running FastAPI server.

### Available MCP tools

- `get_error_context`
- `get_stack_trace`
- `get_frame_variables`
- `get_source_context`
- `get_execution_path`
- `get_event`
- `search_trace`

### Quick MCP Inspector check

1. Start the backend (`uvicorn app.main:app --reload --port 8000`)
2. Run an execution via `POST /execute` and copy `execution_id`
3. In another terminal:

```bash
cd backend
npx @modelcontextprotocol/inspector --server-url http://localhost:8000/mcp --transport http
```

4. Connect in the Inspector UI and call a tool such as `get_error_context`

---

## Dynamic Context Curation (Research Focus)

Instead of sending the full source and full trace to an LLM, TraceMind supports a curated debugging flow:

```text
Execution -> Runtime Trace -> Trace Query Service -> MCP/Agent -> Diagnosis / Repair
```

The curation layer is designed to:
- retrieve evidence incrementally (error -> stack -> variables -> source)
- enforce budgets (tool calls, events, source lines)
- reduce irrelevant context while preserving debugging usefulness
- log telemetry for baseline vs. dynamic comparisons

This is the core research direction behind TraceMind's agentic debugging workflow.

---

## Security and Isolation Notes

Current sandbox controls include:
- isolated Docker container per execution
- network disabled (`--network none`)
- memory limit (default `256m`)
- CPU limit (default `1.0`)
- execution timeout (default `5s` for REST executor path)
- non-root container user (`sandboxuser`)
- temporary workspace cleanup / container removal

### Limitations (MVP)
- The sandbox is an MVP isolation layer, not a production-grade multi-tenant sandbox (e.g., gVisor/Firecracker/Wasm isolation)
- Trace storage is in-memory (not durable across process restarts)
- MCP and REST share traces only when running in the same backend process
- Java tracing is MVP-level (structured events derived from source/JVM output), not full JVM bytecode-level stepping
- LLM-backed diagnosis/fix quality depends on model/provider configuration and API availability

---

## Development Notes

- Frontend production build: `cd frontend && npm run build`
- Backend tests (if/when present in your workflow): run from `backend/` with the virtual environment activated
- Generated local artifacts such as virtual environments, `node_modules`, logs, and experiment outputs should not be committed

---

## License / Status

This repository is an active research/prototype project. See the `docs/` folder for related project materials and experiments. No license file is currently included in this repository.
