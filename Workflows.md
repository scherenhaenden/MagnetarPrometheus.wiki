# Workflows

MagnetarPrometheus workflows are currently authored as YAML and executed by the
Python backend runtime.

## What A Workflow Contains

- workflow metadata
- a start step
- step definitions
- routing information
- optional conditional next-step logic

## Current Execution Model

Today the runtime:

1. loads a workflow from YAML
2. validates it through the backend/shared contract layer
3. executes steps serially
4. accumulates context/history
5. returns final structured state

## Important Current Limitation

Workflows are still authored manually as files. There is no visual builder yet.

## Example Shape

```yaml
steps:
  classify:
    type: ai.classify
    executor: python
    next:
      mode: conditional
      conditions:
        - when: "context['ai'].get('decision') == 'branch_a'"
          go_to: step_a
        - when: "context['ai'].get('decision') == 'branch_b'"
          go_to: step_b
```

## Planned Next Workflow Surfaces

- job submission through a service API
- persistent run history
- browser-visible run inspection
- future visual authoring surface
