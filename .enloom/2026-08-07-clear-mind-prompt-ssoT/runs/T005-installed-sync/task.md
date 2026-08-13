# Task Packet: T005-installed-sync

- mode: `recorded`
- role: `installer`（packet-only 角色，显式记录——无 prompt asset，本 packet 自足）
- dispatch preflight: 独立 sub-agent = yes（C12，phase plan P1 已记录）

## 1. Goal

**Positive objective:** 把已验收的源包四文件同步到安装副本，恢复并验证源/安装 parity。源（只读）：`clear-mind-skill/` 下四文件；目标：`/Users/bigo/.agents/skills/clear-mind/` 下对应四文件。

同步清单（4 个文件，均为 cp 覆盖）：

| 源 | 目标 |
|---|---|
| `clear-mind-skill/SKILL.md` | `/Users/bigo/.agents/skills/clear-mind/SKILL.md` |
| `clear-mind-skill/references/trigger-contract.md` | `/Users/bigo/.agents/skills/clear-mind/references/trigger-contract.md` |
| `clear-mind-skill/references/honest-limitations.md` | `/Users/bigo/.agents/skills/clear-mind/references/honest-limitations.md` |
| `clear-mind-skill/references/templates/decision.md` | `/Users/bigo/.agents/skills/clear-mind/references/templates/decision.md` |

成功条件：`diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind` 退出码 0 且零输出（parity）；安装副本无多余/遗留文件。

**Anti-goal:** 不修改源文件与任何其他文件；不删除安装副本中存在的额外文件之外的任何文件（若发现额外文件，先列清单，不擅自删——超出 packet 范围）；不触碰 README/README_EN/PLAYBOOK/.enloom/archive；不改 `review-result.md`。

## 2. Inputs/State

- 源四文件（T002 已验收版本；SKILL.md 与 trigger-contract.md 有 P-07/P-08 变更，honest-limitations.md 与 decision.md 未变）。
- 安装副本现状：与源 parity（收敛项目 P3/P4 后一致；本次同步前仅两文件有差异）。
- 工作目录：`/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind`。

## 3. Boundary

- 允许工具：cp / diff / ls / grep / find（只对安装副本写）。
- 可写路径：上表 4 个目标文件 + `runs/T005-installed-sync/output.md` + `runs/T005-installed-sync/report.md`。
- 禁止路径：`clear-mind-skill/**`（源只读）、README/README_EN/PLAYBOOK、`.enloom/**`（本 run 除外）、`archive/**`、其他任何文件。

## 4. Deliverable

- 4 个安装副本文件（同步后）。
- `runs/T005-installed-sync/output.md` — 同步前后对照（cp 清单 + diff 结果）。
- `runs/T005-installed-sync/report.md` — Evidence Contract 四要素。

## 5. Acceptance/Checks

- R1: `diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind` 退出码 0、零输出。
- R2: 安装副本树仅含四运行时文件（`find /Users/bigo/.agents/skills/clear-mind -type f` 恰好 4 个；若有多余文件，列出并留待 control 决策，本任务不删）。
- R3: 新内容已同步——installed SKILL.md 含 `Evidence depth is selected via`；installed trigger-contract.md 含 `persistence threshold in SKILL.md`。
- R4: 同步前后源文件零改动（`git status --short -- clear-mind-skill/` 无新增条目——T002 的 2 个源文件改动是已接受的基线，不是本任务引入）。
- R5（countable claims）: 同步文件数（=4）、diff -qr 退出码、installed 文件总数（=4）。

## 6. Return

- `done` / `blocked` / `failed`；浓缩结果、风险、下一步交接。
