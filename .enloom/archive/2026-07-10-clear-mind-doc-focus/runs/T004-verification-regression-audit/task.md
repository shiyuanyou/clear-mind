# Audit Task Packet: T004-verification-regression-audit

Task Packet Version: 0.2
Mode: audited
Role: reviewer
audit_mode: final

## Goal

Independently verify T003’s Clear-Mind documentation/archive implementation. Audit the actual working tree and the T003 evidence; determine a proposal verdict under the Enloom Evidence Contract. This is a read-only verification pass over the completed T003 change set, not a rewrite or polish pass.

## Anti Goal

- Do not modify project/source/history files or repair issues yourself.
- Do not update `project_state.md`, `task_board.md`, `decisions.md`, archive entries, or the target T003 review result.
- Do not write or synchronize `/Users/bigo/.agents/skills/clear-mind/`.
- Do not judge archived historical wording as current-rule drift; judge the current mainline separately.
- Do not dispatch another agent.

## Inputs

- T003 packet: `runs/T003-single-writer-implementation/task.md`
- T003 output: `runs/T003-single-writer-implementation/output.md`
- T003 report: `runs/T003-single-writer-implementation/report.md`
- Current working tree, including `README.md`, `clear-mind-skill/`, `archive/history/`, `.enloom/2026-07-01-clear-mind-fixes/`, and active Enloom run artifacts.

## Existing State

- Human-approved archive root: `archive/history/`.
- Approved moves: all `design/**`; `.clear-mind/2026-07-01-clear-mind-self/**`; historical example from `clear-mind-skill/references/examples/`.
- Old `.enloom/2026-07-01-clear-mind-fixes/**` must stay in place and be indexed, not moved.
- Installed skill sync is deferred; source drift is expected after T003.
- A narrow supervisor exception allowed exactly one current-only A-F wording correction in each of `clear-mind-skill/references/plan-method.md` and `clear-mind-skill/references/glossary.md` after V3 found residual old-rule phrases. Treat that exception as approved scope, but verify the actual final wording.

## Allowed Tools

Read-only shell operations (`find`, `rg`, `grep`, `git diff`, `git status`, `diff`, `test`, `wc`, `stat`) and a standard-library Python/Node script for current-local Markdown link validation. You may write only the two worker-owned output files listed below.

## Writable Files

- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T004-verification-regression-audit/output.md`
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T004-verification-regression-audit/report.md`

## Forbidden Files

- `README.md`, `clear-mind-skill/**`, `archive/history/**`, `design/**`, `.clear-mind/**` — audit targets, read-only.
- `/Users/bigo/.agents/skills/clear-mind/**` — installed copy, read-only and deferred.
- `.enloom/task_board.md`, `.enloom/2026-07-10-clear-mind-doc-focus/project_state.md`, `.enloom/2026-07-10-clear-mind-doc-focus/decisions.md`, `.enloom/2026-07-10-clear-mind-doc-focus/tasks/**`, `.enloom/2026-07-10-clear-mind-doc-focus/archive/**` — control-owned.
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T003-single-writer-implementation/**` — target-run evidence, read-only.
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T004-verification-regression-audit/review-result.md` — control-owned.
- `.enloom/2026-07-01-clear-mind-fixes/**` — historical Enloom state, read-only and must remain in place.

## Output Files

Worker Output Path: `runs/T004-verification-regression-audit/output.md`
Worker Report Path: `runs/T004-verification-regression-audit/report.md`
Control Review Result Path: `runs/T004-verification-regression-audit/review-result.md`

## Checks

Each check must be reported as a status tuple: `run | pass | evidence-ref` or `run | fail | evidence-ref`. A failed check is `on_fail=FAIL` where it means an original T003 acceptance criterion is unmet; R8 is `on_fail=ISSUES` only if it is a report-only count typo that does not show an output/correctness error.

- id: R1-evidence-contract
  command: Read T003 packet and report; verify V1–V7 all have actual command/evidence, report contains Result / Checks Run / Evidence / Not Checked / Known Blind Spots, and Not Checked is None.
  pass_condition: T003 report fulfills its audited packet’s evidence contract with no required check omitted.
  fail_signal: Missing report heading, missing required V1–V7 evidence, a required check not run, or evidence only asserts rather than supports a check.
  named_list: evidence_gaps

- id: R2-current-ssot
  command: Read `README.md`, `clear-mind-skill/SKILL.md`, `clear-mind-skill/references/{whole-picture-first,askbq-framework,honest-limitations,plan-method,glossary}.md`.
  pass_condition: README is a concise human overview; SKILL remains a usable current operational entry; current docs teach optional explore, plan A-F, review as a second-pass stress test, and condensed verdict; no stale required pointer to moved design/history or missing process artifact remains.
  fail_signal: Current behavior missing/misrepresented, README remains a version diary, or source docs make history required/current instruction.
  named_list: current_doc_defects

- id: R3-history-tree
  command: `find` and `test` archive/source destinations; independently count moved historical items.
  pass_condition: `archive/history/` has index + version diary + 4 design specs + 6 dogfood artifacts + 1 example; former source paths are absent; `.enloom/2026-07-01-clear-mind-fixes/` remains in place and archive index points to it.
  fail_signal: A required historical artifact is missing/duplicated incorrectly, a former source remains where it should have moved, or old Enloom was moved.
  named_list: archive_integrity_defects

- id: R4-current-old-rule-boundary
  command: Search current-only paths (`README.md`, `clear-mind-skill/SKILL.md`, and `clear-mind-skill/references/**/*.md`; exclude archive paths, which are outside this tree) for `A/B/E`, `plan 只用 A/B/E`, `review 独立编写`, and `independent-review`; inspect any hit.
  pass_condition: No hit teaches an old plan A/B/E split or independent-review behavior as a current rule; historical prose, if any, is not default current instruction and is explicitly caveated.
  fail_signal: Any unqualified old-rule instruction remains in current mainline/reference material.
  named_list: old_rule_hits

- id: R5-current-rule-and-paths
  command: Search expected current anchors and stale process/moved-design references in current paths.
  pass_condition: Current anchors demonstrate A-F, `二次验证`/`应力测试`, optional explore, and condensed verdict; mainline has no old missing `.clear-mind/2026-*` process path or required moved-design path.
  fail_signal: A required current behavior has no anchor or stale missing/moved process/design reference remains in mainline.
  named_list: current_path_defects

- id: R6-current-local-links
  command: Run a standard-library Python or Node checker over `README.md` and all `clear-mind-skill/**/*.md`; resolve local relative Markdown targets, skip external URLs and anchor-only targets, and fail nonzero for missing current targets.
  pass_condition: Every checked current local Markdown target exists.
  fail_signal: Any missing local target; list source and target.
  named_list: broken_current_links

- id: R7-protection-and-diff
  command: Inspect `git diff --check`, scoped `git diff --name-status`, active-run path listing, old-Enloom existence, and `diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind || true`.
  pass_condition: No whitespace error; changes are consistent with T003’s approved boundaries plus its two-line supervisor exception and normal control/run artifacts; old Enloom remains; installed-copy comparison is reported as expected deferred drift rather than silently synchronized.
  fail_signal: Forbidden source/installed/old-Enloom modification attributable to T003, whitespace errors, or unexplained scope expansion.
  named_list: scope_or_protection_defects

- id: R8-claim-consistency
  command: Independently recount the five T003 report metrics from the actual tree and compare: 4 design, 6 dogfood, 1 example, 2 archive-index files, 3 packet-named reference-drift files repaired. Record whether the two supervisor-exception files are correctly separated from the packet-named three.
  pass_condition: All claims match the actual tree/diff and scope narrative.
  fail_signal: A count mismatch; classify whether it violates T003 acceptance/output correctness (FAIL) or is a report-only typo (ISSUES).
  named_list: count_mismatches

## Acceptance Criteria

- Auditor produces an evidence-backed proposal verdict/conclusion for T003 using the Evidence Contract’s total function.
- Auditor runs all R1–R8 and gives named-list counts, including zero counts.
- Auditor writes no project/source/history file outside its own `output.md` and `report.md`.
- Auditor separates current-mainline obligations from archive snapshot caveats and does not treat expected installed-copy drift as a failure.

## Evidence Required

`report.md` must state a proposed Verdict (`PASS` / `ISSUES` / `FAIL`) and mandatory proposed conclusion (`accepted` / `accepted-with-risk` / `needs-rework` / `rejected`), then record every R1–R8 command/outcome/evidence. It must have explicit `Not Checked` and `Known Blind Spots` sections. For every named list, include a count and paths. Include the independent count table.

`output.md` must give a compact verdict rationale, all named-list counts, and the smallest next step if not PASS. Do not copy raw logs.

## Review Budget

One audit pass only; control finalizes both this audit’s and T003’s review results. No reviewer-of-review.

## Done Signal

Return `done` with the proposed verdict/conclusion and paths to both worker-owned artifacts.
