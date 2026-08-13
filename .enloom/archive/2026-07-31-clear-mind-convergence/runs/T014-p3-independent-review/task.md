# Task Packet — T014 P3 independent review

- **Goal:** Independently decide whether P3 installed-copy synchronization meets its frozen acceptance contract.
- **Inputs/State:** Read `tasks/phase-plan-P3.md`, `project_state.md`, T012/T013 task/output/report/review artifacts, source `clear-mind-skill/`, installed `/Users/bigo/.agents/skills/clear-mind/`, and current `git diff --name-only`.
- **Boundary:** Read-only except write only `runs/T014-p3-independent-review/{output,report}.md`. Do not modify installed files, source, Enloom, Playbook, or control state.
- **Deliverable:** `output.md` issues PASS / needs-rework / rejected against explicit criteria; `report.md` records commands/results, evidence locators, Not Checked, and Known Blind Spots.
- **Acceptance/Checks:** Independently run parity diff, installed structural validation, exact installed-tree listing/count, and scope scan proving no P3 source or Enloom mutation. Check that T013 used only the frozen 4-copy / 16-remove delta. Carry the optional Enloom legacy reader as a named non-blocking exception.
- **Return:** Write both files, then reply with their paths and one-line verdict.

## Compatibility

C12 preflight frozen `yes` on 2026-07-31; reviewer is independent from T012/T013.
