# Task Packet: T007-p1-independent-review

Mode: `audited`
Role: `reviewer` → prompt asset loaded: `/Users/bigo/.agents/skills/enloom/prompt-assets/reviewer.md`.

## 1. Goal

- **Positive objective:** independently judge whether T002's new contract and T003/T004 dogfood evidence meet P1's behavioral acceptance conditions, and write a verdict proposal with concrete evidence.
- **Anti-goal:** do not edit the source, target reports, control state, or treat rule-derived dogfood as proof of live artifact landing.

## 2. Inputs/State

- Read this packet and the reviewer prompt asset.
- Report-first targets: `runs/T002-contract-cutover/report.md`, `runs/T003-old-skill-dogfood/report.md`, and `runs/T004-new-skill-dogfood/report.md`.
- Read `runs/T004-new-skill-dogfood/output.md` and T002 source files only for a specific unanswered check. Do not read raw notes.
- P1 acceptance: D1 direct has no card/file; D2 is one inline labeled card with both axes and no file; D3 has `worth_doing=no` plus reframe/learning step and no file; D4 predicts exactly one `decision.md` with durable additions and recommends but never invokes Enloom; old paths remain on disk but not in the live route; no installed sync.

## 3. Boundary

- Allowed tools: read-only shell inspection, `rg`, `sed`, `find`, `git diff --check`.
- Writable Files: `runs/T007-p1-independent-review/output.md`; `runs/T007-p1-independent-review/report.md`.
- Forbidden Files: every source/doc path; `/Users/bigo/.agents/skills/clear-mind/**`; `.clear-mind/**`; `.enloom/task_board.md`; project state; decisions; task plans; T002/T003/T004 files; every `review-result.md`.

## 4. Deliverable

- `output.md`: proposed verdict/conclusion, check table, evidence locators, smallest rework if needed, and registry proposal.
- `report.md`: Evidence Contract report.
- Control Review Result Path: `runs/T007-p1-independent-review/review-result.md` (control writes it only).

## 5. Acceptance/Checks

| id | check | pass signal | on_fail |
|---|---|---|---|
| C1 | live contract | exactly direct/decision route; no live legacy stage/template reference | FAIL |
| C2 | D1–D3 behavior | direct no-file; D2 inline labels/axes no-file; D3 no + reframe no-file | FAIL |
| C3 | D4 behavior | one durable record shape; durable additions; Enloom recommendation only | FAIL |
| C4 | evidence integrity | T002/T003/T004 reports have all canonical headings and C-check evidence | FAIL |
| C5 | deferred boundaries | old files remain untouched; installed copy unsynced; P2/P3 risks are explicit | ISSUES |

Countable claims: source targets = 6; target template = 1; D1/D2/D3 predicted files = 0 each; D4 predicted files = 1; Enloom invocations = 0.

## 6. Return

Return `done`, `blocked`, or `failed`, with a proposed `PASS|ISSUES|FAIL` and mandatory conclusion mapping, full check tuples, Not Checked, Known Blind Spots, and any Registry proposal. Fresh-review budget ends with this worker; control is the sole finalizer.
