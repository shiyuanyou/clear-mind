# Task Packet: T011-p2-independent-review

Mode: `audited`
Role route: `reviewer` → `/Users/bigo/.agents/skills/enloom/prompt-assets/reviewer.md`
C12 dispatch preflight: independent sub-agent availability = `yes`

## 1. Goal

- Positive objective: independently decide whether P2's consumer audit and T010 cleanup leave a valid four-file Clear-Mind source surface without an unhandled compatibility break.
- Anti-goal: do not edit source, audits, external skills, project state, archive, or any target review result.

## 2. Inputs/State

- Report-first: T008, T009, and T010 `report.md` files.
- Read target outputs only for a specific missing check; inspect retained source, root docs, and `git diff` as needed.
- P2 acceptance rule: 16 retired source files absent; 4 target owners remain; no live source/root-doc legacy reference; external hard consumers = none; installed copy and Enloom optional `review.md` reader are carried, not claimed fixed.
- role prompt asset: `/Users/bigo/.agents/skills/enloom/prompt-assets/reviewer.md`.

## 3. Boundary

- Allowed tools: read-only `rg`, `find`, `sed`, `git diff`, `git status`, and `quick_validate.py`.
- Writable: `runs/T011-p2-independent-review/output.md`; `runs/T011-p2-independent-review/report.md`.
- Forbidden: every `clear-mind-skill/**`, root docs, `archive/history/**`, every `.clear-mind/**`, shared `.enloom/**` outside the two named outputs, `/Users/bigo/.agents/skills/**`, target T008/T009/T010 artifacts, and every `review-result.md`.

## 4. Deliverable

- `output.md`: verdict proposal, six-check table, locators, smallest rework if needed, and Registry proposal.
- `report.md`: Evidence Contract report.
- Control only: `runs/T011-p2-independent-review/review-result.md`.

## 5. Acceptance/Checks

| id | check | pass signal | on_fail |
|---|---|---|---|
| C1 | audit coverage | T008/T009 classify all 16 legacy source targets, including glossary, with no hard external dependency | FAIL |
| C2 | exact cleanup | deletion diff contains exactly the accepted 16 source paths | FAIL |
| C3 | retained runtime | source contains exactly the four P1 owner files | FAIL |
| C4 | live-link closure | retained source/root docs contain no reference to retired methods/templates/artifact route | FAIL |
| C5 | source validity | quick validator and diff hygiene pass | FAIL |
| C6 | honest carry-forward | installed v0.5 and Enloom optional stale reader appear as open risks, not accepted fixes | ISSUES |

Countable claims: audited targets = 16; deleted paths = 16; retained files = 4; external writes = 0. Fresh-review budget ends with this review.

## 6. Return

Return `done`, `blocked`, or `failed` with proposed `PASS|ISSUES|FAIL`, mandatory conclusion mapping, tuples, Not Checked, Known Blind Spots, and Registry proposals. Control is the sole finalizer.
