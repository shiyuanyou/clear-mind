# Task Packet: T003-direction-push

Task Packet Version: 0.2
Mode: recorded
Role: coder

## Goal

实现方案 B：askBQ 方向推演。在 plan.md 模板的 askBQ B 输出后加一段——从 B.3 升维破局方向中挑一个，实际推演一步（最小可验证假设 + 当前方案的第一步失效点）。

## Anti Goal

- 不改变 askBQ 的模块结构（A/B/E 归属不动）
- 不新增参考文件
- 不修改 review-method.md（Scheme B 只影响 plan 侧）

## Inputs

- `/Users/bigo/.agents/skills/clear-mind/references/templates/plan.md`
- `/Users/bigo/.agents/skills/clear-mind/references/plan-method.md`
- `/Users/bigo/.agents/skills/clear-mind/references/askbq-framework.md`

## Existing State

- `templates/plan.md` 的 §3 是 askBQ B 三版问题，§4 是缺失信息
- `plan-method.md` 的 §3 描述 askBQ 衔接但无方向推演步骤
- `askbq-framework.md` 的模块 B 只定义三版问题，无推演

## Allowed Tools

Read, Edit

## Writable Files

- `/Users/bigo/.agents/skills/clear-mind/references/templates/plan.md`
- `/Users/bigo/.agents/skills/clear-mind/references/plan-method.md`
- `/Users/bigo/.agents/skills/clear-mind/references/askbq-framework.md`

## Forbidden Files

- `project_state.md`（serial-integration，control 管）
- clear-mind 其他文件（非本 worker 范围）

## Output Files

- 将修改内容记录到 `runs/T003-direction-push/output.md`

## Acceptance Criteria

1. `templates/plan.md`：§3 后新增 `### 方向推演` 段（2-3 行模板，含"选一个方向推到假设"的指引）
2. `plan-method.md`：§3 衔接段说明方向推演是 askBQ 的收口步骤（2-3 行）
3. `askbq-framework.md`：模块 B 尾部注明方向推演的调用关系（1-2 行）

## Required Verification

| check_item | command | pass_condition |
|-----------|---------|----------------|
| plan 模板含方向推演段 | `grep '方向推演\|B.3.*推\|push.*direction' references/templates/plan.md` | 至少 1 处 |
| plan-method 含推演说明 | `grep '方向推演\|推演.*方向\|B.3' references/plan-method.md` | 至少 1 处 |
| askbq-framework 含调用说明 | `grep '推演\|方向.*plan\|plan.*方向' references/askbq-framework.md` | 至少 1 处 |

## Evidence Required

- 修改内容摘要
- grep 搜索确认新段存在

## Review Budget

~2 min（三个文件，轻量编辑）

## Done Signal

Return `done` with paths to modified files.
