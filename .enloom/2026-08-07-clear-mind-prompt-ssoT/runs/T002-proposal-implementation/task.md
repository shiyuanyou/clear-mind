# Task Packet: T002-proposal-implementation

- mode: `audited`
- role: `coder`（prompt asset: `enloom/prompt-assets/coder.md` 已加载并纳入本 packet）
- dispatch preflight: 独立 sub-agent = yes（C12，phase plan P1 已记录）

## 1. Goal

**Positive objective:** 按已批准的提案（D001，Gate 1）落地全部变更，只动本 packet 列出的 6 个文件：

| # | 文件（相对工作目录） | 变更 |
|---|---|---|
| 1 | `PLAYBOOK.md` | P-01..P-04：三行 Fleet `run_dir`/`state_source` 改指 `.enloom/archive/…`；三行 `updated_at` → `2026-08-07`；lifecycle 保持 `docked` 不动；Drydock Index 保持零行（P-05 不执行） |
| 2 | `PLAYBOOK.md` | P-11（新增）：为当前 run `clear-mind-prompt-ssoT` 追加一行 Fleet 行（依据 PLAYBOOK L22-24「新 run 规则」：同一变更中创建本地权威源 + 写行）：`work_id=clear-mind-prompt-ssoT`、`skill=enloom`、`skill_space=.enloom`、`run_dir=.enloom/2026-08-07-clear-mind-prompt-ssoT`、`lifecycle=underway`、`stage=P1`、`summary=清理过时约束、简化 prompt、对齐 SSOT`、`state_source=.enloom/2026-08-07-clear-mind-prompt-ssoT/project_state.md`、`handoff=—`、`created_at=2026-08-07`、`updated_at=2026-08-07`、`skill_rev=v0.5` |
| 3 | `clear-mind-skill/references/trigger-contract.md` | P-07：§decision Route 步骤 5 替换为「Persist one `decision.md` only if the persistence threshold in SKILL.md §Evidence and Persistence is met (cross-session / costly-or-irreversible / multi-owner / evidence-dispute).」 |
| 4 | `clear-mind-skill/SKILL.md` | P-08：§Evidence and Persistence 首句「Gather deeper evidence only when an unknown could reverse the recommendation or failure cost is high.」替换为「Evidence depth is selected via `evidence_mode` (`none` default \| `repository` \| `external`) — see [trigger-contract.md §Evidence Mode](references/trigger-contract.md#evidence-mode).」 |
| 5 | `README.md` | P-09：L92 同步说明改为版本无关现在时（不用日期也不用阶段号）：「已安装副本位于 `/Users/bigo/.agents/skills/clear-mind/`，与 `clear-mind-skill/` 保持同步；`diff -qr` 验证两者一致。后续源包变更仍需显式同步安装副本。」 |
| 6 | `README_EN.md` | P-10：对应英文段改为版本无关现在时：「The installed copy is at `/Users/bigo/.agents/skills/clear-mind/` and stays in sync with `clear-mind-skill/`; `diff -qr` verifies parity. Future source changes still require an explicit installed-copy sync.」 |

成功条件：8 项批准变更（P-01,02,03,04,06,07,08,09,10；P-06 由执行 P-01..P-04 兑现）+ P-11 新行全部落地；未触碰任何其他文件内容；语义契约 6 项保持完整。

**Anti-goal:** 不改动语义契约（direct/decision、两轴、四标签、evidence_mode、持久化阈值本体、Handoff 边界——P-07/P-08 只把重述句改成指向 owner，owner 文本不动）；不增删运行时文件（四文件表面不变）；不修改 `archive/**`、`.enloom/**`（本 packet 产物目录除外）、`/Users/bigo/.agents/skills/**`（安装副本是 T005 的事）；不做 O-1（README 阈值重述保留）；不建 Drydock 行；不自行扩大变更范围（发现额外问题时在 report 提出，不擅自改）。

## 2. Inputs/State

- 批准依据：`.enloom/2026-08-07-clear-mind-prompt-ssoT/decisions.md` D001；审计提案 `runs/T001-constraint-audit/output.md` §8（P-01..P-10 原文）。
- 当前文件状态：上述 6 个文件的当前内容（git 工作树）。
- 事实：3 个 run 已 fold（`.enloom/archive/2026-07-01-clear-mind-fixes/` 等，每个根下有 `project_state.md`）；契约词汇：Contract v2 lifecycle 合法值无 `archived`，`docked`=closed。

## 3. Boundary

- 允许工具：Read / Edit / Write / Bash（只读与 diff 类命令）。
- 可写路径：上表 6 个文件 + `runs/T002-proposal-implementation/output.md` + `runs/T002-proposal-implementation/report.md`。
- 禁止路径：`.enloom/**`（除本 packet 的 runs 目录）、`archive/**`、`/Users/bigo/.agents/skills/**`、`.playbook/**`、`clear-mind-skill/references/templates/decision.md`、`clear-mind-skill/references/honest-limitations.md`（本次无变更）。
- `review-result.md` 是 control 所有物，禁止写入。

## 4. Deliverable

- 6 个文件按上表落地变更。
- `runs/T002-proposal-implementation/output.md` — 变更清单（逐文件逐处：before → after 摘录）。
- `runs/T002-proposal-implementation/report.md` — Evidence Contract 四要素 + 三盲区声明。

## 5. Acceptance/Checks（audited：required_check_spec）

| check_id | 检查 | on_fail |
|---|---|---|
| R1 | 8 项批准变更全部落地：P-01..P-04 三行指针+updated_at、P-07 替换句、P-08 替换句、P-09/P-10 版本无关句 | FAIL |
| R2 | P-11 新 Fleet 行存在且字段齐全（12 列） | FAIL |
| R3 | 语义契约 6 项仍在：`direct`/`decision`、`worth_doing`、`do_now`、四标签、`evidence_mode`、阈值四条件（SKILL.md §Evidence and Persistence 本体）、Handoff 边界句 | FAIL |
| R4 | 变更范围闭合：`git diff --stat` 只含 6 个文件；无其他文件改动 | FAIL |
| R5 | 引用完整性：SKILL.md 新句锚点 `references/trigger-contract.md#evidence-mode` 存在（trigger-contract.md §Evidence Mode 标题）；PLAYBOOK 新 run_dir/state_source 路径存在（ls 验证） | FAIL |

countable claims：变更文件数（=6）、P 项落地数（=8）、新增行数（PLAYBOOK +1 行 Fleet）、`git diff --stat` 各文件 +/- 行数。

## 6. Return

- `done` / `blocked` / `failed`；浓缩结果、路径、风险、下一步交接。
- 完成时在 report 的 Evidence 中给出 R1–R5 逐项证据（grep 输出 / diff 输出 / ls 输出）。
