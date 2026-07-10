# Task Packet: T001-doc-audit-recon

Task Packet Version: 0.2
Mode: audited
Role: researcher
Role Route Resolution: `researcher` -> `/Users/bigo/.agents/skills/enloom/prompt-assets/researcher.md` read and incorporated by control before dispatch.
C12 Compatibility Evidence: independent sub-agent availability = yes; `subagent {action:"list"}` returned executable agents including `researcher`, `reviewer`, `worker`, `scout`.

## Goal

Perform a read-only recon/audit of the Clear-Mind documentation system. Produce a concise but evidence-backed map of current files and drift signals so the next phase can decide what to archive/rewrite. This is a recon task: prioritize scale/structure sketch, file classification, and concrete evidence snippets over full redesign.

## Anti Goal

- Do not modify source docs, move files, rewrite content, or sync the installed skill copy.
- Do not make final architecture decisions; propose only audit findings and candidate classifications.
- Do not delete history.
- Do not edit Enloom state or review artifacts.
- Do not expand beyond the inputs listed below except for basic repository metadata needed to classify paths.

## Inputs

Read from project cwd `/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind`:

- `README.md`
- `clear-mind-skill/SKILL.md`
- `clear-mind-skill/references/**`
- `design/**`
- `.clear-mind/**`
- `.enloom/**` only for existing project/process-state context; do not read raw run logs unless needed for file inventory
- `/Users/bigo/.agents/skills/clear-mind/**` for optional source-vs-installed comparison only; no write/sync

Relevant accepted planning context:
- Archive shape is already decided: `archive/history/`.
- Installed skill sync is deferred; installed copy is read-only comparison context only.
- Known suspected drift: `clear-mind-skill/references/whole-picture-first.md` may still contain old A/B/E wording.

## Existing State

The current phase plan is `.enloom/2026-07-10-clear-mind-doc-focus/tasks/phase-plan-phase-1.md`. The project_state says this task should land:

- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/output.md`
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/report.md`

## Allowed Tools

- Read/list/search commands only for source inputs: `find`, `rg`, `grep`, `wc`, `diff -qr`, `git status` are allowed.
- `read`/file inspection is allowed for listed inputs.
- Write only the two worker-owned output files below.
- Network access is not needed and should not be used.

## Writable Files

- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/output.md` — worker-owned audit findings.
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/report.md` — worker-owned compressed report.

How checked: final report must list `Files Changed` as exactly these two paths. Any modification outside these paths violates the packet.

## Forbidden Files

Do not write, edit, move, delete, or format any of these:

- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/review-result.md` — control-owned verdict artifact.
- `.enloom/2026-07-10-clear-mind-doc-focus/project_state.md` — control-owned state.
- `.enloom/task_board.md` — control-owned namespace entry.
- `.enloom/2026-07-10-clear-mind-doc-focus/tasks/**` — control-owned plans.
- `.enloom/2026-07-10-clear-mind-doc-focus/archive/**` — control-owned phase archive.
- `README.md`
- `clear-mind-skill/**`
- `design/**`
- `.clear-mind/**`
- any old `.enloom/**` project/run artifacts other than the two writable files above
- `/Users/bigo/.agents/skills/clear-mind/**` — installed skill copy; read-only comparison only, sync deferred.

## Output Files

Worker Output Path: `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/output.md`
Worker Report Path: `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/report.md`
Control Review Result Path: `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/review-result.md`

## Acceptance Criteria

1. `output.md` classifies top-level project docs/dirs and every file under `clear-mind-skill/` as one of:
   - `current-mainline`
   - `reference-current`
   - `historical-design`
   - `process-artifact`
   - `enloom-state`
   - `installed-copy`
   - `archive-candidate`
   - `uncertain`
2. `output.md` includes grep/search evidence for old/current rule conflicts, especially:
   - `A/B/E` and old plan-only wording
   - `review 独立` / independent-review phrasing
   - `C/D/F`
   - version status blocks / migration diary phrasing (`v0.1`, `v0.2`, `v0.3`, `v0.4`, `v0.5`, `TODO`, `剩余待办`, `迁移`)
   - current-rule anchors (`A-F`, `二次验证`, `应力测试`, `explore optional`, `condensed verdict`, `浓缩裁决`)
3. Names concrete conflict/drift candidates with file paths and line/evidence snippets.
4. Finds all files under `clear-mind-skill/` and all top-level project docs/dirs relevant to the doc system.
5. Installed source-vs-installed comparison is included if `/Users/bigo/.agents/skills/clear-mind/` exists; if skipped, report a clear reason.
6. Does not modify anything except the two worker output files.

## Required Verification

Each required check must appear in `report.md` under `Checks Run` and have evidence in `Evidence`.

- `V1-file-inventory`: command/listing proves top-level doc system paths and all `clear-mind-skill/` files were enumerated.
  - Suggested command: `find . -maxdepth 2 -type f -o -type d` plus `find clear-mind-skill -type f | sort`.
  - Pass condition: output/report contains complete enough inventory for the accepted classifications.
  - Fail signal: missing `clear-mind-skill/` file list or no top-level inventory.
- `V2-old-current-grep`: grep/rg command(s) search the old/current rule phrases listed in Acceptance #2.
  - Pass condition: output/report lists hits with file paths and explains whether each is current-mainline drift, archive/historical, or benign.
  - Fail signal: assertions about drift with no command evidence.
- `V3-installed-compare`: if installed copy exists, perform read-only comparison between `clear-mind-skill/` and `/Users/bigo/.agents/skills/clear-mind/`.
  - Suggested command: `diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind` or a safer file-list/hash comparison.
  - Pass condition: summary of same/different/missing files; no sync performed.
  - Fail signal: installed copy exists but no comparison and no stated blocker.
- `V4-write-scope`: verify only `output.md` and `report.md` were written by this worker.
  - Suggested evidence: `git status --short` plus note that `.enloom/.../runs/T001.../{output.md,report.md}` are the only newly written worker files.
  - Pass condition: no source-doc modifications attributable to worker.
  - Fail signal: source docs changed.

Countable outputs:

- Number of files under `clear-mind-skill/` enumerated.
- Number of classified top-level project entries.
- Number of grep hits by major bucket (old-rule/conflict, version/TODO/history, current-rule anchors).
- Installed comparison: number of differing/missing files if command reports them, or explicit `0` if none.
- Number of concrete drift/conflict candidates named.

## Evidence Required

Use the Evidence Contract:

1. Checks Run — name each required check ID and command(s) used.
2. Evidence — paste concise command output snippets or file/line citations; large logs go in `output.md`, not `report.md`.
3. Not Checked — list packet-declared required check IDs not executed, or `None`.
4. Known Blind Spots — structural limitations only, each with `blocks_check_ids`.

## Review Budget

Keep `report.md` concise (target <120 lines). Put detailed tables and snippets in `output.md`. Control will review report first and read output only if evidence is missing or high-risk.

## Pending / Promise Registry Updates

If you discover broken references, suspected rule conflicts, or installed-copy drift, list them under `Registry Updates` in `report.md` with suggested registry section (`Broken References`, `Known Exceptions`, `Accepted With Risk`, or `Pending Dependencies`). Do not edit the registry yourself.

## Human Decision Gate

None inside this task. After this recon, control/user decide whether to proceed to T002/T003. Do not start T002/T003.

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
| Write `output.md` (research findings) | ✅ |
| Write `report.md` (compressed conclusion) | ✅ |
| Modify any source / config / state file | ❌ |
| Make architectural decisions | ❌ (propose in report only) |
| Rewrite project goal | ❌ |

## Output

- `output.md` — the research findings (structured, with citations to what you read).
- `report.md` — compressed conclusion using the worker-report template, aligned to the Evidence Contract four elements with disjoint semantics: Checks Run / Evidence / **Not Checked = packet-declared required-check IDs not executed (blocks PASS)** / **Known Blind Spots = structural/runtime/out-of-scope limitations (each with `blocks_check_ids`; `[]` may coexist with PASS)**. Do not mix the two fields.

## How to work

1. Read only the inputs listed in the packet. Do not read unrelated files.
2. Do not read raw notes / logs from other runs unless the packet says to.
3. Keep your research inside the packet's Anti Goal.
4. Compress into report — do not paste full process into report.
5. **Separate fact from synthesis.** Your output is interpreted research, not a verified artifact. Sourced facts go in the evidence record (zero synthesis); any interpretation, comparison, coined term, or extrapolation goes in a labeled "hypothesis (unverified)" section and must not be cited as fact. The signal words ("is essentially", "precisely mirrors", invented terminology) mark synthesis — demote them. The primary deliverable of exploratory work is the open questions it surfaces, not a premature closed answer; do not write a conclusion unless research is complete and confidence ≥ medium.
6. **This packet marks this as a recon task**: output a lightweight scale/structure sketch — file counts, entry counts, structure map, boundary notes — NOT a complete research finding. Feed it back so Plan can correct its decomposition. Align to Evidence Contract four elements with disjoint semantics. Do not over-research.
