# Task Packet: T002-contract-cutover

Mode: `audited`
Role: `coder` → prompt asset loaded: `/Users/bigo/.agents/skills/enloom/prompt-assets/coder.md`.

## 1. Goal

- **Positive objective:** implement the P0-approved Clear-Mind decision-compressor contract in the six listed source/docs paths, with one new canonical `decision.md` template and no live links to the old staged runtime surface.
- **Anti-goal:** do not delete, rename, archive, or edit the superseded runtime files; do not touch the installed copy; do not add Enloom dispatch/creation behavior; do not broaden into P2/P3 compatibility or cleanup.

## 2. Inputs/State

- Read: `tasks/phase-plan-P1.md`, `project_state.md`, `decisions.md`, and `runs/T001-baseline-contraction-audit/output.md`.
- Read: current `clear-mind-skill/SKILL.md`, `references/trigger-contract.md`, `references/honest-limitations.md`, `references/templates/verdict.md`, `README.md`, and `README_EN.md`.
- Target contract: decision is `direct` or `decision`; inspect only decision-changing evidence; distinguish facts/assumptions/preferences/recommendation; emit `worth_doing=yes|conditional|no` and `do_now=now|later|no`; require reframe or smallest learning step when `worth_doing=no`; persist exactly one `decision.md` only for cross-session, material irreversible/costly, multi-owner, or evidence-dispute cases; only recommend Enloom, never invoke it.
- Role prompt asset: coder loaded.

## 3. Boundary

- Allowed tools: read-only shell inspection, `rg`, `sed`, `find`, `git diff --check`, and `/Users/bigo/.agents/skills/skill-creator/scripts/quick_validate.py`; use `apply_patch` for edits.
- Writable Files: `clear-mind-skill/SKILL.md`; `clear-mind-skill/references/trigger-contract.md`; `clear-mind-skill/references/honest-limitations.md`; `clear-mind-skill/references/templates/decision.md`; `README.md`; `README_EN.md`; `runs/T002-contract-cutover/output.md`; `runs/T002-contract-cutover/report.md`.
- Forbidden Files: `.enloom/task_board.md`; `.enloom/2026-07-31-clear-mind-convergence/project_state.md`; `decisions.md`; `tasks/**`; `archive/**`; every `review-result.md`; `/Users/bigo/.agents/skills/clear-mind/**`; all current superseded source files including `references/templates/verdict.md`; `.clear-mind/**`; `archive/history/**`.
- `review-result.md` is control-owned and forbidden.

## 4. Deliverable

- Rewritten six in-scope source/docs files, with the new decision template at `clear-mind-skill/references/templates/decision.md`.
- `output.md`: concise contract-change map and static-check output.
- `report.md`: Evidence Contract report with required checks.
- Control Review Result Path: `runs/T002-contract-cutover/review-result.md` (control writes it only).

## 5. Acceptance/Checks

Required verification:

| id | check | pass signal | on_fail |
|---|---|---|---|
| C1 | `quick_validate.py clear-mind-skill` | validator passes | FAIL |
| C2 | inspect all seven changed paths | single-pass flow and dual axes are aligned; target template exists | FAIL |
| C3 | `rg` live references in `SKILL.md`, target trigger contract, READMEs | no live link/reference to `explore-method`, `plan-method`, `review-method`, askBQ, old templates, or `verdict.md` | FAIL |
| C4 | inspect diff and old file existence | old files, especially `templates/verdict.md`, remain present and unmodified; installed-copy diff shows source changed but no installed writes | FAIL |
| C5 | `git diff --check` | no whitespace errors | FAIL |

Countable claims: exactly 6 in-scope edited/created source/docs paths (five rewrites plus one new template); exactly 1 new target template; 0 installed-copy writes; 0 old-runtime-file edits.
Fresh-review trigger: any C1–C5 failure, a broken Markdown link, a changed forbidden path, or a source route that still mandates old stages.

## 6. Return

Return `done`, `blocked`, or `failed`, naming paths, all required check tuples with locators, Not Checked separately from Known Blind Spots, and any smallest rework. Review budget: control review plus later independent P1 reviewer. State proposal: after acceptance, dogfood may begin; no registry edit by worker.
