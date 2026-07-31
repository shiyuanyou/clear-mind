# Task Packet — T017 installed prompt-modes sync

- **Goal:** Synchronize the two accepted changed runtime files to the installed Clear-Mind skill.
- **Inputs/State:** Read `tasks/phase-plan-P4.md`, T015 output/report, T016 output/review-result, source `clear-mind-skill/`, and installed `/Users/bigo/.agents/skills/clear-mind/`.
- **Boundary:** Modify only `/Users/bigo/.agents/skills/clear-mind/references/trigger-contract.md` and `/Users/bigo/.agents/skills/clear-mind/references/templates/decision.md`; write only this run's `output.md` and `report.md`. Do not modify source, other installed files, Enloom, Playbook, or root docs.
- **Deliverable:** Copy exactly the two named source files after confirming installed baseline; write output/report with pre/post parity and validation evidence.
- **Acceptance/Checks:** Recheck the installed target paths before mutation; copy exact files only; final `diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind` must be empty; installed `quick_validate.py` must pass; installed surface must remain four files.
- **Return:** Write output/report then reply with paths and verdict. If host approval is unavailable or baseline differs unexpectedly, do not mutate and report blocked.

## Compatibility

C12 preflight frozen `yes` on 2026-07-31. Host-approved write under the installed skill is required.
