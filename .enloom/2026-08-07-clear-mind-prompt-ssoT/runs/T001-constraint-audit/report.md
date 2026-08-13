# T001-constraint-audit — report.md（压缩结论，Evidence Contract 四要素）

## 1. 事实（Facts）

- 审计覆盖 7 文件（4 个 skill 表面文件 + README.md + README_EN.md + PLAYBOOK.md），逐文件逐条分类，共 **58** 条分类条目（详见 output.md）。
- 证据模式机制（`evidence_mode=none|repository|external`，缺省 none）已完整存在于 trigger-contract.md §Evidence Mode（规范 owner）、模板 YAML、README/README_EN 提示词块；模板含 `Not Checked` 段。
- 3 个 closed enloom run 已于 2026-08-07 fold：`ls .enloom/` 顶层不再含三个 run 目录，`.enloom/archive/` 含 `2026-07-01-clear-mind-fixes / 2026-07-10-clear-mind-doc-focus / 2026-07-31-clear-mind-convergence`，且每个 archived run 根下保留 `project_state.md`。
- fold 是**未提交的工作树变更**：`git status` 显示 104 条顶层路径删除（` D`）+ `?? .enloom/archive/`（未跟踪）+ ` M .enloom/task_board.md`。
- `git log -- PLAYBOOK.md` 最近提交为 4f0d570（证据模式），fold 之后无 PLAYBOOK 更新；PLAYBOOK Fleet 三行 updated_at 均停在各自创建日（最晚 2026-07-31）。
- README.md:92 / README_EN.md:97 引用「P3」阶段号说明安装副本同步；收敛项目完成于 P4（含源/安装 parity）。

## 2. 综合（Synthesis）

核心结论：**7 个文件的语义契约（6 项）全部健康、零冲突；问题集中在两类——(a) PLAYBOOK 未随 2026-08-07 fold 更新（5 项 outdated + 1 项 drift，即提案 P-01..P-06，占提案 6/10 且均为强证据）；(b) 两处弱冗余与两处用户文档阶段号措辞过时（P-07..P-10，弱证据）。**

- **最强发现（建议优先处理）**：PLAYBOOK Fleet 三行的 `run_dir`/`state_source` 指向已删除的顶层路径，lifecycle 仍为 `docked`，Drydock Index 零行——与文件自身 Source Priority 规则 2（state_source 拥有其 run 详情）及自修复条款（L20「repair this file」）直接冲突（drift P-06），且修复路径已被 F2 验证存在（`.enloom/archive/<run>/project_state.md`），可立即执行。
- SKILL.md（声明 SSOT）未提及 `evidence_mode`（语义契约第 4 项）——机制经 First Move → trigger-contract 可达，不构成矛盾，但存在 SSOT 完整性缺口；P-08 的替换句在收敛冗余的同时闭合该缺口（O-2）。
- 持久化阈值与「仅查决定性证据」规则在 agent 层文件间有双写（SKILL.md × trigger-contract.md），收敛到单一 owner（SKILL.md / trigger-contract.md §Evidence Mode）即可，属低风险措辞简化。
- README/README_EN 为有意双语镜像（非冗余）；其内联重述（如阈值四条件）为用户层自足设计，建议保留（O-1）。
- 语义契约 6 项逐条确认保留（R4）：提案不触碰任何契约项；P-07/P-08 只做「指向 owner」的措辞收敛，owner 文本不动。

## 3. 风险（Risks）

1. **fold 未提交**（F3/O-4）：`.enloom/archive/` 为未跟踪状态。若先提交 fold 再修 PLAYBOOK，git 历史与 drydock 记录一致；若顺序颠倒或直接丢弃工作树变更，PLAYBOOK 修复将失去依据。control 需先确定 fold 提交时机。
2. **P-04 词汇依赖**（O-3）：lifecycle `archived` 取值须对照 workspace-playbook skill 词汇表核验（词汇表位于禁止路径内，本审计未读）。若词汇表无 `archived`，需改用 fold 约定值，避免引入词汇表外取值。
3. **P-09/P-10 必须成对落地**（O-5）：中英镜像不同步会造成两文档描述漂移。
4. **弱证据提案（P-07..P-10）**：非错误，属措辞/引用卫生；若 control 判定收益低于改动成本，可整体搁置，不影响正确性。
5. 本审计未读取 `.enloom/**` 与 `archive/**` 内容（Anti Goal），fold 的**细节**（如 archive 内是否有 fold 记录文件可作 drydock `record` 字段）未核验，P-05 的 record 值以「project_state.md 或 fold 记录路径」表述，control 执行时可进一步确认。

## 4. 下一步交接（Handoff）

- 交付：`output.md`（58 条分类清单 + 10 条提案 + 6 观察项，全部带行号定位与建议动作）+ 本报告。
- 建议交接给 control + 用户做 **Gate 1**：优先决策 P-01..P-06（PLAYBOOK fold 修复，强证据、路径已验证、与 fold 提交动作绑定）；P-07..P-10 按收益取舍。
- 统计（R5）：审计文件 7；分类条目 58；提案 10（outdated 7 / redundant 2 / drift 1）。
- 语义契约保留确认（R4）：6 项全保留，详见 output.md §10。
