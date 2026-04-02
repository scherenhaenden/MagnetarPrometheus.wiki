# Architecture

## High-Level Shape

```text
UI / App Surface   <->   SDK / Shared Contracts   <->   Backend Runtime
```

Current reality:

- backend runtime: implemented
- shared schemas/contracts: implemented
- application surface: planned, not implemented yet

## What Exists Today

- workflow loader
- execution engine
- evaluator
- executor routing
- context accumulation
- example workflow/module set
- CLI entrypoint
- bootstrap and dependency-readiness flow

## What Is Planned Next

- long-running backend service
- HTTP API
- persistent run storage
- minimal web UI

## What Is Future / Not Yet Started

- desktop shell
- drag-and-drop visual workflow editor

## Important Architectural Decisions

- Python is the first runtime implementation language.
- Shared contracts stay separate from backend internals.
- The future UI is treated as a first-class subsystem, not an afterthought.
- The repository keeps a strict separation between:
  - backend runtime
  - shared SDK/schema boundary
  - future user-facing application layers
- Canonical version stamps use the format `yyyy.MM.dd HH:mm:ss.SSS`.

## Current Execution Flow

```text
run_app.sh
  -> scripts/bootstrap_python.sh
  -> scripts/run_backend.sh
  -> python -m magnetar_prometheus.cli
  -> WorkflowLoader
  -> Engine
  -> PythonExecutor / registered handlers
  -> JSON output to terminal
```

That is a proof-of-concept runtime path, not an always-on service.
