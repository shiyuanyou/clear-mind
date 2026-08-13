# Task Packet: T001-constraint-audit

- mode: `recorded`
- role: `researcher`（prompt asset: `enloom/prompt-assets/researcher.md` 已加载并纳入本 packet）
- dispatch preflight: 独立 sub-agent = yes（C12，phase plan P1 已记录）

## 1. Goal

**Positive objective:** 对 Clear-Mind prompt 表面做逐文件约束审计，产出可被 control + 用户直接决策的变更提案。审计对象恰为以下 7 个文件（全部只读）：

1. `clear-mind-skill/SKILL.md`
2. `clear-mind-skill/references/trigger-contract.md`
3. `clear-mind-skill/references/honest-limitations.md`
4. `clear-mind-skill/references/templates/decision.md`
5. `README.md`
6. `README_EN.md`
7. `PLAYBOOK.md`

工作目录：`/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind`（本 packet 所有路径相对此目录）。

对每个文件中的每一条「约束 / 陈述 / 规则」（含 frontmatter description、章节标题下的规则句、README 提示词块、PLAYBOOK 表头与 Source Priority），分类为：

- `current` — 当前有效，保留。
- `outdated` — 过时：与当前语义（见 Anti Goal 中的语义契约）、P4 证据模式机制、或已发生的事实（如已完成的同步、已折叠的项目）不符。
- `redundant` — 冗余：与另一文件的规则重复（双写同一 SSOT 规则），需收敛到单一 owner。
- `drift` — 漂移：与声明 SSOT（README:82 声明 SKILL.md 为可执行 SSOT；PLAYBOOK Source Priority 声明「冲突时修复本文件」）描述不一致。

**产出提案**：对每个 `outdated` / `redundant` / `drift` 项，给出具体处理建议，格式为提案 diff 条目：

```
[ID] <文件>:<行号或位置> — 类别 — 一句话现状 — 建议动作（删除/合并到<目标文件>/措辞简化/引用更新）— 理由
```

建议动作必须具体到「改成什么样」（可直接执行），合并方向必须指明单一 owner 文件。

成功条件：7 个文件全部覆盖；语义契约（Anti Goal 列出的 6 项）在提案中保持完整；每个建议可溯源。

**Anti-goal:** 不修改任何文件（只读审计）；不涉及 `archive/history/**`、`.enloom/**` 内容、`/Users/bigo/.agents/skills/**` 安装副本；不处理 Enloom reader migration；不自行决定最终变更集（那是 control + 用户的 Gate 1 决策）；不扩大审计对象到 7 个文件之外（可引用 git log 佐证版本历史，但非审计对象）。

## 2. Inputs/State

- 上述 7 个文件（相对工作目录）。
- 声明 SSOT 依据：README.md:82「可执行的 SSOT 见 clear-mind-skill/SKILL.md」；PLAYBOOK.md §Source Priority（1. Product SSOT 拥有产品/运行时事实；冲突时修复 PLAYBOOK）。
- 语义契约（提案必须保留，不得建议删除）：
  1. `direct|decision` 两路由；
  2. `worth_doing=yes|conditional|no` 与 `do_now=now|later|no` 两轴；
  3. Facts / Assumptions / Preferences / Recommendation 四标签；
  4. `evidence_mode=none|repository|external`（P4 机制，缺省 none）；
  5. 持久化阈值（跨 session / 高代价难回滚 / 多 owner / 证据争议，四条件任一）；
  6. Handoff 边界（Clear-Mind 只建议 Enloom，不调用、不创建 `.enloom/**`、不自动开始执行）。
- 已发生事实（供 outdated 判定）：2026-07-31 收敛项目完成四文件表面 + P4 证据模式 + 源/安装 parity；3 个 closed enloom 项目已于 2026-08-07 fold 到 `.enloom/archive/`。

## 3. Boundary

- 允许工具：Read / Bash（只读命令：ls、grep、git log --oneline、wc -l 等）。
- 可写路径：仅 `runs/T001-constraint-audit/output.md` 与 `runs/T001-constraint-audit/report.md`。
- 禁止路径：7 个审计文件本身、`archive/**`、`.enloom/**`、`/Users/bigo/.agents/skills/**`、`clear-mind-skill/references/templates/**` 之外的其他文件。
- `review-result.md` 是 control 所有物，禁止写入。

## 4. Deliverable

- `runs/T001-constraint-audit/output.md` — 约束清单（7 文件逐文件、逐条，含定位）+ 分类 + 提案 diff 条目。
- `runs/T001-constraint-audit/report.md` — 压缩结论，按 Evidence Contract 四要素。
- 禁止写 `review-result.md`。

## 5. Acceptance/Checks

- R1: 7 个文件每个都产出至少一行「文件已审」的清单段；无遗漏文件。
- R2: 每条 `outdated|redundant|drift` 项都有 `[ID] 文件:位置 — 类别 — 建议动作 — 理由` 提案条目；`current` 项列入清单即可。
- R3: 提案建议动作具体到可直接执行（含合并的单一 owner 文件与简化后的措辞）。
- R4: 提案不触碰 Anti Goal 的 6 项语义契约（逐条确认保留）。
- R5（countable claims）: 报告须给出可独立复核的数量——审计文件数（=7）、分类条目总数、提案条数（outdated+redundant+drift 之和）。

## 6. Return

- `done` — output.md + report.md 已写，附路径；浓缩结果、风险、下一步交接。
- `blocked` — packet 缺什么，明确点名。
- `failed` — 短原因 + 已发现内容。
