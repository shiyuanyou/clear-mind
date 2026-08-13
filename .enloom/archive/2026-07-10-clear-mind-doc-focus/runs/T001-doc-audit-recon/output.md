# T001 Document Audit Recon — Output

## Scope and Method

Read-only recon of the Clear-Mind documentation system from project cwd. Source docs were not edited. Writable worker files are only this `output.md` and sibling `report.md`.

## Commands Run / Evidence Log

### V1-file-inventory

Command:

```sh
pwd && find . -maxdepth 2 \( -type f -o -type d \) | sort && printf '\n--- clear-mind-skill files ---\n' && find clear-mind-skill -type f | sort
```

Evidence excerpt:

```text
/Users/bigo/cloudDocs/NewIdeas/clear-mind
.
./.clear-mind
./.clear-mind/2026-07-01-clear-mind-self
./.enloom
./.enloom/2026-07-01-clear-mind-fixes
./.enloom/2026-07-10-clear-mind-doc-focus
./.enloom/task_board.md
./clear-mind-skill
./clear-mind-skill/references
./clear-mind-skill/SKILL.md
./design
./design/2026-06-30-clear-mind-v0.1-design.md
./design/2026-06-30-clear-mind-v0.2-explore-design.md
./design/2026-07-01-clear-mind-v0.3-optimization-design.md
./design/2026-07-01-clear-mind-v0.5-subagent-design.md
./README.md

--- clear-mind-skill files ---
clear-mind-skill/references/analogy-framework.md
clear-mind-skill/references/askbq-framework.md
clear-mind-skill/references/examples/clear-mind-self-dogfood.md
clear-mind-skill/references/expansion-framework.md
clear-mind-skill/references/explore-method.md
clear-mind-skill/references/feasibility-framework.md
clear-mind-skill/references/glossary.md
clear-mind-skill/references/honest-limitations.md
clear-mind-skill/references/plan-method.md
clear-mind-skill/references/review-method.md
clear-mind-skill/references/search-strategy.md
clear-mind-skill/references/source-priority.md
clear-mind-skill/references/templates/explore.md
clear-mind-skill/references/templates/plan.md
clear-mind-skill/references/templates/project-entry.md
clear-mind-skill/references/templates/review.md
clear-mind-skill/references/templates/verdict.md
clear-mind-skill/references/trigger-contract.md
clear-mind-skill/references/whole-picture-first.md
clear-mind-skill/SKILL.md
```

Additional scoped inventory command:

```sh
find README.md clear-mind-skill design .clear-mind .enloom -maxdepth 3 \( -type f -o -type d \) | sort
```

Evidence excerpt:

```text
.clear-mind/2026-07-01-clear-mind-self/explore.md
.clear-mind/2026-07-01-clear-mind-self/plan-v2.md
.clear-mind/2026-07-01-clear-mind-self/plan.md
.clear-mind/2026-07-01-clear-mind-self/research.md
.clear-mind/2026-07-01-clear-mind-self/review-v2.md
.clear-mind/2026-07-01-clear-mind-self/review.md
.enloom/2026-07-01-clear-mind-fixes/project_state.md
.enloom/2026-07-01-clear-mind-fixes/tasks/phase-plan-phase-1.md
.enloom/2026-07-10-clear-mind-doc-focus/project_state.md
.enloom/2026-07-10-clear-mind-doc-focus/tasks/phase-plan-phase-1.md
.enloom/task_board.md
clear-mind-skill/... 20 files listed above
design/2026-06-30-clear-mind-v0.1-design.md
design/2026-06-30-clear-mind-v0.2-explore-design.md
design/2026-07-01-clear-mind-v0.3-optimization-design.md
design/2026-07-01-clear-mind-v0.5-subagent-design.md
README.md
```

Counts:

```text
find clear-mind-skill -type f | sort | wc -l  => 20
find . -maxdepth 2 \( -type f -o -type d \) | sort | wc -l => 33
```

### V2-old-current-grep

Command:

```sh
rg -n --glob '!**/runs/**' --glob '!**/artifacts/**' 'A/B/E|A-F|C/D/F|plan-only|计划-only|plan only|review 独立|independent-review|独立.*review|review.*独立|二次验证|应力测试|explore optional|condensed verdict|浓缩裁决|v0\.[1-5]|TODO|剩余待办|迁移' README.md clear-mind-skill design .clear-mind .enloom/2026-07-10-clear-mind-doc-focus/tasks .enloom/task_board.md
```

Bucket counts:

```text
old_rule_conflict 41
version_todo_history 248
current_anchors 104
```

Representative old/current and current-anchor hits:

```text
clear-mind-skill/references/whole-picture-first.md:11: ... askBQ A/B/E 一次性完整产出 ...
clear-mind-skill/references/whole-picture-first.md:49:1. **一次性输出完整 A/B/E** ...
README.md:6: ... askBQ A-F ... review ... 二次验证
README.md:17: ... askBQ A-F 合并 ... 二次验证/应力测试 ...
README.md:26:**grep 闸门通过**：v0.4 的「plan 只用 A/B/E」「review 独立编写」作为当前规则零命中；A-F / 二次验证正向声明覆盖 8 文件。
README.md:32: ... C/D/F 从 review 移回 plan，一次输出完整 A-F；review 改为二次验证/应力测试
clear-mind-skill/references/examples/clear-mind-self-dogfood.md:3: ... v0.4 ... plan 用 A/B/E、review 独立裁决。v0.5 已将 C/D/F 移回 plan ...
clear-mind-skill/SKILL.md:46:- **plan** outputs askBQ **A-F all six modules** ... C/D/F were moved back from review to plan).
clear-mind-skill/references/askbq-framework.md:5: ... plan 阶段输出全部 A-F ... A/B/E-only 拆分，C/D/F 已从 review 移回 plan ... 二次验证/应力测试 ...
clear-mind-skill/references/review-method.md:20:## 2. 与 Stage 1 的边界（v0.5：二次验证，不再独立裁决）
clear-mind-skill/references/templates/review.md:4:> **二次验证/应力测试**（v0.5）：plan 已输出 A-F 完整结论 ...
design/2026-06-30-clear-mind-v0.1-design.md:57:| 6 | askBQ | **仅 plan 阶段引擎（A/B/E）** ...
design/2026-06-30-clear-mind-v0.1-design.md:77:- **Stage 2 (review)** ... **独立编写**（不用 askBQ 的 C/D/F） ...
```

Reference/path grep command:

```sh
rg -n '\.clear-mind/2026-[^`) ]+' README.md clear-mind-skill design .clear-mind .enloom/2026-07-10-clear-mind-doc-focus/tasks .enloom/task_board.md
```

Evidence excerpt:

```text
README.md:17:详见 `.clear-mind/2026-07-02-clear-mind-todo-rethink/review.md` ... and `../animist-agents/.clear-mind/2026-07-02-animist-dogfood/`
design/2026-07-01-clear-mind-v0.5-subagent-design.md:7:详细裁决见 `.clear-mind/2026-07-01-v0.5-askbq-merge/` 和 `.clear-mind/2026-07-01-v0.5-subagent-isolation/`。
design/2026-07-01-clear-mind-v0.5-subagent-design.md:13:... `.clear-mind/2026-07-02-clear-mind-todo-rethink/review.md` ...
clear-mind-skill/references/askbq-framework.md:163:推翻裁决见 `.clear-mind/2026-07-01-v0.5-askbq-merge/review.md`（WORTH-IT）。
```

### V3-installed-compare

Commands:

```sh
if [ -d /Users/bigo/.agents/skills/clear-mind ]; then diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind; else echo 'installed copy missing'; fi
```

Result: command produced no output, which for `diff -qr` indicates no differing or missing files.

Additional file-list comparison command:

```sh
if [ -d /Users/bigo/.agents/skills/clear-mind ]; then
  printf 'source files\n'; find clear-mind-skill -type f | sort;
  printf 'installed files\n'; find /Users/bigo/.agents/skills/clear-mind -type f | sed 's#^/Users/bigo/.agents/skills/clear-mind#clear-mind-skill#' | sort;
  printf 'diff\n'; diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind || true;
fi
```

Evidence: source and installed lists both contain the same 20 normalized paths; `diff` section had no entries. Installed differing/missing files: `0`.

### V4-write-scope

Pre-write command:

```sh
git status --short
```

Pre-write evidence:

```text
 M .enloom/task_board.md
?? .enloom/2026-07-10-clear-mind-doc-focus/
?? .pi-subagents/
```

Interpretation: unrelated pre-existing modified/untracked state existed before this worker wrote outputs. This worker did not modify source docs and only writes the two allowed files.

## Classification Tables

### Top-level / doc-system entries

| Path | Classification | Notes |
|---|---|---|
| `README.md` | current-mainline | Human overview / status entry; contains current A-F and review second-pass wording, but also long version diary and links to missing/out-of-scope process artifacts. |
| `clear-mind-skill/` | current-mainline | Runtime skill source tree / primary agent read path. |
| `clear-mind-skill/SKILL.md` | current-mainline | Main installed-skill entry. Current A-F / optional explore / condensed verdict / Landing Discipline. |
| `clear-mind-skill/references/` | reference-current | Method references loaded on demand; most are current, one drift candidate below. |
| `design/` | historical-design / archive-candidate | Versioned specs v0.1-v0.5; valuable provenance, not default current-read path. Candidate for `archive/history/` index/move. |
| `design/2026-06-30-clear-mind-v0.1-design.md` | historical-design / archive-candidate | Explicit old A/B/E-only and review-independent rules. |
| `design/2026-06-30-clear-mind-v0.2-explore-design.md` | historical-design / archive-candidate | Explore design provenance. |
| `design/2026-07-01-clear-mind-v0.3-optimization-design.md` | historical-design / archive-candidate | Optimization/spec provenance, version/TODO language. |
| `design/2026-07-01-clear-mind-v0.5-subagent-design.md` | historical-design / archive-candidate | Still close to current v0.5 direction, but spec/diary and references missing `.clear-mind` paths in this checkout. |
| `.clear-mind/` | process-artifact / archive-candidate | Dogfood/self-run artifacts; only `2026-07-01-clear-mind-self` present in inventory. |
| `.clear-mind/2026-07-01-clear-mind-self/*` | process-artifact / archive-candidate | Historical self-analysis outputs (`explore`, `plan`, `review`, v2 variants). |
| `.enloom/` | enloom-state | Enloom control/process state; not Clear-Mind runtime docs. |
| `.enloom/2026-07-01-clear-mind-fixes/` | enloom-state / process-artifact | Old Enloom project state, tasks, runs. |
| `.enloom/2026-07-10-clear-mind-doc-focus/` | enloom-state | Active Enloom project for doc focus. |
| `/Users/bigo/.agents/skills/clear-mind/` | installed-copy | Read-only installed copy. `diff -qr` identical to source at audit time. |

### `clear-mind-skill/` files (20 total)

| Path | Classification | Drift note |
|---|---|---|
| `clear-mind-skill/SKILL.md` | current-mainline | No old-rule drift found in sampled lines; current A-F / second-pass review. |
| `clear-mind-skill/references/analogy-framework.md` | reference-current | Framework; migration wording is conceptual, benign. |
| `clear-mind-skill/references/askbq-framework.md` | reference-current | Current A-F and C/D/F moved to plan; includes historical decision trace to missing `.clear-mind/...v0.5-askbq-merge/review.md`. |
| `clear-mind-skill/references/examples/clear-mind-self-dogfood.md` | archive-candidate | Explicitly v0.4 historical snapshot; old A/B/E/review-independent wording is caveated. Better outside default current path or clearly under history. |
| `clear-mind-skill/references/expansion-framework.md` | reference-current | Current framework. |
| `clear-mind-skill/references/explore-method.md` | reference-current | Current optional explore wording and corrected `.clear-mind` vs `.enloom` path note. |
| `clear-mind-skill/references/feasibility-framework.md` | reference-current | Current framework; migration wording generic. |
| `clear-mind-skill/references/glossary.md` | reference-current | Current A-F and second-pass review terms. |
| `clear-mind-skill/references/honest-limitations.md` | reference-current | Current v0.5 honest limitation; mentions future sub-agent isolation and single-context risk. |
| `clear-mind-skill/references/plan-method.md` | reference-current | Current A-F plan method. |
| `clear-mind-skill/references/review-method.md` | reference-current | Current second-pass / stress-test review method. |
| `clear-mind-skill/references/search-strategy.md` | reference-current | Current explore support. |
| `clear-mind-skill/references/source-priority.md` | reference-current | Current explore/source discipline. |
| `clear-mind-skill/references/templates/explore.md` | reference-current | Current template; v0.1 compatibility note benign. |
| `clear-mind-skill/references/templates/plan.md` | reference-current | Current A-F plan template. |
| `clear-mind-skill/references/templates/project-entry.md` | reference-current | Lightweight project entry template. |
| `clear-mind-skill/references/templates/review.md` | reference-current | Current second-pass / stress-test review template. |
| `clear-mind-skill/references/templates/verdict.md` | reference-current | Current condensed verdict template. |
| `clear-mind-skill/references/trigger-contract.md` | reference-current | Current trigger / optional explore / condensed verdict. |
| `clear-mind-skill/references/whole-picture-first.md` | reference-current + archive-candidate for rewrite | **Drift candidate:** still states current plan outputs A/B/E at lines 11 and 49; conflicts with A-F mainline. |

## Concrete Drift / Conflict Candidates

1. **High — `clear-mind-skill/references/whole-picture-first.md:11,49` current-reference old rule.**
   - Evidence: `askBQ A/B/E 一次性完整产出`; `一次性输出完整 A/B/E`.
   - Why it matters: `SKILL.md` lists this as current rhythm stance; `README.md`, `SKILL.md`, `askbq-framework.md`, `plan-method.md`, and `glossary.md` say plan outputs A-F.
   - Candidate action: rewrite current wording to A-F; preserve historical A/B/E provenance only if explicitly marked history.

2. **Medium — `README.md` is current-mainline but contains long version diary/status block.**
   - Evidence: `README.md:17-55` includes v0.5 status diary, MEP checklist, remaining TODO, v0.4/v0.3/v0.2/v0.1 history.
   - Why it matters: phase plan wants a focused current path; version diary increases chance old rules remain visible on main path.
   - Candidate action: slim README to current overview + short history pointer; move diary/provenance under `archive/history/`.

3. **Medium — `README.md:17` references process artifacts absent from this checkout / outside scope.**
   - Evidence: grep found `.clear-mind/2026-07-02-clear-mind-todo-rethink/review.md`, but inventory shows only `.clear-mind/2026-07-01-clear-mind-self/` under this project. It also references `../animist-agents/.clear-mind/2026-07-02-animist-dogfood/`, outside listed inputs.
   - Candidate action: verify during link check; either add archive index/context or replace with stable history note.

4. **Medium — `clear-mind-skill/references/askbq-framework.md:163` current-reference points to missing local decision artifact.**
   - Evidence: `.clear-mind/2026-07-01-v0.5-askbq-merge/review.md` referenced; inventory under `.clear-mind/` only shows `2026-07-01-clear-mind-self/`.
   - Candidate action: move decision trace to archive index or mark as historical external/missing reference.

5. **Medium — `design/2026-07-01-clear-mind-v0.5-subagent-design.md` references missing `.clear-mind` decision dirs.**
   - Evidence: lines 7, 13, 316-319 mention `.clear-mind/2026-07-01-v0.5-askbq-merge/`, `.clear-mind/2026-07-01-v0.5-subagent-isolation/`, `.clear-mind/2026-07-02-clear-mind-todo-rethink/review.md`.
   - Candidate action: if design specs move to `archive/history/`, archive index should state that some provenance links are historical/may be absent in this checkout.

6. **Low/benign if archived — `design/2026-06-30-clear-mind-v0.1-design.md` old A/B/E and independent-review rules.**
   - Evidence: lines 57, 76-77, 229, 269, 277 contain old rule text.
   - Why low: already historical spec by filename/content; problem only if left on default current path without caveat.

7. **Low/benign if caveated — `clear-mind-skill/references/examples/clear-mind-self-dogfood.md:3` old v0.4 wording.**
   - Evidence: file explicitly says historical snapshot and points to v0.5 templates/method docs as current.
   - Candidate action: classify under archive/history or keep with strong historical label; avoid default load path for new agents.

## Synthesis / Candidate IA Signals (not final decisions)

- Current agent path appears to be: `clear-mind-skill/SKILL.md` → `references/trigger-contract.md`, `explore-method.md`, `plan-method.md`, `review-method.md`, `askbq-framework.md`, `whole-picture-first.md`, templates, glossary/honest-limitations as needed.
- Historical/process path appears to be: `design/**`, `.clear-mind/**`, old `.enloom/**`, `references/examples/clear-mind-self-dogfood.md`, and version diary sections in README.
- Installed copy is not drifted at file-content level: source and installed skill are identical at audit time, so cleanup of source would later need explicit deferred sync decision.

## Countable Outputs

- Files under `clear-mind-skill/` enumerated: 20.
- Classified top-level/doc-system entries: 15 rows in top-level table, plus 20 clear-mind-skill file rows.
- Grep hits by major bucket: old-rule/conflict 41; version/TODO/history 248; current-rule anchors 104.
- Installed comparison: 0 differing/missing files.
- Concrete drift/conflict candidates named: 7.

## Residual Risks

- The broad `rg` output was truncated by the harness after 50KB; bucket counts and representative evidence are included, but not every hit is pasted here.
- Markdown link validity was not fully checked; only path-reference grep and inventory-based missing-path candidates were collected because full link verification is assigned to later T004.
- External path `../animist-agents/...` was not read because it is outside the packet inputs.
