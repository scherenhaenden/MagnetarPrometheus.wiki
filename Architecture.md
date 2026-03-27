# System Architecture

MagnetarPrometheus is a modular, event-driven workflow orchestration engine. It follows the **Magnetar Canonical Project Model** for decoupled components.

## High-Level Structure
- **Core Engine**: Orchestrates the DAG execution loop, resolves next steps, and manages retries.
- **Context Manager**: Handles the stateful `RunContext` with pluggable persistence adapters.
- **Executor Router**: Dispatches steps to their respective technical runtimes (Python, HTTP, etc.).
- **Shared SDK**: The language-neutral contract layer for workflow models and step results.

## Key Design Principles
1. **File-First**: Everything is stored as JSON/YAML/JSONL.
2. **Package-Centric**: Modules are self-contained with manifests and logic.
3. **Language Neutral**: The engine communicates with executors via JSON-based contracts.
