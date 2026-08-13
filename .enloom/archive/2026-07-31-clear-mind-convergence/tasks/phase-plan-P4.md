# Phase Plan: P4

## Phase Goal

Make evidence depth explicit through three copyable user prompts and a compact `evidence_mode = none | repository | external` contract, while retaining Clear-Mind's four-file runtime surface.

## Anti Goal

Do not restore an `explore → plan → review` lifecycle, add a new runtime reference, make MCP search mandatory, or change Enloom's separate reader boundary.

## Constraints

- User authorized source/docs updates, installed-copy sync, and a complete Git commit on 2026-07-31.
- C12 preflight: independent sub-agent availability = yes, confirmed before this plan was written.
- Runtime source remains exactly `SKILL.md`, `trigger-contract.md`, `honest-limitations.md`, and `templates/decision.md`.
- `external` means use an available external MCP or authoritative source only when the prompt requests it; unavailable search must be reported, not fabricated.

## Strategy

Serial: one writer updates the source contract, decision card, and bilingual user docs; a fresh reviewer checks prompt usability and non-regression; an installer synchronizes the changed runtime files; control validates and commits the exact P4 set.

## Ownership Table

| Resource / path | Tier | Writer | Stage |
|---|---|---|---|
| `clear-mind-skill/references/trigger-contract.md`, `clear-mind-skill/references/templates/decision.md`, `README.md`, `README_EN.md`, `runs/T015-prompt-modes/**` | serial-integration zone | T015 writer | Execute |
| `runs/T016-prompt-modes-review/**` | parallel-write zone | T016 reviewer | Verify |
| `/Users/bigo/.agents/skills/clear-mind/{references/trigger-contract.md,references/templates/decision.md}`; `runs/T017-installed-sync/**` | serial-integration zone | T017 installer | Execute |
| `.enloom/task_board.md`, `project_state.md`, `decisions.md`, `tasks/**`, `archive/**`, all `review-result.md`, `PLAYBOOK.md`, Git | serial-integration zone | control | Plan / Verify / Integrate / Close |
| `clear-mind-skill/SKILL.md`, `honest-limitations.md`, `/Users/bigo/.agents/skills/enloom/**` | read-only zone | no one | All |

## Tasks

- T015: add the compact mode contract and three copyable prompts without adding a runtime file.
- T016: independently review route semantics, failure honesty, and prompt/template consistency.
- T017: after T016 acceptance, copy only the two changed runtime files to the installed skill and prove parity.

## Review Plan

- `none` must prohibit external and repository search; `repository` must be read-only local inspection; `external` must be opt-in and bounded.
- Search unavailability or conflict must result in `Not checked` / assumption, never a false fact.
- Installed source parity, structural validation, `git diff --check`, and a staged-path allowlist are required before commit.

## Gate Check

- Phase goal is clear: yes
- Acceptance criteria are clear: yes
- Parallel ownership is defined if needed: yes
- Promise Registry: not-needed
- Landing gate confirmed: this phase plan is written to `tasks/phase-plan-P4.md`: yes
