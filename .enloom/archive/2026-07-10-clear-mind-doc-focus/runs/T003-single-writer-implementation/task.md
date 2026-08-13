# Task Packet: T003-single-writer-implementation

Task Packet Version: 0.2
Mode: audited
Role: coder

## Goal

Implement the accepted documentation split for Clear-Mind: make the current agent/human read paths focused and operational, move approved historical design and dogfood/example material under `archive/history/`, and preserve provenance through a clear archive index.

The resulting current mainline must teach only the current model: optional `explore`, one-pass `plan` with askBQ A-F, `review` as a second-pass stress test, and the condensed-verdict path.

## Anti Goal

- Do not redesign Clear-Mind’s methodology or add sub-agent functionality.
- Do not delete historical material or rewrite archived snapshots into current instruction.
- Do not edit the installed skill at `/Users/bigo/.agents/skills/clear-mind/`.
- Do not move any `.enloom/` directory, including the old closed project.
- Do not update Enloom task-board, project state, decisions, phase plan, or review-result files.
- Do not change current references/templates other than the four named current files below.

## Inputs

- Accepted phase plan: `.enloom/2026-07-10-clear-mind-doc-focus/tasks/phase-plan-phase-1.md`
- Accepted T002 IA proposal: `.enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/output.md`
- Accepted T002 review: `.enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/review-result.md`
- Current source documents:
  - `README.md`
  - `clear-mind-skill/SKILL.md`
  - `clear-mind-skill/references/whole-picture-first.md`
  - `clear-mind-skill/references/askbq-framework.md`
  - `clear-mind-skill/references/honest-limitations.md`
  - `clear-mind-skill/references/examples/clear-mind-self-dogfood.md`
  - `design/**`
  - `.clear-mind/2026-07-01-clear-mind-self/**`

## Existing State

Human decisions already fixed:

- Archive root is `archive/history/`.
- Move `.clear-mind/2026-07-01-clear-mind-self/**` into history.
- Do **not** move `.enloom/2026-07-01-clear-mind-fixes/**`; index it in place as old process state.
- Do **not** sync or edit the installed skill copy this round.
- T002 is accepted; do not reopen IA choices.

## Allowed Tools

- Read/edit/write and shell file operations needed for the explicitly listed moves.
- `git diff`, `git status`, `find`, `rg`, `grep`, `test`, `wc`, and a small standard-library script for local relative-link checks.

## Writable Files

### Current documentation — edit in place

1. `README.md`
2. `clear-mind-skill/SKILL.md`
3. `clear-mind-skill/references/whole-picture-first.md`
4. `clear-mind-skill/references/askbq-framework.md`
5. `clear-mind-skill/references/honest-limitations.md` — only to remove/redirect stale design-history references after the approved move.

### Historical archive — create/move

6. `archive/history/README.md`
7. `archive/history/version-diary.md`
8. `archive/history/design/**` — destination for all four files currently in `design/**`.
9. `archive/history/dogfood/2026-07-01-clear-mind-self/**` — destination for all files currently in `.clear-mind/2026-07-01-clear-mind-self/**`.
10. `archive/history/examples/clear-mind-self-dogfood.md` — destination for `clear-mind-skill/references/examples/clear-mind-self-dogfood.md`.

### Worker-owned landing artifacts

11. `.enloom/2026-07-10-clear-mind-doc-focus/runs/T003-single-writer-implementation/output.md`
12. `.enloom/2026-07-10-clear-mind-doc-focus/runs/T003-single-writer-implementation/report.md`

## Required Implementation Details

### 1. Focus `README.md`

Rewrite it as a concise human overview, not a version diary. It must include:

- Clear-Mind’s identity as optional pre-commitment clarification/adjudication before execution orchestration; not a hard gate.
- Current flow: optional `explore` → `plan` (askBQ A-F) → `review` (second-pass stress test), plus the information-sufficient condensed-verdict route.
- The source-package pointer `clear-mind-skill/SKILL.md`.
- The `.clear-mind/<created>-<project>/` artifact convention.
- A small project-layout table that distinguishes `clear-mind-skill/` current source, `archive/history/` historical provenance, and `.enloom/` orchestration state.
- A link to `archive/history/README.md`.
- The explicit caveat that installed-copy sync is deferred, so source and installed copy may intentionally differ after this task.

Do not retain long v0.5/MEP/TODO/status blocks, a historical design-spec list, or links to missing/out-of-scope process locations.

### 2. Focus `clear-mind-skill/SKILL.md`

Keep it a complete operational entry point, but restructure/tighten it around current operation only:

- trigger/first move, including the condensed-verdict short circuit;
- optional explore, one-pass A-F plan, and review as second-pass stress test;
- one-shot rhythm and three-state verdict / handoff;
- file protocol and lightweight landing discipline;
- an on-demand map of current references/templates.

Remove version-migration narrative and the historical dogfood example from the default References list. Add one short history pointer to `../../archive/history/README.md` (relative to this file) stating that archived material is provenance, not current instruction. Preserve all current operational guarantees; this is a structural and clarity edit, not a method change.

### 3. Repair current-reference drift

- In `whole-picture-first.md`, replace current-rule A/B/E wording with A-F wherever it describes the live plan rhythm. Preserve the stance, but do not retain A/B/E as an unqualified current rule.
- In `askbq-framework.md`, retain the current A-F method and review-as-stress-test rules, but remove the path-specific historical decision-provenance block that links to the absent `.clear-mind/2026-07-01-v0.5-askbq-merge/review.md`. Also remove or neutralize the future sub-agent-design section’s direct link to the moved design spec; it must not make archive material a required current read.
- In `honest-limitations.md`, remove or neutralize moved-design-spec links while preserving the actual current limitation statement. Do not make an archived design spec a required current read.

### 4. Create a usable history archive

Create `archive/history/README.md` with:

- a prominent current-SSOT pointer to `../../clear-mind-skill/SKILL.md`;
- a snapshot caveat: archive content may teach superseded A/B/E or independent-review shapes and may contain stale/missing/out-of-scope links; it is not runtime instruction;
- an index for `design/`, `dogfood/`, `examples/`, `version-diary.md`, and the old Enloom project indexed in place at `../../.enloom/2026-07-01-clear-mind-fixes/`;
- a concise known-reference ledger that names the previously known missing/out-of-scope process paths rather than implying they are live evidence.

Create `archive/history/version-diary.md` with a compact factual chronology distilled from the removed README history: v0.1 initial design, v0.2 explore, v0.3 landing/limitations, v0.4 adaptive short-circuit + direction push, v0.5 A-F alignment / review stress-test / dogfood. It must be clearly historical and must not link to absent files as if required.

### 5. Perform approved moves (preserve contents)

- Move every `design/**` file to `archive/history/design/`.
- Move every file under `.clear-mind/2026-07-01-clear-mind-self/` to `archive/history/dogfood/2026-07-01-clear-mind-self/`.
- Move `clear-mind-skill/references/examples/clear-mind-self-dogfood.md` to `archive/history/examples/clear-mind-self-dogfood.md`.

Do not modify the historical documents merely to erase old wording. The archive README caveat is the current/history boundary. Empty source directories may be removed if they become empty.

## Forbidden Files

- `/Users/bigo/.agents/skills/clear-mind/**` — installed copy; deferred sync, read-only.
- `.enloom/task_board.md` — control-owned registry.
- `.enloom/2026-07-10-clear-mind-doc-focus/project_state.md` — control-owned integration state.
- `.enloom/2026-07-10-clear-mind-doc-focus/decisions.md` and `tasks/**` — control-owned.
- `.enloom/2026-07-10-clear-mind-doc-focus/archive/**` — control-owned closure artifacts.
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T003-single-writer-implementation/review-result.md` — control-owned verdict/conclusion.
- `.enloom/2026-07-01-clear-mind-fixes/**` — leave in place entirely.
- Any source/reference/template path not enumerated under Writable Files.

## Output Files

Worker Output Path: `runs/T003-single-writer-implementation/output.md`
Worker Report Path: `runs/T003-single-writer-implementation/report.md`
Control Review Result Path: `runs/T003-single-writer-implementation/review-result.md`

## Acceptance Criteria

1. The root README is a focused current overview and points to archive history; it contains no long MEP/version diary/TODO block and no missing/out-of-scope `.clear-mind` process link.
2. `clear-mind-skill/SKILL.md` remains a valid operational SSOT that teaches optional explore, plan A-F, review as second-pass stress test, condensed verdict, file protocol, and current reference map; it does not default-link the historic example.
3. `whole-picture-first.md` contains no unqualified live A/B/E plan rule.
4. `askbq-framework.md` contains no missing `.clear-mind/2026-07-01-v0.5-askbq-merge/review.md` reference and no required reading path to archived design material.
5. `honest-limitations.md` contains no stale path to the moved design spec.
6. Historical material is preserved under `archive/history/` with an index, caveat, chronology, and in-place old-Enloom pointer.
7. The three approved source locations are moved; the active Enloom project and installed skill are untouched.
8. All current-doc local Markdown relative links resolve to existing targets. Archived snapshot links may remain unresolved only when the archive index’s caveat/ledger covers them.

## Required Verification

Run every check and report the command, outcome, and relevant result.

- **V1-current-content**: inspect `README.md`, `clear-mind-skill/SKILL.md`, `whole-picture-first.md`, `askbq-framework.md`, and `honest-limitations.md`; show current-rule anchors and confirm the stale/missing references are gone.
- **V2-approved-tree**: `find` the archive and former source locations; prove the four design docs, six dogfood artifacts, and one example were preserved at their approved archive destinations, while the old Enloom project remains in place.
- **V3-old-rule-boundary**: grep current docs (README + current skill references, excluding archive) for old-rule signals such as `A/B/E`, `plan 只用 A/B/E`, `review 独立编写`, and `independent-review`; explain every residual hit if any.
- **V4-current-rule-anchors**: grep expected live phrases (`A-F`, `二次验证` or `应力测试`, optional explore, `condensed verdict`) in current docs.
- **V5-relative-links**: run a standard-library Python or Node script that checks local relative Markdown link targets in `README.md` and `clear-mind-skill/**/*.md`, excluding external URLs, anchors, and archive content. It must exit nonzero on a broken current local target.
- **V6-protection**: show scoped `git status --short` and verify no installed-copy path or active Enloom state other than this task's own `output.md` / `report.md` was modified. Also confirm `.enloom/2026-07-01-clear-mind-fixes/` still exists in place.
- **V7-diff-review**: inspect `git diff --check` and a scoped diff/stat for the change set.

### Countable Outputs

- `design_files_moved = 4`
- `dogfood_files_moved = 6`
- `historical_example_files_moved = 1`
- `archive_index_files_created = 2` (`README.md`, `version-diary.md`)
- `current_reference_drift_files_repaired = 3` (`whole-picture-first.md`, `askbq-framework.md`, `honest-limitations.md`)

## Evidence Required

`report.md` must follow the Enloom worker-report structure and record V1–V7 individually, including exact commands or a concise equivalent, output facts, the five countable-output values, `Not Checked: None` if all checks run, structural blind spots with `blocks_check_ids`, risks, and `Result: done|blocked|failed`.

`output.md` must summarize: changed/current files; every archive move; archive-index contents; verification results; and remaining caveats (especially intentionally deferred installed-sync drift and archive snapshot links).

## Review Budget

One independent read-only T004 review is already planned after this task. Do not self-accept.

## Pending / Promise Registry Updates

Do not edit registry/state. In the report, propose only:

- `archive/history/README.md` and the archive class map are now ready for T004 verification.
- installed-skill sync remains deferred after the source cleanup.

## Human Decision Gate

No new human decision is needed. Escalate and return `blocked` rather than making an unapproved move, expanding into a methodology redesign, changing installed skill, or editing any Enloom state.

## Done Signal

Return `done`, `blocked`, or `failed` with a short reason and paths to produced outputs.
