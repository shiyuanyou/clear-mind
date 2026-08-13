# S2 回报 · 从零写活 skill

服务总目标：把 Clear-Mind 收成一份决策压缩 skill——可选的是否做 / 何时做判断；不是需求分析管线；不启动执行。本步交出运行时脊柱，让后面的 README / dogfood 有一份真正能读的活指令，而不是旧四文件的缩写。

## 做了什么

1. 围绕 `plan.md`「不变量 vs ceremony」从零写 `clear-mind-skill/SKILL.md`（中文）。不是把旧四文件粘成一份。
2. 删除活 `clear-mind-skill/references/` 整棵（`trigger-contract.md`、`honest-limitations.md`、`templates/decision.md` 及空目录）。未改快照。

## 产出在哪里

- 活运行时：`clear-mind-skill/SKILL.md`（仅此一份）
- 快照未动：`archive/history/clear-mind-skill-pre-rewrite/`（仍含旧 `SKILL.md` + `references/`）

## 验证

`find clear-mind-skill` 只剩 `clear-mind-skill/SKILL.md`。活文中搜不到 `evidence_mode`、`none|repository|external`、`direct →`、`references/`。快照目录文件仍在。

### 锁了什么

- **触发门**：`description` 写何时用 / 何时别用；已经决定要做就别进。正文补充：误进了就停，不产卡、不写文件——不是开工指令。
- **两轴独立**：`worth_doing` × `do_now`；`no` 要再框定或最小学习；`later` 要可观察再评估条件。否定或推迟不变成执行计划。
- **标签分离**：事实 / 假设 / 偏好 / 建议。未查不当事实。
- **证据**：只查会改变建议的；默认眼前材料；用户临时说看仓库或查外部时按那次判断，不是命名协议。
- **落盘**：默认对话内联；需要跨会话或难回滚才写 `.clear-mind/<created>-<project>/decision.md`；一决策一记录。
- **Enloom**：可建议，不调用、不建 `.enloom/**`、不派任务。
- **诚实限制**（短写进正文）：卡 ≠ 独立复核；证据以查到的为界；不验证下游执行。

### 收了什么

- `none|repository|external` 命名协议与三套配方口吻
- YAML 头 + 选项表；持久版额外栏目作为第二套表单
- 活 `references/` 三文件
- 「direct → 把任务做完」执行通路；也不再把 `direct` / `decision` 当具名两路协议（不变量只留「已决定则不产卡」）
- 指向 `archive/history` 的 History 段（活指令不需要）

### 相对脊柱的偏离 / 判断

- **持久化路径未改。** D5 未核实消费者，保持 `.clear-mind/<created>-<project>/decision.md`，避免静默弄断。四条件收成「跨会话 / 难回滚」；多 owner 共享与争议审计视为这两类的特例，不再具名枚举。
- **轴名仍用英文 token**（`worth_doing` / `do_now` 与 `yes|conditional|no`、`now|later|no`）。脊柱说精确枚举词次要；留下是为了可检查，不是恢复旧表单。
- **诚实限制 3 句，不是旧 5 条。** 「偏好无法证明」「落盘不保证被消费」并进标签分离与「不验证下游」，不单列。
- 决策卡示例是信息清单；空项省略写在清单外，不靠空节协议。

无路线变化。S3 / S4 仍等本检查点后人看 skill。

## 新债 / 提议主窗口写的状态

不直接改 `plan.md` / `state.md` / `debt.md`。提议：

- **state**：S2 完成。活运行时只剩一份中文 `SKILL.md`。下一步是人看 skill，再决定是否派 S3。
- **D5 仍 open**：本步选择保持路径，不是关闭消费者未知。
- **新债（建议 D9）**：活 skill 与顶层 README / `README_EN` 暂时分叉（README 仍写 `direct` / `evidence_mode` / 三套 prompt / `references/`）。这是计划内的，S3 收；在人看完 skill 之前不要假装文档已对齐。
- 不提议改 plan 路线。不提议本步安装或补 AGENTS/PROGRESS/CHANGELOG。

## 需要主窗口决定什么

计划里的自然阶段边界：**人先读新 `clear-mind-skill/SKILL.md`**，再决定是否派 S3（README 改成痛点 / 思想 / 目标）。

若读时要拍的小项（不挡「看完」本身）：

1. 轴名继续用英文 token，还是改成中文标签。
2. 落盘阈值「跨会话 / 难回滚」是否够，要不要把多 owner / 审计再写回去。
3. 误进已决定任务时「停、不产卡」是否够清楚（人已否决「direct 把任务做完」）。

双语 README、仓库形态、安装：仍留到后面检查点，本步不选边。
