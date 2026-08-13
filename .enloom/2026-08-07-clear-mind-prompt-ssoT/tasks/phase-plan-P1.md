# Phase Plan: P1

## Phase Goal

审计 Clear-Mind 四文件 prompt 表面 + README/README_EN + PLAYBOOK 与声明 SSOT 的对齐情况；识别并清理过时约束、冗余与漂移；经用户 Gate 1 批准后落地简化后的 prompt（源 + 安装副本），保持四文件表面与 parity。

## Anti Goal

- 不改变决策契约语义：`direct|decision` 路由、`worth_doing/do_now` 两轴、Facts/Assumptions/Preferences/Recommendation 四标签、`evidence_mode=none|repository|external`、持久化阈值、Handoff 边界（Clear-Mind 只建议不调用 Enloom）。
- 不增删运行时文件（四文件表面不变）；不动 `archive/history/**`；不处理 Enloom reader migration（携带风险）。
- 不为简化而丢失可审计性：删除的约束须能溯源（历史在 archive/history，git 可查）。

## Constraints

- 四文件运行时表面不变：`clear-mind-skill/SKILL.md`、`references/trigger-contract.md`、`references/honest-limitations.md`、`references/templates/decision.md`。
- 每项变更标注类别：`cleanup`（过时删除/合并）/ `simplify`（措辞压缩）/ `align`（与 SSOT 引用一致）。
- README/README_EN 与 SKILL.md 保持描述一致（README 声明 SKILL.md 为可执行 SSOT）。
- PLAYBOOK 只更新 fleet 行摘要信息，不重构契约结构。
- 安装副本 `/Users/bigo/.agents/skills/clear-mind/` 同步后 `diff -qr` 必须为空。
- C12 preflight 证据：独立 sub-agent 可用 = yes（本运行时 Agent 工具提供 general-purpose / Explore 子代理；T001/T003/T004 将派独立 worker）。
- 源文件写操作串行（serial-integration）；不并发写共享文件。

## Strategy

serial（任务间有依赖：T001 提案 → T002 实施 → T003 dogfood → T004 review → T005 同步）。

## Ownership Table

| Resource / path | Tier | Writer | Stage |
|-----------------|------|--------|-------|
| `clear-mind-skill/**`（四文件） | serial-integration | T002 coder（唯一写者）+ control | Execute → Integrate |
| `README.md` / `README_EN.md` | serial-integration | T002 coder（唯一写者） | Execute |
| `/Users/bigo/.agents/skills/clear-mind/**` | serial-integration | T005 installer（唯一写者） | Execute |
| `.enloom/**`（含 project_state/decisions/registry） | serial-integration | control（单线程） | Integrate |
| `runs/<TASK>/**`（各 worker 自己的 output/report） | parallel-write zone | 对应 worker | Execute |
| 其余仓库内容 | read-only zone | no one | All |

## Reference Tolerance Decision Table

| Reference type in this project | Tolerates dangling? | Handling | Forces serial? |
|--------------------------------|---------------------|----------|----------------|
| markdown 链接 `[x](path)`（四文件间 + README 指向） | yes | verify 时 grep 目标存在 | no |
| 安装副本路径（diff -qr） | no | T005 必须最后跑并验证 | yes |

**Decision**: 无 forward declaration；本 phase 交付物的引用层容忍 dangling（verify 时核查链接目标）。

## Promise Registry Draft

无 forward declarations（任务全串行，输出即时消费）→ 跳过。

## Tasks

- T001 (researcher, `recorded`): 约束审计 + 提案。逐文件盘点约束并分类（current / outdated / redundant / drift）；对每项给出具体处理建议（到行）；产出提案 diff。→ Gate 1 用户批准。
- T002 (coder, `audited`): 实施经批准的提案（编辑四文件 + README/README_EN）。
- T003 (tester, `recorded`): dogfood 简化后的 prompt：3 个样本（direct / decision+none / decision+repository）验证卡片完整性与流程无歧义。
- T004 (reviewer, `audited`): 独立 review——过时约束已清、冗余已收敛、README↔SKILL↔references↔PLAYBOOK 一致、countable claims 与 git diff 吻合。
- T005 (installer, `recorded`): 同步安装副本；`diff -qr` 为空。

## Review Plan

- 每个 task 独立 review（control 应用 Verdict Decision Function，证据契约四要素）。
- T004 为独立 reviewer sub-agent；T005 后 control 复核 diff -qr 结果与 T004 结论。

## Human Decisions Needed

- **Gate 1（T001 review 后）**: 接受审计提案的变更集（可逐条增删）。
- **recon decision**: no — 领域是 skill 自身表面，边界已完全清楚，无需 recon。

## Gate Check

- Phase goal is clear: yes
- Acceptance criteria are clear: yes（四文件表面不变、语义契约保留、parity 为空、每项变更可溯源）
- Parallel ownership is defined if needed: not-needed（serial）
- Promise Registry drafted if forward declarations exist: not-needed
- recon considered: yes（no — 无需）
- **Landing gate confirmed**: yes（本文件已写入 `tasks/phase-plan-P1.md`）
