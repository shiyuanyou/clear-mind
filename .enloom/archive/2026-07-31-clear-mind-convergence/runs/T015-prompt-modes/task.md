# Task Packet — T015 prompt modes

- **Goal:** Add three explicit evidence-depth prompt modes to Clear-Mind without restoring a multi-stage exploration workflow.
- **Inputs/State:** Read `tasks/phase-plan-P4.md`, current `trigger-contract.md`, `templates/decision.md`, `README.md`, and `README_EN.md`.
- **Boundary:** Modify only `clear-mind-skill/references/trigger-contract.md`, `clear-mind-skill/references/templates/decision.md`, `README.md`, `README_EN.md`; write only this run's `output.md` and `report.md`. Do not modify SKILL.md, honest-limitations.md, installed files, Enloom, Playbook, or `.enloom` control files.
- **Deliverable:** Add `evidence_mode = none | repository | external` rules; add three copyable prompts (direct organization, repository exploration, bounded external MCP/authoritative-source decision); add decision-card fields for mode and not-checked material; preserve Chinese README and equivalent English README.
- **Acceptance/Checks:** `none` prohibits searches; `repository` is read-only and path/locator-aware; `external` is explicit opt-in, bounded to decision-changing facts, and reports unavailable/conflicting sources honestly. No new source runtime files.
- **Return:** Write `output.md` and `report.md`, then reply with paths and one-line result.

## Compatibility

C12 preflight frozen `yes` on 2026-07-31. No host-installed write is authorized in this task.
