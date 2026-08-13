# T005-installed-sync — output.md（同步前后对照）

- 角色：installer（packet-only，无 prompt asset）
- 源（只读）：`clear-mind-skill/` 四文件（T002 已验收版本）
- 目标：`/Users/bigo/.agents/skills/clear-mind/` 对应四文件
- 工作目录：`/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind`

---

## 1. 同步前状态（pre-sync）

| 项 | 结果 |
|---|---|
| 源文件数 | 4（SKILL.md / references/trigger-contract.md / references/honest-limitations.md / references/templates/decision.md） |
| 安装副本文件数 | 4（`find /Users/bigo/.agents/skills/clear-mind -type f` = 4） |
| 安装副本多余文件 | 无（R2 前置确认） |
| 差异文件数 | 2 — `diff -qr` 仅报 SKILL.md 与 references/trigger-contract.md 不同（exit 1），与 packet §2 预期一致（P-07/P-08 变更的正是这两文件；honest-limitations.md 与 decision.md 未变） |

## 2. cp 清单（4 个文件，均覆盖写目标）

| # | 源 → 目标 | 结果 |
|---|---|---|
| 1 | `clear-mind-skill/SKILL.md` → `/Users/bigo/.agents/skills/clear-mind/SKILL.md` | CP-OK |
| 2 | `clear-mind-skill/references/trigger-contract.md` → `/Users/bigo/.agents/skills/clear-mind/references/trigger-contract.md` | CP-OK |
| 3 | `clear-mind-skill/references/honest-limitations.md` → `/Users/bigo/.agents/skills/clear-mind/references/honest-limitations.md` | CP-OK |
| 4 | `clear-mind-skill/references/templates/decision.md` → `/Users/bigo/.agents/skills/clear-mind/references/templates/decision.md` | CP-OK |

## 3. 同步后状态（post-sync）

| check | 命令 | 结果 |
|---|---|---|
| R1 parity | `diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind` | **exit 0，零输出** |
| R2 安装副本文件数 | `find /Users/bigo/.agents/skills/clear-mind -type f \| wc -l` | 4（恰为四运行时文件，无多余） |
| R3a 新内容 | `grep -c "Evidence depth is selected via" /Users/bigo/.agents/skills/clear-mind/SKILL.md` | 1 |
| R3b 新内容 | `grep -c "persistence threshold in SKILL.md" /Users/bigo/.agents/skills/clear-mind/references/trigger-contract.md` | 1 |
| R4 源零改动 | `git status --short -- clear-mind-skill/` | 仅 ` M SKILL.md` + ` M references/trigger-contract.md`（T002 已接受基线，非本任务引入；无新增条目） |

## 4. 结论

parity 恢复：`diff -qr` 退出码 0、零输出；安装副本树恰 4 文件；R3 两处新内容标记均已落地。无遗留风险项。
