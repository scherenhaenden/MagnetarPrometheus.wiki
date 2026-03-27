# ⚙️ Workflow Engineering

Workflows are Directed Acyclic Graphs (DAGs) that define the "Intent" of your automation.

## 🧪 Anatomy of a Step
A step is a discrete unit of work.

```yaml
steps:
  ai_decision:
    type: ai.classify          # The technical "what"
    executor: python           # The runtime "how"
    config:                    # Static settings
      model: gpt-4
      prompt_template: ./prompts/classify.txt
    next:                      # The logical "where"
      mode: conditional
      conditions:
        - when: "$.data.score > 0.8"
          go_to: auto_approve
        - when: "default"
          go_to: manual_review
```

## 🔄 The Lifecycle of a Run
1. **Bootstrap**: System detects dependencies (Issue #5).
2. **Load**: `WorkflowLoader` parses the YAML and validates schemas.
3. **Execute**: `Engine` traverses steps.
4. **Persist**: `ContextManager` saves state (Memory/JSON/SQLite).

## 💡 Best Practices
- **Atomic Steps**: One step, one responsibility.
- **Explicit Mapping**: Use JSON-Path (`$.step_id.output.key`) to pipe data.
- **Idempotency**: Ensure steps can be safely retried.

Ref: [[Architecture]], [[Quick Start]]
