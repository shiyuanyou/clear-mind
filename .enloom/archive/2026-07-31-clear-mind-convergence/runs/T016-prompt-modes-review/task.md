# Task Packet — T016 prompt modes review

- **Goal:** Independently review P4's evidence modes, decision-card semantics, and copyable prompt templates.
- **Inputs/State:** Read `tasks/phase-plan-P4.md`, T015 task/output/report, the four changed source/docs files, and current `git diff`.
- **Boundary:** Read-only except write only `runs/T016-prompt-modes-review/{output,report}.md`. Do not modify source, docs, installed copy, Enloom, Playbook, or state.
- **Deliverable:** PASS / needs-rework / rejected against each phase acceptance criterion, including a concise user-level prompt exercise for `none`, `repository`, and `external`.
- **Acceptance/Checks:** Confirm no mode creates a lifecycle; `none` prohibits search; `repository` is read-only and locator-aware; `external` is explicit opt-in, bounded, and handles unavailable/stale/conflicting sources honestly; template has `evidence_mode` and Not Checked; bilingual prompts agree; no new source runtime file exists.
- **Return:** Write output.md/report.md then reply with paths and one-line verdict.

## Compatibility

C12 preflight frozen `yes` on 2026-07-31. This reviewer is independent from T015.
