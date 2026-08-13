# Task Packet — T013 installed sync

- **Goal:** Apply the accepted P3 source-to-installed delta exactly, making the installed Clear-Mind runtime byte-identical to the four-file source package.
- **Inputs/State:** Read `tasks/phase-plan-P3.md`, `runs/T012-installed-baseline/{output,review-result}.md`, source `clear-mind-skill/`, and installed `/Users/bigo/.agents/skills/clear-mind/`.
- **Boundary:** Modify only the four copy targets and sixteen removal targets from T012 under `/Users/bigo/.agents/skills/clear-mind/`; write only this run's `output.md` and `report.md`. Do not modify source, Enloom, Playbook, root docs, archive/history, or any other installed skill. Do not use `rsync --delete`, wildcards, or unlisted deletion.
- **Deliverable:** Apply 4 exact copies/overwrites and 16 exact named removals; write `output.md` with command results and `report.md` with checks, Not Checked, Known Blind Spots, and any failure.
- **Acceptance/Checks:** Re-list the target immediately before mutation; ensure it still matches T012; execute only the frozen paths; run `diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind`, `quick_validate.py` on installed copy, and installed file count/list afterward.
- **Return:** Write both files, then reply with their paths and a one-line verdict. If host approval is unavailable or any precondition differs, perform no mutation and report `blocked`.

## Compatibility

C12 preflight frozen `yes` on 2026-07-31; T012 has `PASS / accepted`. Host-approved installed-path writing is required.
