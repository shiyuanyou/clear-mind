# Task Packet: T002-short-circuit

Task Packet Version: 0.2
Mode: recorded
Role: coder

## Goal

实现方案 A：自适应短路。在 clear-mind 的 trigger-contract 中加一层判断——当信息已经充分时，跳过 explore→plan→review 全流程，直接产出 condensed verdict。

## Anti Goal

- 不改变 trigger-contract 已有的 `direct` / `light` 分支
- 不改变三阶段（explore/plan/review）的方法论
- 不修改 honest-limitations.md

## Inputs

- `/Users/bigo/.agents/skills/clear-mind/references/trigger-contract.md`
- `/Users/bigo/.agents/skills/clear-mind/SKILL.md`
- clear-mind review-v2.md（方案 A 的详细设计）

## Existing State

- trigger-contract 已有三态：`direct` / `light` / `clear-mind`
- `clear-mind` 分支目前无条件进入 explore→plan→review
- 没有 condensed verdict 输出模板

## Allowed Tools

Read, Write, Edit, Bash（mkdir）

## Writable Files

- `/Users/bigo/.agents/skills/clear-mind/references/trigger-contract.md`
- `/Users/bigo/.agents/skills/clear-mind/SKILL.md`
- `/Users/bigo/.agents/skills/clear-mind/references/templates/verdict.md`（新建）

## Forbidden Files

- `project_state.md`（serial-integration，control 管）
- clear-mind 其他 reference/template 文件（非本 worker 范围）

## Output Files

- 将修改内容记录到 `runs/T002-short-circuit/output.md`

## Acceptance Criteria

1. `trigger-contract.md` 的 `clear-mind` 分支增加信息充分度 split：充分→condensed, 部分/不足→全量
2. `SKILL.md` 的 First Move 段包含 condensed verdict 的说明（2-3 行）
3. 新建 `templates/verdict.md`：condensed 输出模板，≤1 KB
4. SKILL.md 总行数仍 < 500

## Required Verification

| check_item | command | pass_condition |
|-----------|---------|----------------|
| trigger-contract 含 split 逻辑 | `grep 'condensed\|信息充分' references/trigger-contract.md` | 至少 1 处 |
| SKILL.md 含 condensed 说明 | `grep 'condensed.*verdict\|短路\|信息充分' SKILL.md` | 至少 1 处 |
| verdict 模板存在 | `ls references/templates/verdict.md` | 文件存在 |
| SKILL.md 行数 | `wc -l SKILL.md` | < 500 |

## Evidence Required

- 修改内容摘要
- grep 搜索确认新逻辑存在

## Review Budget

~2 min（三个文件，一个新建 + 两个编辑）

## Done Signal

Return `done` with paths to modified files.
