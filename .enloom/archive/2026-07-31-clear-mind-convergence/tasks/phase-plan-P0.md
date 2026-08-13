# Phase Plan: P0

## Phase Goal

Produce an evidence-backed contraction plan for the current Clear-Mind v0.5 runtime, including a minimal target contract, a complete keep/merge/remove classification, and a bounded dogfood plan.

## Anti Goal

Do not edit the live skill, entry docs, installed copy, or invent P1 implementation details that have not been justified by the audit.

## Constraints

- Treat the user's Enloom lessons and Clear-Mind direction as a hypothesis to verify against current files.
- Preserve the distinction between deciding what is worth doing and orchestrating execution.
- A shorter line count is not an acceptance criterion unless behavior and boundaries remain intact.
- Keep historical provenance out of the current-runtime classification.
- Independent sub-agent preflight is frozen as `yes`.

## Strategy

serial

## Ownership Table

| Resource / path | Tier | Writer | Stage |
|-----------------|------|--------|-------|
| `runs/T001-baseline-contraction-audit/{output,report}.md` | parallel-write zone | T001 researcher | Execute |
| `project_state.md`, `decisions.md`, `tasks/**`, `archive/**`, `.enloom/task_board.md`, `PLAYBOOK.md` | serial-integration zone | control agent | Plan / Verify / Integrate / Close |
| `clear-mind-skill/**`, `README.md`, `README_EN.md`, `/Users/bigo/.agents/skills/clear-mind/**`, `archive/history/**` | read-only zone | no one | All |

## Reference Tolerance Decision

No forward declarations or cross-worker references exist. Promise Registry is not needed.

## Tasks

- T001: audit all 19 current runtime files; identify canonical owners and duplication; propose the minimal contract, file classification, phased implementation order, and dogfood acceptance set.

## Review Plan

- Control applies the Evidence Contract to T001.
- Fresh independent review is triggered only if T001 proposes deleting a core decision boundary without a replacement owner, leaves any runtime file unclassified, or lacks evidence for a countable claim.
- One bounded rework is allowed inside the same T001 run.

## Human Decisions Needed

- recon decision: no. The repository scale and file boundary are known; T001 is the bounded audit itself.
- P1 implementation requires user acceptance of the P0 contraction boundary.

## Gate Check

- Phase goal is clear: yes
- Acceptance criteria are clear: yes
- Parallel ownership is defined if needed: not-needed
- Promise Registry drafted if forward declarations exist: not-needed
- recon considered: yes
- Landing gate confirmed: yes
