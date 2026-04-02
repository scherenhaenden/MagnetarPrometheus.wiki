# Governance

MagnetarPrometheus is governed through repo-root project documents rather than a
separate project-management platform hidden from the codebase.

## Core Governance Files

- `PLAN.md`
- `STATUS.md`
- `BITACORA.md`
- `RULES.md`
- `TESTING.md`
- `BRANCHING_MODEL.md`
- `WIP_GUIDELINES.md`
- `CONTRIBUTING.md`

## Core Rules

- tasks move through explicit states
- meaningful changes are logged in `BITACORA.md`
- work should be user-incremental when possible
- parallel work should use disjoint write ownership
- documentation must state clearly whether a change is user-visible or internal-only

## Task Lifecycle

```text
planned -> ready -> in_progress -> in_review -> done
```

`done` means the scoped slice is complete. It does not automatically mean the
whole product vision is complete.

## Versioning

Canonical release/runtime stamps use:

`yyyy.MM.dd HH:mm:ss.SSS`

This is separate from the PEP-440 semantic versions used in Python package
metadata.

## Current Governance Gap

The repository still needs a fuller retention/archive flow for older Bitacora
history so the root logbook stays current and scannable while longer-lived
history moves into GitHub Discussions and the wiki.
