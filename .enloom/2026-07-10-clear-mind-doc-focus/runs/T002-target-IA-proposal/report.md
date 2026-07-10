# T002 Target IA Proposal — Report

## Status

done — read-only target IA proposal completed. Source docs/process artifacts/installed skill were not edited.

## Files Changed

- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/output.md`
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/report.md`

## Checks Run

- **V1-input-grounding**
  - Read `.enloom/2026-07-10-clear-mind-doc-focus/tasks/phase-plan-phase-1.md`
  - Read `.enloom/2026-07-10-clear-mind-doc-focus/project_state.md`
  - Read T001 `output.md`, `report.md`, and `review-result.md`
- **V2-current-path-grounding**
  - Read `README.md`, `clear-mind-skill/SKILL.md`
  - Read selected current references: `trigger-contract.md`, `plan-method.md`, `review-method.md`, `whole-picture-first.md`, `askbq-framework.md`, `explore-method.md`, `templates/plan.md`, `templates/review.md`, `references/examples/clear-mind-self-dogfood.md`
  - `find clear-mind-skill/references -type f | sort` via find tool
  - Grep current-rule/history signals in `README.md` and `clear-mind-skill/**.md`
- **V3-history-boundary-grounding**
  - `find design -type f | sort`
  - `find .clear-mind -type f | sort`
  - `find .enloom -maxdepth 3 \( -type f -o -type d \) | sort` via find tool
  - Grep selected headings/version/path/process signals in `design/**`, `.clear-mind/**`, and old `.enloom/2026-07-01-clear-mind-fixes/**`
- **V4-write-scope**
  - Pre-write/status context: `git status --short README.md clear-mind-skill design .clear-mind .enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/output.md .enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/report.md`
  - After writing `output.md`: same status command plus `wc -l .../output.md`

## Evidence

- V1: T001 review conclusion is `accepted-with-risk`; accepted findings include `whole-picture-first.md:11,49` A/B/E drift, overloaded `README.md`, missing/out-of-scope `.clear-mind` refs, archive candidates (`design/**`, `.clear-mind/**`, old `.enloom/**`, dogfood example), and installed copy match at T001 time.
- V1: Proposal explicitly does not rely on T001 grep bucket counts as exact gates; T004 gates require rerunning precise grep/link checks.
- V2: `README.md:6` states current `plan` uses askBQ A-F and `review` is 二次验证; `README.md:17-55` contains v0.5 diary/MEP/TODO/history and design links; `README.md:73-80` states A-F and second-pass stress-test behavior.
- V2: `clear-mind-skill/SKILL.md` defines First Move, optional explore, condensed verdict, current stage flow, A-F plan (`SKILL.md:46`), second-pass review, file protocol, and References list.
- V2: `clear-mind-skill/references/whole-picture-first.md:11,49` still says A/B/E, confirming the high-priority current-reference drift.
- V2: `clear-mind-skill/references/askbq-framework.md:5,148-173` says plan outputs A-F and review validates; `:163` links a missing `.clear-mind/...v0.5-askbq-merge/review.md` decision artifact.
- V2: `clear-mind-skill/references/examples/clear-mind-self-dogfood.md:3` labels itself v0.4 historical snapshot and says current v0.5 uses A-F + review stress test.
- V3: `design/` contains four versioned specs: v0.1, v0.2, v0.3, v0.5; grep showed v0.1 old A/B/E and independent-review rules plus design/process links.
- V3: `.clear-mind/2026-07-01-clear-mind-self/` contains `explore.md`, `plan.md`, `plan-v2.md`, `research.md`, `review.md`, `review-v2.md`; grep showed dogfood/process outputs with created/stage metadata.
- V3: old `.enloom/2026-07-01-clear-mind-fixes/` contains prior `project_state.md`, `tasks/phase-plan-phase-1.md`, task runs T001/T002/T003, and `archive/phase-1-entry.md`.
- V4: status before report write showed no source-doc changes and only `?? .../output.md` among scoped paths; after final report, only the two Files Changed paths are expected in this run scope.

## Proposal Counts

- Current-read path files/classes proposed: 12.
- Archive/history classes proposed: 5.
- Concrete T003 boundary items proposed: 17.
- T004 verification gates proposed: 12.
- Unresolved risks/decisions named: 6.

## Findings

1. **high: `clear-mind-skill/references/whole-picture-first.md:11,49` — current reference still teaches A/B/E rhythm; T003 should rewrite to A-F or move old wording into explicit history.**
2. **medium: `README.md:17-55` — human overview is overloaded with v0.5 diary, MEP checklist, remaining TODO, and historical design links; T003 should slim README and move provenance to `archive/history/`.**
3. **medium: `README.md:17` and `clear-mind-skill/references/askbq-framework.md:163` — current/mainline docs link to missing or out-of-scope `.clear-mind` process artifacts; T003 should replace with archive-history caveats or stable index links.**
4. **medium: `design/**`, `.clear-mind/**`, old `.enloom/2026-07-01-clear-mind-fixes/**`, and `references/examples/clear-mind-self-dogfood.md` — valuable provenance but should not be default current-read path.**
5. **low: installed skill copy matched source at T001 time; source cleanup will intentionally create deferred drift unless a later sync task is approved.**

## Registry Updates

- Promised output if T003 proceeds: `archive/history/README.md` must exist before main README or current references point to it.
- Pending dependency: installed skill sync remains deferred after source cleanup.
- Pending decisions: whether to move old `.enloom/2026-07-01-clear-mind-fixes/**` and `.clear-mind/**`, or leave in place and index them as historical/process material.

## Not Checked

None. All packet-declared required checks V1-V4 were executed.

## Known Blind Spots

- `{ blocks_check_ids: [] }` Full markdown relative-link validation was not performed; this is intentionally proposed as a T004 gate.
- `{ blocks_check_ids: [] }` Proposal is not an implementation; no moves/edits to source docs were attempted.
- `{ blocks_check_ids: [] }` Installed copy was not re-diffed in T002 because packet only needed installed context if needed and sync remains deferred; T001 accepted evidence showed it matched source at audit time.

## Residual Risks

- Moving old `.enloom/**` may require stricter control approval than moving docs; proposal offers index-in-place fallback.
- Moving `.clear-mind/**` can break historical links unless archive index and T004 link checks handle snapshot caveats.
- Archive grep gates must distinguish current-mainline from historical provenance, or valid old-rule history will look like current drift.
