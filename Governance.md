# ⚖️ Governance & Compliance

MagnetarPrometheus is a **Canonically Governed Project**. Every decision, task, and blocker is recorded and auditable.

## 📝 Required Files (The Golden Set)
| File | Purpose |
| :--- | :--- |
| **BITACORA.md** | Reverse-chronological log of all major decisions. |
| **PLAN.md** | Source of truth for milestones and tasks. |
| **STATUS.md** | Daily health and risk reports. |
| **RULES.md** | Mandatory naming and process rules. |

## 🚦 Task Lifecycle
Transitions must follow this path:
`planned` ➔ `ready` ➔ `in_progress` ➔ `in_review` ➔ `done`

> **Note**: A task is only `done` when 100% test coverage is verified.

## 🌳 Branching Strategy
- **Master**: Production-ready code only.
- **Develop**: Aggregation branch (optional).
- **Feature/Fix**: `feature/harden-engine`, `fix/null-pointer`.

## 🔢 Versioning Standard
We use the **Canonical Timestamp Format**:
`yyyy.MM.dd HH:mm:sss` (e.g., `2026.03.27 10:55:042`)
*Separated from PEP-440 semantic versions used for internal Python packaging (Issue #43).*

---
*For more details on review hygiene, see [[Issue #42-#50|https://github.com/scherenhaenden/MagnetarPrometheus/issues?q=is%3Aissue+is%3Aopen+label%3Astatus%3Afollow-up]]*
