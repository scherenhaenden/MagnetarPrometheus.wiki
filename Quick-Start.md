# Quick Start

This guide reflects the **current implemented slice**, which is the backend
workflow runtime and CLI path.

## 1. Clone The Repository

```bash
git clone https://github.com/scherenhaenden/MagnetarPrometheus.git
cd MagnetarPrometheus
```

## 2. Run The Current Product Slice

```bash
bash run_app.sh
```

This is the simplest supported entrypoint today. It bootstraps the Python
environment if needed, runs the bundled example workflow, and prints the final
run state as JSON.

## 3. Run A Specific Workflow File

```bash
bash run_app.sh --workflow backend/src/magnetar_prometheus/modules/email_module/email_triage.yaml
```

## 4. Validate The Repository

```bash
bash scripts/run_tests.sh
```

The standard validation path currently enforces:

- backend and SDK tests
- 100 percent coverage for the implemented scope
- explicit reporting of unimplemented placeholder tiers

## Important Limitation

There is no browser UI or desktop app to launch yet. The current user-facing
surface is still the CLI.
