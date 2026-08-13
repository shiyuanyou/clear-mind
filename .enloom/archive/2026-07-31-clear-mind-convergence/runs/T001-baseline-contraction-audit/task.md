# Task Packet: T001-baseline-contraction-audit

Mode: `audited`
Role route: `researcher` → `/Users/bigo/.agents/skills/enloom/prompt-assets/researcher.md`
C12 dispatch preflight: independent sub-agent availability = `yes`

## 1. Goal

- Positive objective: produce an evidence-backed Clear-Mind v0.5 contraction plan that classifies every current runtime file, assigns one owner to each retained semantic rule, specifies the minimal target contract, and defines a small dogfood gate.
- Anti-goal: do not edit source/docs/installed skill, do not optimize for line count alone, do not turn P0 into implementation, and do not treat the user's working thesis as already proven.

## 2. Inputs/State

- `clear-mind-skill/SKILL.md`
- every file under `clear-mind-skill/references/` and `clear-mind-skill/references/templates/`
- `README.md`, `README_EN.md`, and `PLAYBOOK.md`
- `.enloom/2026-07-31-clear-mind-convergence/{project_state,decisions}.md`
- role prompt asset: `/Users/bigo/.agents/skills/enloom/prompt-assets/researcher.md`
- current package fact: 19 tracked runtime files; source and installed copy matched at P0 entry
- historical `archive/history/**` may be used only to confirm provenance boundaries, not as current contract input

## 3. Boundary

- Permitted: read-only shell inspection (`rg`, `sed`, `wc`, `find`, `git diff`, `git status`) and writes to the two worker deliverables below.
- Writable: `.enloom/2026-07-31-clear-mind-convergence/runs/T001-baseline-contraction-audit/output.md` and `report.md`.
- Forbidden: `clear-mind-skill/**`, `README.md`, `README_EN.md`, `PLAYBOOK.md`, `.enloom/task_board.md`, project `project_state.md`, `decisions.md`, `tasks/**`, `archive/**`, `review-result.md`, `/Users/bigo/.agents/skills/clear-mind/**`, and all Git writes.
- The control agent exclusively owns integration and architectural decisions.

## 4. Deliverable

- Worker: `runs/T001-baseline-contraction-audit/output.md`
- Worker: `runs/T001-baseline-contraction-audit/report.md`
- Control only: `runs/T001-baseline-contraction-audit/review-result.md`
- `output.md` must contain: current-runtime map, semantic owner/duplication map, keep/merge/remove classification, minimal target contract, phased change order, and dogfood cases.

## 5. Acceptance/Checks

- C1 Inventory: enumerate all current runtime files under `clear-mind-skill/`; reconcile the observed count with 19 and cite the command/result.
- C2 Ownership: for every retained semantic rule, name one canonical owner; list material duplications with file/line locators.
- C3 Classification: classify every one of the 19 runtime files exactly once as `keep/core`, `merge-or-rewrite`, or `remove-from-runtime/archive`; show category counts summing to 19.
- C4 Target contract: define the smallest runtime flow covering trigger, default decision output, escalation conditions, minimal state record, and Enloom handoff boundary.
- C5 User thesis coverage: explicitly test the proposed positive/negative target, facts/assumptions/preferences/recommendations distinction, optional state threshold, and “worth doing / do now” core judgment.
- C6 Change order: separate prompt/contract edits, artifact/state changes, and lifecycle cleanup; propose only the next implementation phase in detail.
- C7 Dogfood: give 3–5 realistic prompts covering a direct bypass, a simple ambiguous decision, a meaningful kill/reframe, and a cross-session or irreversible escalation; state observable acceptance and regression signals.
- C8 Boundary: `git diff -- clear-mind-skill README.md README_EN.md` remains empty after the audit; source/config/state modifications are `none`.
- Evidence locators: file/line references for material findings; exact commands and summarized results for countable claims.
- Fresh-review trigger: any unclassified file, missing required check, count mismatch, or proposed deletion of a core boundary without a replacement owner.

## 6. Return

Return `done`, `blocked`, or `failed`; include result, output/report paths, check summary, risks, and the recommended P1 decision gate. Review budget: one bounded rework on the same task. Propose Registry/state updates but do not write them.
