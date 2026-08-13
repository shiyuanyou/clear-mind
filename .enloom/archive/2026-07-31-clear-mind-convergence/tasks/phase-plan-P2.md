# Phase Plan: P2

## Phase Goal

Identify every live consumer of Clear-Mind's legacy `explore` / `plan` / `review` / `verdict` surface, then remove only legacy source files that have no required live compatibility obligation.

## Anti Goal

Do not modify `/Users/bigo/.agents/skills/**`, sync the installed Clear-Mind copy, delete historical run evidence, or claim that an optional external reference is already migrated when it has only been found.

## Constraints

- User authorized consumer discovery followed by P2 source cleanup.
- P1's live source route is exactly `direct|decision`; `SKILL.md`, `trigger-contract.md`, `honest-limitations.md`, and `templates/decision.md` own it.
- Source cleanup may touch only `clear-mind-skill/references/**` legacy files and source/docs links proven stale; control-owned Enloom state remains serial.
- C12 preflight: independent sub-agent availability = yes, confirmed on 2026-07-31.

## Strategy

hybrid: two isolated read-only consumer audits run in parallel; one source-cleanup worker runs serially only after control accepts both audits.

## Ownership Table

| Resource / path | Tier | Writer | Stage |
|---|---|---|---|
| `runs/T008-local-consumer-audit/**` | parallel-write zone | T008 researcher | Execute |
| `runs/T009-external-consumer-audit/**` | parallel-write zone | T009 researcher | Execute |
| legacy `clear-mind-skill/references/**` files selected after audit; `runs/T010-source-cleanup/**` | serial-integration zone | T010 coder | Execute |
| `.enloom/task_board.md`, `project_state.md`, `tasks/**`, `archive/**`, all `review-result.md` | serial-integration zone | control | Plan / Verify / Integrate / Close |
| `/Users/bigo/.agents/skills/**`, `archive/history/**`, existing `.clear-mind/**` records | read-only zone | no one | All |

## Reference Tolerance Decision

Markdown links do not tolerate deletion until the audit proves their source is stale or they are removed in the same serial cleanup. No forward declaration is needed.

## Promise Registry Draft

Not needed: T008/T009 only report; T010 begins after their review results.

## Tasks

- T008: audit in-workspace consumers and classify each as live, historical, or stale.
- T009: audit external workflow/installed-copy consumers without editing them; distinguish hard runtime dependency from optional or stale semantic consumer.
- T010: after accepted audits, remove the exact source legacy files with no required consumer and repair any source-doc references in the same bounded write.
- T011: independently review the cleanup against both audit reports and the live minimal contract.

## Review Plan

- Control accepts T008/T009 only with precise source/line locators and an explicit `none found` statement where applicable.
- Any required external consumer blocks deletion or is carried as a named follow-up; it is never silently treated as migrated.
- T011 runs fresh and report-first. `quick_validate.py`, link/reference scans, and diff hygiene are required before PASS.

## Human Decisions Needed

- recon decision: no. P1's inventory is current; this phase's uncertainty is consumer reachability, addressed by T008/T009.

## Gate Check

- Phase goal is clear: yes
- Acceptance criteria are clear: yes
- Parallel ownership is defined if needed: yes
- Promise Registry drafted if forward declarations exist: not-needed
- recon considered: yes
- Landing gate confirmed: this phase plan is written to `tasks/phase-plan-P2.md`: yes
