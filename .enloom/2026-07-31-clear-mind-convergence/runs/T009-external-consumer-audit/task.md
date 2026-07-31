# Task Packet: T009-external-consumer-audit

Mode: `audited`
Role route: `researcher` → `/Users/bigo/.agents/skills/enloom/prompt-assets/researcher.md`
C12 dispatch preflight: independent sub-agent availability = `yes`

## 1. Goal

- Positive objective: find external workflow and installed-copy consumers of the legacy Clear-Mind output/reference surface and classify whether each is a hard dependency, optional compatibility reader, historical reference, or stale semantic consumer.
- Anti-goal: do not change external skills, sync the installed copy, edit source, or infer a consumer from a generic filename without a locator.

## 2. Inputs/State

- `/Users/bigo/.agents/skills/enloom/**` and `/Users/bigo/.agents/skills/clear-mind/**` as read-only inputs.
- The same 16 legacy target names listed in T008 (including `glossary.md`) plus runtime artifact paths `explore.md`, `plan.md`, `review.md`, and `verdict.md`.
- `clear-mind-skill/SKILL.md` and `references/trigger-contract.md` as the new source contract for comparison.
- role prompt asset: `/Users/bigo/.agents/skills/enloom/prompt-assets/researcher.md`.

## 3. Boundary

- Permitted: read-only `rg`, `find`, `sed`, `diff`, and `git diff`.
- Writable: `runs/T009-external-consumer-audit/output.md`; `runs/T009-external-consumer-audit/report.md`.
- Forbidden: `/Users/bigo/.agents/skills/**`, `clear-mind-skill/**`, root docs, all `.clear-mind/**`, shared `.enloom/**` except the two named worker files, and every `review-result.md`.

## 4. Deliverable

- `output.md`: external-consumer table with locator, consumer type, dependency strength, effect on source cleanup, and any separately authorized follow-up required.
- `report.md`: Evidence Contract report.
- Control only: `runs/T009-external-consumer-audit/review-result.md`.

## 5. Acceptance/Checks

| id | check | pass signal |
|---|---|---|
| C1 | scope scan | scan both listed external skill roots for all named legacy references and artifact paths |
| C2 | dependency classification | every hit has a locator and is labeled `hard|optional|historical|stale` with justification |
| C3 | installed-copy separation | report whether installed v0.5 itself is merely an unsynced duplicate or an external consumer of source legacy files |
| C4 | cleanup consequence | state whether a source-only deletion is safe now and identify any non-source migration that is outside P2 authority |
| C5 | boundary | no external/source/state modifications; only two allowed worker outputs written |

Fresh-review trigger: any hard dependency, external write requirement, or unresolved distinction between source deletion and installed-copy synchronization.

## 6. Return

Return `done`, `blocked`, or `failed`, with check tuples, evidence locators, Not Checked, Known Blind Spots, and a source-cleanup recommendation proposal only.
