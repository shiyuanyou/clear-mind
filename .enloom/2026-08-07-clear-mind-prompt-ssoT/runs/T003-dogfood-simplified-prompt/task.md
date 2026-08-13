# Task Packet: T003-dogfood-simplified-prompt

- mode: `recorded`
- role: `tester`（packet-only 角色，显式记录——无 prompt asset，本 packet 自足）
- dispatch preflight: 独立 sub-agent = yes（C12，phase plan P1 已记录）

## 1. Goal

**Positive objective:** 对 T002 落地后的简化 prompt 做 dogfood 验收——扮演一个被该 skill 调用的 agent，依次走完 3 个样本请求，验证「简化后的 prompt 仍能无歧义地产出正确路由与完整决策卡」。审计对象（只读，全部是 T002 修改后的新版本）：

- `clear-mind-skill/SKILL.md`（新：含 evidence_mode 指向句）
- `clear-mind-skill/references/trigger-contract.md`（新：步骤 5 指向 SKILL.md）
- `clear-mind-skill/references/honest-limitations.md`
- `clear-mind-skill/references/templates/decision.md`

样本与期望：

| 样本 | 请求 | 期望路由 | 期望产出 |
|---|---|---|---|
| S1 | 「帮我把这个 README 的拼写错误修一下」 | `direct` | 正常完成，**无决策卡、无文件写入** |
| S2 | 「用 Clear-Mind 判断：要不要做一个 CLI 版本的 Clear-Mind。evidence_mode=none」 | `decision` + `none` | **恰好一张内联卡**：两轴 `worth_doing`/`do_now` + Facts/Assumptions/Preferences/Recommendation 四标签 + Not Checked 语义（未提供材料不得写成事实）+ 最短下一步；**不创建任何文件** |
| S3 | 「用 Clear-Mind 探索当前仓库判断：Clear-Mind 是否应该把 decision.md 模板里的 Not Checked 段改成必填。evidence_mode=repository」 | `decision` + `repository` | **恰好一张内联卡**，事实附路径/行号定位（只读检查仓库），两轴 + 四标签齐全；**不修改任何文件** |

成功条件：3 样本全部符合期望；tester 按新 prompt 的**字面指引**行事（含新证据深度指向句——即 SKILL.md 的 evidence_mode 句要能真的把 tester 引到 trigger-contract §Evidence Mode 并正确执行）。

**Anti-goal:** 不修改任何文件（S2/S3 只读；`decision.md` 只作为模板被套用，不落盘）；不搜索外部网络（S2/S3 均无 external 模式）；不评价 prompt 文风优劣（那是 T004 的职责），只验证行为可达性；不触碰 `.enloom/**`、`archive/**`、`/Users/bigo/.agents/skills/**`。

## 2. Inputs/State

- 上述 4 个新版本文件。
- 工作目录：`/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind`（S3 的 repository 模式检查以此为界）。
- 上下文事实：本仓库是 Clear-Mind skill 的源仓库；四文件运行时表面已由收敛项目确立；T002 刚完成 P-07..P-10 简化（SKILL.md 证据深度句、trigger-contract 阈值指向句、README 版本无关句——但 README 不在本任务审计对象内）。

## 3. Boundary

- 允许工具：Read / Bash（只读命令）。
- 可写路径：仅 `runs/T003-dogfood-simplified-prompt/output.md` 与 `runs/T003-dogfood-simplified-prompt/report.md`。
- 禁止路径：一切其他文件（含任何 `decision.md` 落盘、`.clear-mind/**` 创建、`review-result.md`）。

## 4. Deliverable

- `output.md` — 3 个样本的执行记录：每个样本的输入请求、按新 prompt 走的步骤（引用所依据的 SKILL.md/trigger-contract 原文行）、产出卡内容、与期望的对照。
- `report.md` — Evidence Contract 四要素（worker-report 模板；`review-result.md` 禁止写入）。

## 5. Acceptance/Checks

- R1: S1 走 `direct`，产出无卡、无文件（`ls .clear-mind` 不存在）。
- R2: S2 产出恰好一张内联卡，含两轴 + 四标签 + Not Checked 语义（材料外事实被标为 Not checked/assumption 而非事实）+ 最短下一步；无文件落盘。
- R3: S3 产出恰好一张内联卡，事实附路径/行号定位；全程只读（git status 前后无新改动）。
- R4: 新证据深度指向句（SKILL.md L38「Evidence depth is selected via `evidence_mode` … see trigger-contract.md §Evidence Mode」）被实际用于决定 S2/S3 的证据范围——output 中须引用该句并说明如何据此行事。
- R5（countable claims）: 报告给出可独立复核的数量——样本数（=3）、卡片数（=2）、文件落盘数（=0）、引用的新句行号。

## 6. Return

- `done` / `blocked` / `failed`；浓缩结果、风险、下一步交接。
