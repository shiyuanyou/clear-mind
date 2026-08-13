# Task Packet: T004-independent-review

- mode: `audited`
- role: `reviewer`（prompt asset: `enloom/prompt-assets/reviewer.md` 已加载并纳入本 packet）
- dispatch preflight: 独立 sub-agent = yes（C12，phase plan P1 已记录）

## 1. Goal

**Positive objective:** 对 T002（proposal 实现）+ T003（dogfood 验收）的产出做**独立 review**（新上下文、report-first），验证简化变更集与批准提案（D001）逐条吻合、语义契约零损伤、SSOT 对齐成立，并对 control 已写的 T002/T003 review-result 结论做独立再推导（确认或挑战）。产出三态 verdict + conclusion 提案。

**Anti-goal:** 不重做 T002/T003 的工作（不重新实现、不重跑全部 dogfood——可抽查关键卡）；不修改任何目标文件（T002/T003 的 report/output、4 个 skill 文件、README、PLAYBOOK 全部只读）；不写目标的 `review-result.md`（control 所有物）；不评价文风偏好以外的功能完整性（T003 已验行为）；不触碰 `.enloom/**` 除本 run 与目标 runs、`archive/**`、`/Users/bigo/.agents/skills/**`。

## 2. Inputs/State

读序（report-first）：
1. `runs/T002-proposal-implementation/report.md`（必需）→ output.md（仅当证据不足）。
2. `runs/T003-dogfood-simplified-prompt/report.md`（必需）→ output.md（抽查 S2/S3 卡）。
3. 最终文件态（只读）：`PLAYBOOK.md`、`clear-mind-skill/SKILL.md`、`clear-mind-skill/references/trigger-contract.md`、`clear-mind-skill/references/honest-limitations.md`、`clear-mind-skill/references/templates/decision.md`、`README.md`、`README_EN.md`。
4. 批准基线：`decisions.md` D001；`runs/T001-constraint-audit/output.md` §8 提案原文。
5. control 已写结论（可挑战）：`runs/T002-*/review-result.md`、`runs/T003-*/review-result.md`。

工作目录：`/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind`。

## 3. Boundary

- 允许工具：Read / Bash（只读命令）。
- 可写路径：仅本 run 的 `output.md` 与 `report.md`。
- 禁止路径：其余一切文件（含目标 runs 的任何文件、4 个 skill 文件、README/README_EN/PLAYBOOK、`review-result.md`）。

## 4. Deliverable

- `output.md` — review 提案：verdict + conclusion + reviewer notes（哪个 gate、缺什么证据、最小返工步）+ 建议的 Registry 条目（proposal 形式）。
- `report.md` — 按 Evidence Contract 四要素（worker-report 模板）。

## 5. Acceptance/Checks

- R1: 8 项批准变更（P-01..P-04、P-06 兑现、P-07..P-10）逐条对照 D001 与 T001 §8 原文；P-05（Drydock Index 零行保持）与 O-1（README 阈值重述保留）正确未执行。
- R2: 语义契约 6 项在最终态独立再推导完整（direct/decision、两轴、四标签、evidence_mode、阈值四条件本体、Handoff 边界句）。
- R3: SSOT 对齐——README:82「SKILL.md 可执行 SSOT」与四文件表面一致；README/README_EN 镜像（P-09/P-10 成对）；PLAYBOOK 三行 archive 路径存在 + `docked` 合法 + updated_at=2026-08-07 + 新行 underway 齐全；无 Drydock 行。
- R4: 简化完整性——trigger-contract:38 指向句与 SKILL.md §Evidence and Persistence 一致；SKILL.md:38 evidence_mode 指向句锚点 `#evidence-mode` 可解析（trigger-contract §Evidence Mode 存在）；无新断链。
- R5: countable claims 独立复算：变更文件数=5、insertions/deletions（git diff --stat）、提案落地数=8、PLAYBOOK Fleet 行数=4。
- R6: 对 T002/T003 的 control 结论（accepted）独立再推导——若分歧，说明理由与证据。

## 6. Return

- 结论 + reviewer notes（镜像自本 run report）；无 `blocked`（证据不足用 `needs-rework`）。control 集成你的提案并写目标的 review-result。
