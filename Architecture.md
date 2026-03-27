# 🏛️ System Architecture

MagnetarPrometheus is architected for **Extreme Decoupling** and **Deterministic Execution**.

## 🧩 Component Breakdown

### 1. The Core Engine (`backend/core/`)
The "Heart" of the system. It handles the state machine, topological sorting of steps, and the main execution loop. It is strictly non-blocking and relies on the **Executor Router** for heavy lifting.

### 2. The Context Manager (`backend/core/context_manager.py`)
Manages the **RunContext**—the immutable (snapshot-based) record of truth. It ensures that every step receives exactly the data it needs and that outputs are merged safely without corruption (Issue #24).

### 3. The Executor Layer (`backend/executors/`)
The abstraction that makes Prometheus language-neutral. 
- **PythonExecutor**: Runs local Python classes/functions.
- **HTTPExecutor**: (Planned) Calls remote services.
- **ProcessExecutor**: (Planned) Runs isolated binary programs.

## 🔄 Data Flow Model
```mermaid
sequenceDiagram
  participant U as User/CLI
  participant L as WorkflowLoader
  participant E as Engine
  participant C as ContextManager
  participant R as ExecutorRouter

  U->>L: Load email_triage.yaml
  L->>E: Start Run
  loop Step Resolution
    E->>C: Get current context
    E->>R: Route Step (e.g., ai.classify)
    R->>E: Return StepResult
    E->>C: Apply changes & log history
  end
  E->>U: Final RunContext JSON
```

## 🛠️ Key Technical Decisions
- **No Global State**: Everything is passed through the context.
- **Mini-DSL for Conditions**: (In Design) A safe subset of expressions to avoid `eval()` (Issue #35).
- **Module Isolation**: Modules (`backend/modules/`) are portable folders with their own manifests.

Ref: [[Workflows]], [[Roadmap]]
