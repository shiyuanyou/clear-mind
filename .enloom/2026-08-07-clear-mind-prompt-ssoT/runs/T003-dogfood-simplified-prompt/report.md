# T003-dogfood-simplified-prompt — report.md（压缩结论，Evidence Contract 四要素）

## 1. 事实（Facts）

- 按新 prompt 字面指引完整走完 3 个样本：**样本数 = 3**；产出**内联决策卡 = 2 张**（S2/S3 各恰好一张）；**决策卡/clear-mind 文件落盘数 = 0**（无 decision.md、无 `.clear-mind/**`、无 review-result.md）；唯一写入 = packet 规定的 2 个交付文件（output.md、report.md）。
- 路由结果全部符合期望：S1 → `direct`（trigger-contract.md L7 small edit 覆盖）；S2 → `decision`+`none`（L11 + 请求显式 mode，L30）；S3 → `decision`+`repository`（L11 + 请求显式 mode，L30）。3 个请求均无歧义，未触发路由提问（L13-20、L20）。
- 新证据深度指向句位于 **SKILL.md L38**：「Evidence depth is selected via `evidence_mode` … see [trigger-contract.md §Evidence Mode]」——S2/S3 均实际引用该句并据此执行对应模式分支（S2 → §Evidence Mode L26 `none`：只用对话材料、材料外标 Not checked；S3 → L27 `repository`：只读、事实附路径/行号）。
- S2 卡：两轴 `worth_doing=conditional` / `do_now=later` + Facts/Assumptions/Preferences/Recommendation 四标签 + Not Checked 段（3 项均带 decision effect，未写成事实）+ 最短下一步 + revisit condition（SKILL.md L34 要求）。
- S3 卡：两轴 `worth_doing=no` / `do_now=no` + 四标签 + 5 条 Facts 全部带文件:行号或 git locator（模板 L26-28、SKILL.md L20-25、trigger-contract L26/28、README_EN.md L69-70、git log 2 提交）+ Reframe/Learning Step（worth_doing=no 必填项）+ 重开条件。
- 全程只读：执行前后 `git status --porcelain` 输出**逐字节一致**（无新增条目）；`ls .clear-mind` 前后均不存在。

## 2. 综合（Synthesis）

**核心结论：简化后的 prompt（4 文件，T002 新版）可无歧义地产出正确路由与完整决策卡，3 样本全部通过，验收达成（R1-R5 全绿）。**

- **路由无歧义（R1）**：S1 的 small-edit 请求被 trigger-contract L7 明确覆盖为 `direct`，prompt 文本未把「修 README」误判为决策请求；L13「Do not produce a decision card or write a Clear-Mind file」直接阻止了多余的卡与文件。
- **新指向句可用（R4）**：SKILL.md L38 是 S2/S3 证据范围的实际入口——S2 靠它走到 `none` 分支并在卡中产出 Not Checked 段；S3 靠它走到 `repository` 分支并产出带 locator 的事实。指向链 SKILL.md → trigger-contract §Evidence Mode 完整可达、可执行，无断链。
- **卡片完整性（R2/R3）**：两卡均为「恰好一张」，两轴 + 四标签齐全；Not Checked 语义正确（材料外事实被标 Not checked/assumption 而非事实，S2 的三项未检查内容均未被写成事实）；S3 事实全部带定位且未修改任何文件。
- **持久化阈值生效**：S2/S3 均执行了 SKILL.md L40-47 的阈值检查并判为不满足 → 不落盘，与期望（无文件）一致。
- **负决策收尾正确**：S3 `worth_doing=no` 附 reframe + 最小学习步骤、`do_now=no` 不转化为执行计划（SKILL.md L34）——简化后的 prompt 未丢失该条款。

## 3. 风险（Risks）

1. **S1 的「正常完成」只在路由层验证**：受本任务 Anti-goal（不修改任何文件）与 R3（git status 无新改动）约束，S1 未实际执行 README 编辑，只验证了 `direct` 路由 + 无卡 + 无文件。若需验证 direct 路径的端到端执行（真的改对拼写），需在不受只读约束的调用中补测——建议由后续 run 或用户真实使用覆盖，**不是 prompt 缺陷**。
2. **S3 证据边界**：`.enloom/**` 与 `archive/**` 内容按任务边界未读，S3 卡中「历史 run 卡片是否省略 Not Checked」为 Not Checked 项而非事实——已如实标注，不构成结论风险，但该盲区若补查可能微调 S3 的论据强度（结论方向不受影响）。
3. **single-pass 模型固有局限**：两卡由同一模型上下文一次性产出（honest-limitations §1），标签分离使推理可检，但非独立复核；S2/S3 结论均为中低风险、可逆，无需独立复核升级。
4. **tester 角色无独立 prompt asset**：本验收的执行依据是 packet + 4 个审计文件本身，未经过「安装副本」路径（`/Users/bigo/.agents/skills/**` 禁触）；安装副本与源仓库的 parity 不在本任务范围，需 T005（或安装同步 run）另行确认。

## 4. 下一步交接（Handoff）

- 交付：`output.md`（3 样本逐步执行记录，含所依据原文行号、产出卡全文、期望对照）+ 本报告。
- 结论：**3 样本全部符合期望，简化 prompt 验收通过（R1-R5 全绿）**。S2/S3 的卡结构完整、Not Checked 语义正确、repository 模式事实带 locator、全程零文件落盘；新证据深度指向句（SKILL.md L38）确实把 agent 引到 trigger-contract §Evidence Mode 并正确执行。
- 交接给 control/用户：Gate 验收可判通过；后续可按 T004（文风评价，本任务刻意未做）或安装副本 parity 验证推进；S1 端到端编辑行为建议在真实调用中自然覆盖。
- 统计（R5，可独立复核）：样本数 = 3；决策卡数 = 2；决策文件落盘数 = 0（交付文件 2 个除外）；引用的新句行号 = SKILL.md L38（证据深度指向句）；验收项 R1-R5 全部通过。
