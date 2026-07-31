# T015 Output — Prompt Modes

## Delivered

- Added the compact `evidence_mode = none | repository | external` contract to `trigger-contract.md`.
- Added `evidence_mode` and `Not Checked` to the single decision-card template.
- Added three bilingual, copyable prompts to the READMEs: direct organization, read-only repository exploration, and bounded external MCP / authoritative-source decision support.

## Contract Summary

- `none` uses only supplied material and prohibits repository and external search.
- `repository` permits only read-only, decision-changing local inspection with paths or locators.
- `external` requires explicit opt-in, limits search to decision-changing facts and 1–3 targeted questions, and records unavailable or conflicting evidence honestly.

No runtime reference file or multi-stage exploration lifecycle was added.
