# Task Packet: T010-source-cleanup

Mode: `audited`
Role route: `coder` → `/Users/bigo/.agents/skills/enloom/prompt-assets/coder.md`
C12 dispatch preflight: independent sub-agent availability = `yes`

## 1. Goal

- Positive objective: remove the exact 16 unreachable legacy source files from `clear-mind-skill`, leaving the P1 four-file runtime surface and preserving all historical records.
- Anti-goal: do not change the installed copy, Enloom, root docs, archive/history, `.clear-mind` records, or any control-owned Enloom file.

## 2. Inputs/State

- Accepted T008 and T009 audit outputs/reports/review results.
- Current P1 owners: `clear-mind-skill/SKILL.md`, `references/trigger-contract.md`, `references/honest-limitations.md`, `references/templates/decision.md`.
- Exact deletion set:
  - `references/explore-method.md`, `plan-method.md`, `review-method.md`, `askbq-framework.md`, `source-priority.md`, `search-strategy.md`, `feasibility-framework.md`, `analogy-framework.md`, `expansion-framework.md`, `whole-picture-first.md`, `glossary.md`.
  - `references/templates/explore.md`, `plan.md`, `review.md`, `verdict.md`, `project-entry.md`.
- role prompt asset: `/Users/bigo/.agents/skills/enloom/prompt-assets/coder.md`.

## 3. Boundary

- Allowed tools: `apply_patch` for the exact deletions, read-only `rg`, `find`, `diff`, `git diff`, and `/Users/bigo/.agents/skills/skill-creator/scripts/quick_validate.py`.
- Writable: only the exact 16 source paths above (deletion), `runs/T010-source-cleanup/output.md`, and `runs/T010-source-cleanup/report.md`.
- Forbidden: every retained source file, `README.md`, `README_EN.md`, `PLAYBOOK.md`, `archive/history/**`, `.clear-mind/**`, shared `.enloom/**` outside the two task outputs, every `review-result.md`, `/Users/bigo/.agents/skills/**`, and Git writes.
- Control owns state, archive, task board, review results, and any follow-up decision.

## 4. Deliverable

- Source result: exactly the 16 named paths are absent; the four P1 owner paths remain.
- `output.md`: deletion manifest and command evidence.
- `report.md`: Evidence Contract report.
- Control only: `runs/T010-source-cleanup/review-result.md`.

## 5. Acceptance/Checks

| id | check | pass signal |
|---|---|---|
| C1 | exact deletion | each of the 16 named legacy paths is absent; no other `clear-mind-skill/**` path changed |
| C2 | retained surface | exactly four files remain under `clear-mind-skill`: `SKILL.md`, trigger contract, honest limitations, decision template |
| C3 | live-link closure | `rg` over the retained source and root docs finds no reference/link to a deleted legacy filename or legacy artifact path |
| C4 | package validity | `quick_validate.py clear-mind-skill` passes |
| C5 | history/external boundary | `archive/history/**` and `/Users/bigo/.agents/skills/**` have no writes; report records both unchanged |
| C6 | diff hygiene | `git diff --check` passes; changed/deleted source paths equal the exact deletion set |

Countable claims: deletion set = 16; retained source files = 4; external/install writes = 0. Fresh-review trigger: any extra source change, retained legacy link, failed validation, or uncertain diff scope.

## 6. Return

Return `done`, `blocked`, or `failed`, with C1–C6 tuples, exact evidence, Not Checked, Known Blind Spots, and named carry-forward risks. No follow-up cleanup beyond the deletion set.
