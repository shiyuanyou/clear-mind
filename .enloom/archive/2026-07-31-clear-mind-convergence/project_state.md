# Project State

> Target: 3-minute read, <200 lines.

## Goal

收缩 Clear-Mind，使它成为“决策压缩器”而不是默认展开完整需求分析流水线；保留真正不可替代的决策边界、恢复信息与风险证据。

## Current Phase

P4 explicit evidence modes and prompt templates 已关闭（`PASS / accepted`）。Clear-Mind 收缩与可见探索入口均已完成；Enloom 可选 reader migration 未包含在本项目范围内。

- Triage: explicit sub-agent request + long-lived skill redesign → `enloom`.
- C12 preflight: independent sub-agent availability = yes (workspace collaboration runtime exposes executable sub-agents).
- P0 entry source package and installed copy were identical; P1 intentionally changed source only.
- P0 baseline runtime had 19 tracked files and 2,216 total lines across the skill, references, templates, and entry docs; P3 now converges source and installed runtime at four files.
- Prior Enloom projects are closed; no active state or risk needs to be inherited.
- P0 remained read-only for `clear-mind-skill/**`, `README*`, and the installed copy.
- P1 used one bounded writer, paired old/new rule-derived dogfood, and a fresh independent review; shared source and control state stayed serial.
- P2 audited local and external consumers before deleting the exact 16 unreachable legacy source files; the source package now contains exactly four runtime files.
- P3 applied the accepted frozen delta to the installed copy: four named copies/overwrites and sixteen audited named removals; source and installed trees now match exactly.
- P4 added `evidence_mode=none|repository|external`, three copyable bilingual prompts, and decision-card `Not Checked`; installed parity remains exact.
- `.clear-mind/` pre-phase artifact: not present and not needed; the user's supplied contraction thesis is the phase input.
- T001 classified all 19 runtime files exactly once: 3 keep/core, 8 merge-or-rewrite, 8 remove-from-runtime/archive.
- Compaction not triggered: this state is below 200 lines and has 4 accepted results.

## Accepted Results

| result | status | evidence |
|---|---|---|
| T001 baseline contraction audit | accepted (`PASS`) | `runs/T001-baseline-contraction-audit/{output,report,review-result}.md` |
| T002 contract cutover | accepted (`PASS`) | `runs/T002-contract-cutover/{output,report,review-result}.md` |
| T003/T004 old/new dogfood comparison | accepted (`PASS`) | `runs/T003-old-skill-dogfood/` and `runs/T004-new-skill-dogfood/` |
| T007 independent P1 review | accepted (`PASS`) | `runs/T007-p1-independent-review/{output,report,review-result}.md` |
| T008/T009 consumer audits | accepted (`PASS`) | `runs/T008-local-consumer-audit/` and `runs/T009-external-consumer-audit/` |
| T010 source cleanup | accepted (`PASS`) | `runs/T010-source-cleanup/{output,report,review-result}.md` |
| T011 independent P2 review | accepted (`PASS`) | `runs/T011-p2-independent-review/{output,report,review-result}.md` |
| T012 installed baseline | accepted (`PASS`) | `runs/T012-installed-baseline/{output,report,review-result}.md` |
| T013 installed sync | accepted (`PASS`) | `runs/T013-installed-sync/{output,report}.md` |
| T014 independent P3 review | accepted (`PASS`) | `runs/T014-p3-independent-review/{output,report,review-result}.md` |
| T015–T018 P4 prompts, review, sync, final review | accepted (`PASS`) | `runs/T015-prompt-modes/` through `runs/T018-p4-final-review/` |

Accepted P0 planning conclusion:

- Target a four-file runtime surface: `SKILL.md`, `trigger-contract.md`, `honest-limitations.md`, and `templates/decision.md`.
- Default to one inline decision card; persist one `decision.md` only at an explicit escalation threshold.
- Keep P1 limited to contract cutover plus dogfood; defer artifact compatibility and runtime cleanup.
- P1 acceptance: the source route is `direct|decision`; default output is an inline card with facts/assumptions/preferences/recommendation and `worth_doing`/`do_now`; D4 alone predicts one durable `decision.md`; Clear-Mind only recommends Enloom.

## Registry

### Active Tasks

| task | status | owner |
|------|--------|-------|
| P0 phase plan | accepted | control |
| T001-baseline-contraction-audit | accepted (`PASS`) | researcher + control |
| P1 phase plan | accepted | control |
| T002-contract-cutover | accepted (`PASS`) | coder + control |
| T003-old-skill-dogfood | accepted (`PASS`) | tester + control |
| T004-new-skill-dogfood | accepted (`PASS`) | tester + control |
| T007-p1-independent-review | accepted (`PASS`) | reviewer + control |
| T008/T009 consumer audits | accepted (`PASS`) | researchers + control |
| T010-source-cleanup | accepted (`PASS`) | coder + control |
| T011-p2-independent-review | accepted (`PASS`) | reviewer + control |
| T012-installed-baseline | accepted (`PASS`) | researcher + control |
| T013-installed-sync | accepted (`PASS`) | installer + control |
| T014-p3-independent-review | accepted (`PASS`) | reviewer + control |
| T015–T018 P4 | accepted (`PASS`) | writer / reviewer / installer + control |

### Promised Outputs

None.

### Pending Dependencies

| item | status | note |
|---|---|---|
| P1 gate | accepted | two judgment axes, threshold persistence, and P1 compatibility boundary accepted by user on 2026-07-31 |
| Installed-copy parity | accepted | P3 completed the four-copy / sixteen-remove sync; fresh parity and installed validation passed |

### Broken References

None known at P0 entry.

### Known Exceptions

- Historical material under `archive/history/` is provenance, not part of the 19-file current runtime classification.
- P0 proves plan completeness, not behavioral quality; R1/R2/R4 remain P1 dogfood targets.

### Accepted With Risk

| item | status | note |
|---|---|---|
| Enloom optional Clear-Mind reader | carried | `/Users/bigo/.agents/skills/enloom/references/workflow-steps.md` still optionally reads `review.md`; it tolerates absence but cannot discover new `decision.md` records |

### Rejected Reports

None.

## Archived Phases

| phase | status | archive entry |
|---|---|---|
| P0 baseline contraction audit | closed / accepted | `archive/P0-entry.md` |
| P1 contract cutover and dogfood | closed / accepted | `archive/P1-entry.md` |
| P2 consumer audit and source cleanup | closed / accepted | `archive/P2-entry.md` |
| P3 installed-copy synchronization | closed / accepted | `archive/P3-entry.md` |
| P4 explicit evidence modes and prompt templates | closed / accepted | `archive/P4-entry.md` |

## Human Decisions Needed

None for Clear-Mind convergence. An Enloom reader migration remains optional and must be scoped to Enloom if desired.

## Next Review Point

If the user wants cross-skill handoff, decide separately whether Enloom should consume durable `decision.md` records. Compaction not triggered: state remains below 200 lines.
