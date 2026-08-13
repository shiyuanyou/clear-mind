# Phase Plan: P3

## Phase Goal

Synchronize the accepted four-file Clear-Mind source package into the installed runtime, so the installed skill has the same current decision-compressor contract.

## Anti Goal

Do not modify Enloom, migrate its optional `review.md` reader, touch archived history, alter source semantics, or use a broad/deletion-by-discovery sync mechanism.

## Constraints

- User explicitly authorized P3 on 2026-07-31.
- C12 preflight: independent sub-agent availability = yes, confirmed on 2026-07-31 before this plan was written.
- Authoritative source is exactly `clear-mind-skill/`, currently four files.
- Installed target is exactly `/Users/bigo/.agents/skills/clear-mind/`.
- Remove only the 16 installed legacy paths already audited and listed in the sync task packet; copy only the four authoritative source files.
- Installation writes require host approval; no write occurs unless that approval is granted.

## Strategy

Serial: a read-only worker confirms the precise delta; one bounded installer applies the frozen 4-copy / 16-remove set; a fresh reviewer verifies byte-level parity and validates the installed skill.

## Ownership Table

| Resource / path | Tier | Writer | Stage |
|---|---|---|---|
| `runs/T012-installed-baseline/**` | parallel-write zone | T012 researcher | Execute |
| `/Users/bigo/.agents/skills/clear-mind/**`; `runs/T013-installed-sync/**` | serial-integration zone | T013 installer | Execute |
| `runs/T014-p3-independent-review/**` | parallel-write zone | T014 reviewer | Verify |
| `.enloom/task_board.md`, `project_state.md`, `tasks/**`, `archive/**`, all `review-result.md`, `PLAYBOOK.md` | serial-integration zone | control | Plan / Verify / Integrate / Close |
| `clear-mind-skill/**`, `/Users/bigo/.agents/skills/enloom/**`, `archive/history/**` | read-only zone | no one | All |

## Promise Registry Draft

Not needed: the target file set is fully resolved before installation.

## Tasks

- T012: read-only audit of the source and installed trees; prove the exact 4-copy / 16-remove delta.
- T013: after T012 acceptance and host approval, apply only that frozen delta to the installed copy.
- T014: independently verify source-to-installed parity, structure validation, absence of legacy runtime paths, and boundary compliance.

## Review Plan

- T012 must list all copy and removal paths with locators; no inferred deletion set is accepted.
- T013 must report command outcome and its exact file set; host permission denial is a block, not a partial success.
- T014 PASS requires empty `diff -qr`, `quick_validate.py` PASS for the installed copy, exact four-file installed surface, and evidence of no Enloom/source mutation.

## Human Decisions Needed

None for P3. Enloom reader migration remains a separate phase.

## Gate Check

- Phase goal is clear: yes
- Acceptance criteria are clear: yes
- Parallel ownership is defined if needed: yes
- Promise Registry drafted if forward declarations exist: not-needed
- recon considered: yes; T012 freezes the external write set
- Landing gate confirmed: this phase plan is written to `tasks/phase-plan-P3.md`: yes
