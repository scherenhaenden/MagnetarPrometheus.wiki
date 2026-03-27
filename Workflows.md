# Workflow Design & Execution

Workflows in MagnetarPrometheus are Directed Acyclic Graphs (DAGs) defined in YAML.

## Workflow Schema
```yaml
id: email_triage
steps:
  step_a:
    type: email.fetch
    next: step_b
  step_b:
    type: ai.classify
    next:
      mode: conditional
      conditions:
        - when: "$.data.category == 'spam'"
          go_to: delete
```

## Step Lifecycle
1. **Initialization**: Engine loads the step definition.
2. **Execution**: Executor performs the task.
3. **Result**: Step returns a `StepResult` with output and a suggested next step.
4. **Context Merge**: Engine merges the output into the global `RunContext`.
