# T001 Document Audit Recon — Report

## Status

done — read-only recon completed. Source docs were not edited.

## Files Changed

- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/output.md`
- `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-doc-audit-recon/report.md`

## Checks Run

- **V1-file-inventory**
  - `pwd && find . -maxdepth 2 \( -type f -o -type d \) | sort && printf '\n--- clear-mind-skill files ---\n' && find clear-mind-skill -type f | sort`
  - `find README.md clear-mind-skill design .clear-mind .enloom -maxdepth 3 \( -type f -o -type d \) | sort`
  - `find clear-mind-skill -type f | sort | wc -l`
- **V2-old-current-grep**
  - `rg -n --glob '!**/runs/**' --glob '!**/artifacts/**' 'A/B/E|A-F|C/D/F|plan-only|计划-only|plan only|review 独立|independent-review|独立.*review|review.*独立|二次验证|应力测试|explore optional|condensed verdict|浓缩裁决|v0\.[1-5]|TODO|剩余待办|迁移' README.md clear-mind-skill design .clear-mind .enloom/2026-07-10-clear-mind-doc-focus/tasks .enloom/task_board.md`
  - bucket count commands with `rg ... | wc -l`
  - `rg -n '\.clear-mind/2026-[^`) ]+' README.md clear-mind-skill design .clear-mind .enloom/2026-07-10-clear-mind-doc-focus/tasks .enloom/task_board.md`
- **V3-installed-compare**
  - `if [ -d /Users/bigo/.agents/skills/clear-mind ]; then diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind; else echo 'installed copy missing'; fi`
  - normalized source/installed `find` lists plus `diff -qr`
- **V4-write-scope**
  - `git status --short`

## Evidence

- V1 inventory found `README.md`, `clear-mind-skill/`, `design/`, `.clear-mind/`, `.enloom/`, and all 20 source skill files. `find clear-mind-skill -type f | sort | wc -l` => `20`.
- V2 bucket counts: old-rule/conflict hits `41`; version/TODO/history hits `248`; current-rule anchors `104`.
- Representative V2 conflict: `clear-mind-skill/references/whole-picture-first.md:11` says plan/review rhythm outputs `askBQ A/B/E`; `:49` says `一次性输出完整 A/B/E`.
- Representative current anchors: `README.md:6`, `README.md:17`, `clear-mind-skill/SKILL.md:46`, `clear-mind-skill/references/askbq-framework.md:5`, `review-method.md:20-25`, and `templates/review.md:4` state A-F / C/D/F moved to plan / review as 二次验证 or 应力测试.
- Representative historical old-rule hits: `design/2026-06-30-clear-mind-v0.1-design.md:57`, `:76-77`, `:229`, `:269`, `:277`; `clear-mind-skill/references/examples/clear-mind-self-dogfood.md:3` explicitly labels v0.4 A/B/E + independent review as historical snapshot.
- V3 installed compare: installed directory exists; `diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind` produced no output. Normalized file lists both contain 20 paths. Differing/missing installed files: `0`.
- V4 pre-write `git status --short` showed pre-existing unrelated state: ` M .enloom/task_board.md`, `?? .enloom/2026-07-10-clear-mind-doc-focus/`, `?? .pi-subagents/`. Worker wrote only the two listed output files.

## Classification Summary

- `README.md`: `current-mainline`, but contains version diary/status and missing/out-of-scope process links.
- `clear-mind-skill/SKILL.md`: `current-mainline`.
- `clear-mind-skill/references/**`: mostly `reference-current`; `references/examples/clear-mind-self-dogfood.md` is `archive-candidate`; `references/whole-picture-first.md` is `reference-current` with high-priority rewrite drift.
- `design/**`: `historical-design` / `archive-candidate`.
- `.clear-mind/**`: `process-artifact` / `archive-candidate`.
- `.enloom/**`: `enloom-state` / process state.
- `/Users/bigo/.agents/skills/clear-mind/**`: `installed-copy`, identical to source at audit time.

## Findings

1. **high: `clear-mind-skill/references/whole-picture-first.md:11,49` — current reference still states A/B/E rhythm.** This conflicts with current A-F rules in `README.md`, `SKILL.md`, `askbq-framework.md`, `plan-method.md`, `review-method.md`, glossary, and templates.
2. **medium: `README.md:17-55` — mainline README includes long v0.5 implementation diary, MEP checklist, remaining TODO, and version history.** This is useful provenance but noisy for current-read path.
3. **medium: `README.md:17` — references `.clear-mind/2026-07-02-clear-mind-todo-rethink/review.md` and `../animist-agents/.clear-mind/2026-07-02-animist-dogfood/`; first is not present in this project inventory, second is outside packet scope.**
4. **medium: `clear-mind-skill/references/askbq-framework.md:163` — current reference links to `.clear-mind/2026-07-01-v0.5-askbq-merge/review.md`, absent from the enumerated `.clear-mind/` tree.**
5. **medium: `design/2026-07-01-clear-mind-v0.5-subagent-design.md:7,13,316-319` — historical/current-ish spec references missing `.clear-mind` decision artifact dirs.**
6. **low/benign if archived: `design/2026-06-30-clear-mind-v0.1-design.md` contains A/B/E-only and independent-review rules.** Keep as history with caveat, not current path.
7. **low/benign if caveated: `clear-mind-skill/references/examples/clear-mind-self-dogfood.md:3` contains old v0.4 wording but explicitly labels it historical and points readers to v0.5 current docs.**

## Registry Updates

- **Broken References**: `README.md:17`; `clear-mind-skill/references/askbq-framework.md:163`; `design/2026-07-01-clear-mind-v0.5-subagent-design.md:7,13,316-319` should be verified or archived with caveats.
- **Known Exceptions**: old-rule wording in `design/**` and `references/examples/clear-mind-self-dogfood.md` is acceptable only if treated as history/archive.
- **Accepted With Risk**: installed copy is identical now; after future source cleanup, installed sync remains deferred and will intentionally drift until a later sync decision.
- **Pending Dependencies**: T004 should perform full markdown relative-link verification after any T003 moves/rewrites.

## Not Checked

None. All packet-declared required checks V1-V4 were executed.

## Known Blind Spots

- `{ blocks_check_ids: [] }` Full markdown link verification was not attempted; packet asked recon and later plan assigns link verification to T004. Only inventory-backed missing-link candidates were named.
- `{ blocks_check_ids: [] }` Broad `rg` output exceeded harness display limit; report uses counts and representative command-backed snippets, with detailed synthesis in `output.md`.
- `{ blocks_check_ids: [] }` External `../animist-agents/...` target was not read because it is outside task inputs.

## Residual Risks

- Some grep hits may be benign historical provenance; final cleanup needs a current-mainline vs archive grep gate after files are moved or caveated.
- Pre-existing untracked `.enloom/2026-07-10-clear-mind-doc-focus/` means `git status` cannot by itself prove only these two files are new, but pre-write status was captured and no source docs were modified by this worker.
