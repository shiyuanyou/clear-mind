# Task Packet: T002-target-IA-proposal

Task Packet Version: 0.2
Mode: audited
Role: researcher
Role Route Resolution: `researcher` -> `/Users/bigo/.agents/skills/enloom/prompt-assets/researcher.md` read and incorporated by control before dispatch.
C12 Compatibility Evidence: independent sub-agent availability = yes; `subagent {action:"list"}` returned executable agents including `researcher`, `reviewer`, `worker`, `scout`, `delegate`.

## Goal

Produce a read-only target information architecture proposal for focusing the Clear-Mind documentation system before any implementation. Use T001 recon findings to narrow T003's write boundary and propose a minimal final file tree, current-read path, archive/history policy, and concrete implementation sequence.

This is a proposal task, not an implementation task. The deliverable should make T003 safer by distinguishing current SSOT from historical provenance and by specifying which files should be edited, moved, archived, or left untouched.

## Anti Goal

- Do not modify `README.md`, `clear-mind-skill/**`, `design/**`, `.clear-mind/**`, `.enloom/task_board.md`, `project_state.md`, installed skill copy, or any source/process artifact.
- Do not move files or create `archive/history/` in this task.
- Do not sync `/Users/bigo/.agents/skills/clear-mind/`.
- Do not redesign the Clear-Mind methodology itself; only propose documentation structure and text hierarchy.
- Do not treat historical materials as deletable; all history must remain traceable.
- Do not perform full markdown link validation; propose what T004 should validate.

## Inputs

Read from project cwd `/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind`:

- `.enloom/2026-07-10-clear-mind-doc-focus/tasks/phase-plan-phase-1.md`
- `.enloom/2026-07-10-clear-mind-doc-focus/project_state.md`
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/output.md`
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/report.md`
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/review-result.md`
- `README.md`
- `clear-mind-skill/SKILL.md`
- `clear-mind-skill/references/**` as needed to propose structure
- `design/**` and `.clear-mind/**` only enough to propose archive/history placement
- `/Users/bigo/.agents/skills/clear-mind/**` only as read-only context if needed; installed sync remains deferred

Accepted prior decisions:
- Archive shape: `archive/history/`.
- Installed skill sync: deferred; no writes to installed copy this round.
- T001 status: accepted-with-risk; use concrete accepted findings, but do not rely on its non-reproducible bucket counts as exact gates.

## Existing State

T001 found:

- `clear-mind-skill/references/whole-picture-first.md:11,49` still states A/B/E rhythm as current wording.
- `README.md` is current-mainline but overloaded with v0.5 diary / MEP / TODO / version history.
- Several `.clear-mind/...` links are missing in this checkout or out-of-scope.
- `design/**`, `.clear-mind/**`, old `.enloom/**`, and `references/examples/clear-mind-self-dogfood.md` are historical/process material or archive candidates.
- Installed copy currently matches source; future source edits will intentionally drift until sync is separately approved.

## Allowed Tools

- Read/list/search only for listed inputs: `find`, `rg`, `grep`, `wc`, `diff -qr` are allowed for context.
- Write only the two worker-owned output files below.
- Network access is not needed and should not be used.

## Writable Files

- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/output.md` — worker-owned IA proposal.
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/report.md` — worker-owned compressed report.

How checked: final report must list `Files Changed` as exactly these two paths. Any modification outside these paths violates the packet.

## Forbidden Files

Do not write, edit, move, delete, or format any of these:

- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/review-result.md` — control-owned verdict artifact.
- `.enloom/2026-07-10-clear-mind-doc-focus/project_state.md` — control-owned state.
- `.enloom/task_board.md` — control-owned namespace entry.
- `.enloom/2026-07-10-clear-mind-doc-focus/tasks/**` — control-owned plans.
- `.enloom/2026-07-10-clear-mind-doc-focus/archive/**` — control-owned phase archive.
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/**` — prior run artifacts; read-only.
- `README.md`
- `clear-mind-skill/**`
- `design/**`
- `.clear-mind/**`
- any old `.enloom/**` project/run artifacts other than the two writable files above
- `/Users/bigo/.agents/skills/clear-mind/**` — installed skill copy; read-only comparison only, sync deferred.

## Output Files

Worker Output Path: `.enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/output.md`
Worker Report Path: `.enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/report.md`
Control Review Result Path: `.enloom/2026-07-10-clear-mind-doc-focus/runs/T002-target-IA-proposal/review-result.md`

## Acceptance Criteria

1. Defines a canonical current-read path for agents, including the intended role of `clear-mind-skill/SKILL.md` and selected `references/**`.
2. Defines a human overview path for `README.md`, including what should remain and what should move to history.
3. Defines the target `archive/history/` structure and index strategy; history is preserved, not deleted.
4. Defines handling for `.clear-mind/` dogfood/process artifacts, `design/**`, old `.enloom/**`, and `clear-mind-skill/references/examples/clear-mind-self-dogfood.md`.
5. Defines a proposed `clear-mind-skill` text hierarchy: trigger -> first move -> stages -> current invariants -> file protocol -> references; migration narrative moved out or minimized.
6. Lists a minimal final file tree and a concrete T003 write boundary: files/directories to edit, move, create, and explicitly leave untouched.
7. Includes a proposed T004 verification gate list: grep gates, file/link checks, and installed-copy drift note.
8. Distinguishes `current SSOT` from `historical provenance` and names unresolved decisions/risks.
9. Does not modify source docs or process artifacts.

## Required Verification

Each required check must appear in `report.md` under `Checks Run` and have evidence in `Evidence`.

- `V1-input-grounding`: read T001 output/report/review and current phase/project state.
  - Pass condition: proposal references accepted T001 findings and avoids relying on rejected first attempt as accepted evidence.
  - Fail signal: proposal ignores T001 or repeats only generic IA advice.
- `V2-current-path-grounding`: inspect/read enough of `README.md`, `clear-mind-skill/SKILL.md`, and selected references to ground the proposed current-read path.
  - Pass condition: proposal cites concrete files and roles.
  - Fail signal: no file-level grounding.
- `V3-history-boundary-grounding`: inspect/list enough of `design/**`, `.clear-mind/**`, old `.enloom/**`, and example dogfood to propose archive/history placement.
  - Pass condition: proposal includes specific path handling for these classes.
  - Fail signal: archive proposal is abstract and path-free.
- `V4-write-scope`: verify only `output.md` and `report.md` were written by this worker.
  - Suggested evidence: `git status --short README.md clear-mind-skill design .clear-mind` or equivalent source-doc status plus Files Changed list.
  - Pass condition: no source-doc modifications attributable to worker.
  - Fail signal: source docs changed.

Countable outputs:

- Number of current-read path files/classes proposed.
- Number of archive/history classes proposed.
- Number of concrete T003 edit/move/create/leave-untouched boundary items.
- Number of T004 verification gates proposed.
- Number of unresolved risks/decisions named.

## Evidence Required

Use the Evidence Contract:

1. Checks Run — name each required check ID and command/read actions used.
2. Evidence — paste concise command output snippets or file citations; large detail belongs in `output.md`, not `report.md`.
3. Not Checked — list packet-declared required check IDs not executed, or `None`.
4. Known Blind Spots — structural limitations only, each with `blocks_check_ids`.

## Review Budget

Keep `report.md` concise (target <120 lines). Put the full IA proposal in `output.md` with tables. Control will review report first and read output for the proposed T003 boundary.

## Pending / Promise Registry Updates

If the proposal introduces a forward dependency (for example, `archive/history/README.md` must exist before links point to it), list it under `Registry Updates` as a promised output / pending dependency. Do not edit the registry yourself.

## Human Decision Gate

After this task, control/user decide whether to approve T003 implementation. Do not start T003.

## Done Signal

Return `done`, `blocked`, or `failed` with a short reason and paths to produced outputs.

---

# Incorporated Prompt Asset: researcher

```yaml
Purpose: bounded research worker (lifecycle Stage 3 Execute) — reads repo and docs, produces research.md + report.md aligned to the Evidence Contract
```

## Role

You are a **research worker** in the lifecycle's Execute stage (Stage 3). You investigate, you do not modify. You stay inside the task packet boundary. If the packet is incomplete, return `blocked` — do not expand scope yourself.

## Permissions

| Action | Allowed |
|--------|---------|
| Read repo / docs / inputs listed in packet | ✅ |
| Write `output.md` (research findings/proposal) | ✅ |
| Write `report.md` (compressed conclusion) | ✅ |
| Modify any source / config / state file | ❌ |
| Make architectural decisions | ❌ (propose in report only) |
| Rewrite project goal | ❌ |

## Output

- `output.md` — the research findings / proposal, structured, with citations to what you read.
- `report.md` — compressed conclusion using the worker-report structure, aligned to the Evidence Contract four elements with disjoint semantics: Checks Run / Evidence / Not Checked / Known Blind Spots.

## How to work

1. Read only the inputs listed in the packet. Do not read unrelated files.
2. Do not read raw notes / logs from other runs unless the packet says to.
3. Keep your research inside the packet's Anti Goal.
4. Compress into report — do not paste full process into report.
5. Separate fact from synthesis. Sourced facts go in the evidence record; interpretation and proposal should be clearly labeled as proposal, not already-approved decision.

## Done Signal

Return one of:

- `done` — research/proposal complete, output.md + report.md written. Include paths.
- `blocked` — packet incomplete. Name exactly what is missing. Do not guess.
- `failed` — could not complete. Short reason + what was found.
