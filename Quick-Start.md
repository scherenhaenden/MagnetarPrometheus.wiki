# ⚡ Quick Start Guide

Welcome to MagnetarPrometheus! Let''s get you running in under 2 minutes.

## 🛠️ Step 1: Environment Setup
Clone and bootstrap the Python environment.

```bash
# 1. Clone the repository
git clone https://github.com/scherenhaenden/MagnetarPrometheus.git
cd MagnetarPrometheus

# 2. Run the automated bootstrap
bash scripts/bootstrap_python.sh
```

## 🏃 Step 2: Run the Example Workflow
Prometheus comes with a pre-configured `email_triage` demo.

```bash
bash scripts/run_backend.sh
```
*This will execute a YAML workflow that mocks email extraction and AI classification.*

## 🧪 Step 3: Verify with Tests
Ensure your environment is stable and meets the 100% coverage requirement.

```bash
bash scripts/run_tests.sh
```

## 📌 What''s Next?
1. **Explore Modules**: Check out the existing modules in `backend/src/magnetar_prometheus/modules/`.
2. **Design a Workflow**: Read the [[Workflows]] guide.
3. **Join the Conversation**: Participate in [GitHub Discussions](https://github.com/scherenhaenden/MagnetarPrometheus/discussions).

---
> **Pro Tip**: Use the `--trace` flag in the CLI (Planned) to see a step-by-step visual of the engine loop!
