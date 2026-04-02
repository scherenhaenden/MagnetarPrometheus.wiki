# MagnetarPrometheus Wiki

MagnetarPrometheus is a workflow orchestration project that currently ships a
working **backend proof of concept**, not a finished end-user application.

What is real today:

- a Python workflow engine
- a CLI execution path
- bootstrap and dependency-preparation flow
- shared schemas and SDK models
- CI/test automation with strict coverage enforcement

What is not real yet:

- a long-running service runtime
- a job-submission HTTP API
- persistent run history
- a working web UI
- a desktop application shell

The project is therefore best understood as:

- runtime core: implemented
- shared contract layer: implemented
- user-facing application surface: planned, not yet delivered

## Start Here

- [[Quick Start]]
- [[Architecture]]
- [[Roadmap]]
- [[Governance]]
- [[Workflows]]
- [[Archived Bitacora Summaries]]

## Current Product Reality

The current runnable path is:

```bash
bash run_app.sh
```

That command:

1. prepares the local Python environment
2. runs the bundled example workflow
3. prints the final workflow state as JSON
4. exits

That means the current product is a **CLI-driven proof of concept**, not an
interactive browser or desktop application.

## Project Direction

The active next slices are:

- service API and persistence
- minimal web UI

The current planned web direction is Angular-based. React is intentionally not
the target for the future web surface.
