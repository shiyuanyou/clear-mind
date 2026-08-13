# Task Packet: T008-local-consumer-audit

Mode: `audited`
Role route: `researcher` → `/Users/bigo/.agents/skills/enloom/prompt-assets/researcher.md`
C12 dispatch preflight: independent sub-agent availability = `yes`

## 1. Goal

- Positive objective: produce a complete, read-only map of all in-workspace consumers of Clear-Mind legacy `explore`, `plan`, `review`, and `verdict` files/references, classified as live, historical, or stale.
- Anti-goal: do not edit source/docs/state, decide deletion, or inspect external skill directories.

## 2. Inputs/State

- `clear-mind-skill/**`, `README.md`, `README_EN.md`, `PLAYBOOK.md`, `.enloom/**`, and any `.clear-mind/**` under this workspace.
- Legacy target names: `explore-method.md`, `plan-method.md`, `review-method.md`, `askbq-framework.md`, `source-priority.md`, `search-strategy.md`, `feasibility-framework.md`, `analogy-framework.md`, `expansion-framework.md`, `whole-picture-first.md`, `glossary.md`, and templates `explore.md`, `plan.md`, `review.md`, `verdict.md`, `project-entry.md`.
- role prompt asset: `/Users/bigo/.agents/skills/enloom/prompt-assets/researcher.md`.

## 3. Boundary

- Permitted: read-only `rg`, `find`, `sed`, `git diff`, and `git status`.
- Writable: `runs/T008-local-consumer-audit/output.md`; `runs/T008-local-consumer-audit/report.md`.
- Forbidden: `clear-mind-skill/**`, `README*`, `PLAYBOOK.md`, every `.clear-mind/**`, all shared `.enloom/**` except the two named worker files, `/Users/bigo/.agents/skills/**`, and every `review-result.md`.

## 4. Deliverable

- `output.md`: table with each legacy target, every in-workspace consumer and locator, classification (`live|historical|stale|none`), and the smallest safe action (`keep|remove link|delete source|preserve record`).
- `report.md`: Evidence Contract report.
- Control only: `runs/T008-local-consumer-audit/review-result.md`.

## 5. Acceptance/Checks

| id | check | pass signal |
|---|---|---|
| C1 | target inventory | all 16 named legacy targets classified exactly once |
| C2 | workspace scan | scan includes source, root docs, `.enloom`, and `.clear-mind` when present; command/result recorded |
| C3 | live-route check | prove whether current source `SKILL.md` / root docs link any legacy target |
| C4 | historical distinction | evidence under `archive/history` or closed run artifacts is labeled historical, not a live consumer |
| C5 | boundary | source/config/state modifications = none; only two allowed worker outputs written |

Fresh-review trigger: any unclassified target, ambiguous live link, or evidence that deleting a target changes the current source route.

## 6. Return

Return `done`, `blocked`, or `failed`, with check tuples, evidence locators, Not Checked, Known Blind Spots, and a deletion recommendation proposal only. Control decides the cleanup boundary.
