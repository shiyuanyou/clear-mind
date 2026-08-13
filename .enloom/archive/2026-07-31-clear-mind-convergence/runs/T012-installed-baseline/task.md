# Task Packet — T012 installed baseline

- **Goal:** Prove the exact source→installed delta for P3 before any installation write.
- **Inputs/State:** Read `tasks/phase-plan-P3.md`, `project_state.md`, source `clear-mind-skill/`, and installed `/Users/bigo/.agents/skills/clear-mind/`.
- **Boundary:** Read-only except write only `runs/T012-installed-baseline/{output,report}.md`. Do not modify installed files, source, Enloom, control state, or Playbook. Do not run a sync.
- **Deliverable:** `output.md` lists the exact copy set, exact removal set, retained installed set after sync, and any unexpected installed file; `report.md` records commands/results, evidence locators, Not Checked, and Known Blind Spots.
- **Acceptance/Checks:** Establish 4 source runtime paths and 16 installed-only legacy paths; compare file contents for the three shared reference/entry files; confirm source `templates/decision.md` is install-addition; state whether any non-listed installed file exists.
- **Return:** Write both files, then reply with their paths and a one-line verdict.

## Compatibility

C12 preflight frozen `yes` on 2026-07-31; this task is a worker dispatch under the accepted P3 plan.
