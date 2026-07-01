# Archive Entry: phase-1-fixes-and-optimizations

## Phase Summary

修复 clear-mind skill 的遗留 TODO（路径漂移 + README 同步）+ 落地 v0.4 的方案 A（自适应短路）+ 方案 B（askBQ 方向推演）。

## Tasks Completed

| task | worker | verdict |
|------|--------|---------|
| T001-path-fix | W1 | PASS |
| T002-short-circuit | W2 | PASS |
| T003-direction-push | W3 | PASS |

## Files Changed

| file | worker | change |
|------|--------|--------|
| `references/explore-method.md` | W1 | 3 处路径漂移修正（.enloom/runs/ → .enloom/<project>/runs/） |
| `README.md`（项目源） | W1 | Status 段 + TODO 段重写 |
| `references/trigger-contract.md` | W2 | 新增 "自适应短路" 节 |
| `SKILL.md` | W2 | First Move + Can chain + References 更新 |
| `references/templates/verdict.md` | W2 | 新建 condensed 裁决模板 |
| `references/templates/plan.md` | W3 | §3.1 方向推演段 |
| `references/plan-method.md` | W3 | §3 推演说明 + §4 输出契约 |
| `references/askbq-framework.md` | W3 | 模块 B 收口段落 |

## Remaining Risks

- 方案 C（假设确认门）推迟到 dogfood 后——已记录在 README 待办
- C2 askBQ 微小澄清（3 行链接）未完成——低优先级，不计入本轮
- dogfood 尚未执行——这是 v0.3 spec C7 明确推迟的验证步骤

## Next Step

- 独立 session 跑 dogfood（方案 A+B 的落地效果验证）
- dogfood 后裁决方案 C
- 补 C2 askBQ 微小澄清
