# Roadmap

The current completed baseline is the foundation/runtime/schema slice.

## Completed Baseline

- `ms-01` Foundation Setup
- `ms-02` Core Runtime PoC
- `ms-03` Visual Model Baseline

Important clarification:

`ms-03` being complete means the **shared graph/schema boundary** exists. It
does **not** mean a workflow editor UI already exists.

## Planned Next Milestones

### `ms-04` Service API & Persistence

Goal:

- introduce a long-running backend service
- accept job submissions via HTTP
- record persistent run history

### `ms-05` Minimal Web UI

Goal:

- create the first user-facing application surface
- display run history and workflow details
- move beyond terminal-only interaction

## Current Planning Tasks

- `task-112` Define Bitacora retention and archival flow
- `task-113` Implement HTTP API and local persistence for job submission
- `task-114` Develop a minimal web UI for observing workflows

## Delivery Reality

The repo is not waiting on another round of pure backend abstraction before user
surfaces begin. The explicit next push is toward things a user can see:

- persistent entrypoint
- inspectable runs
- browser-visible interface
