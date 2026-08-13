# T002-proposal-implementation — output.md（变更清单）

- 任务：按 D001（Gate 1 批准，含修正）落地 P-01..P-04、P-07..P-10、P-11；P-05/O-1 不执行
- 工作目录：`/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind`
- 变更文件数：6 个文件行（5 个唯一文件，PLAYBOOK.md 计 2 行）；P 项落地数：8；新增行数：PLAYBOOK +1 行 Fleet

---

## 1. `PLAYBOOK.md`（P-01..P-04 + P-11）

### P-01 — clear-mind-fixes 行指针更新（L30）

- before：`| clear-mind-fixes | enloom | `.enloom` | `.enloom/2026-07-01-clear-mind-fixes` | docked | … | `.enloom/2026-07-01-clear-mind-fixes/project_state.md` | — | 2026-07-01 | 2026-07-01 | v0.5 |`
- after：`| clear-mind-fixes | enloom | `.enloom` | `.enloom/archive/2026-07-01-clear-mind-fixes` | docked | … | `.enloom/archive/2026-07-01-clear-mind-fixes/project_state.md` | — | 2026-07-01 | 2026-08-07 | v0.5 |`
- 变更点：run_dir → `.enloom/archive/…`；state_source → `.enloom/archive/…/project_state.md`；updated_at → 2026-08-07；lifecycle `docked` 保持

### P-02 — clear-mind-doc-focus 行指针更新（L31）

- before：`… | `.enloom/2026-07-10-clear-mind-doc-focus` | docked | … | `.enloom/2026-07-10-clear-mind-doc-focus/project_state.md` | — | 2026-07-10 | 2026-07-10 | v0.5 |`
- after：`… | `.enloom/archive/2026-07-10-clear-mind-doc-focus` | docked | … | `.enloom/archive/2026-07-10-clear-mind-doc-focus/project_state.md` | — | 2026-07-10 | 2026-08-07 | v0.5 |`
- 变更点：run_dir / state_source → archive 路径；updated_at → 2026-08-07；lifecycle `docked` 保持

### P-03 — clear-mind-convergence 行指针更新（L32）

- before：`… | `.enloom/2026-07-31-clear-mind-convergence` | docked | … | `.enloom/2026-07-31-clear-mind-convergence/project_state.md` | — | 2026-07-31 | 2026-07-31 | v0.5 |`
- after：`… | `.enloom/archive/2026-07-31-clear-mind-convergence` | docked | … | `.enloom/archive/2026-07-31-clear-mind-convergence/project_state.md` | — | 2026-07-31 | 2026-08-07 | v0.5 |`
- 变更点：run_dir / state_source → archive 路径；updated_at → 2026-08-07；lifecycle `docked` 保持

### P-04 — 三行 updated_at（P-01..P-03 内联兑现）

- 三行 updated_at 均由原创建日（2026-07-01 / 2026-07-10 / 2026-07-31）改为 `2026-08-07`（fold 日）；lifecycle 保持 `docked` 不动（D001：Contract v2 无 `archived`，docked=closed）

### P-11 — 新增当前 run 的 Fleet 行（L33，12 列齐全）

- 新增：`| clear-mind-prompt-ssoT | enloom | `.enloom` | `.enloom/2026-08-07-clear-mind-prompt-ssoT` | underway | P1 | 清理过时约束、简化 prompt、对齐 SSOT | `.enloom/2026-08-07-clear-mind-prompt-ssoT/project_state.md` | — | 2026-08-07 | 2026-08-07 | v0.5 |`
- 依据：PLAYBOOK L22-24 新 run 规则（同一变更中创建本地权威源 + 写行）；state_source 目标已存在（`.enloom/2026-08-07-clear-mind-prompt-ssoT/project_state.md`）

### 不执行项

- P-05（Drydock Index 加 3 行）：不执行 — D001 明确「P-05 不执行：Drydock Index 需要前台用户请求 + 不可变快照」；Drydock Index 保持零行

---

## 2. `clear-mind-skill/references/trigger-contract.md`（P-07）

- 位置：`## decision` Route 步骤 5（L38）
- before：`5. Persist one \`decision.md\` only if the cross-session, costly/irreversible, multi-owner, or evidence-dispute threshold is met.`
- after：`5. Persist one \`decision.md\` only if the persistence threshold in SKILL.md §Evidence and Persistence is met (cross-session / costly-or-irreversible / multi-owner / evidence-dispute).`
- 语义：阈值本体仍由 SKILL.md §Evidence and Persistence 拥有（四条件未改），本处改为指向 owner

---

## 3. `clear-mind-skill/SKILL.md`（P-08）

- 位置：§Evidence and Persistence 首句（L38）
- before：`Default output is an inline card in the conversation. Gather deeper evidence only when an unknown could reverse the recommendation or failure cost is high.`
- after：`Default output is an inline card in the conversation. Evidence depth is selected via \`evidence_mode\` (\`none\` default | \`repository\` | \`external\`) — see [trigger-contract.md §Evidence Mode](references/trigger-contract.md#evidence-mode).`
- 语义：证据深度规则指向 owner（trigger-contract.md §Evidence Mode）；顺带闭合 SKILL.md 对 `evidence_mode`（语义契约第 4 项）的零提及缺口（T001 O-2）

---

## 4. `README.md`（P-09）

- 位置：项目布局表后（L92）
- before：`已安装副本位于 \`/Users/bigo/.agents/skills/clear-mind/\`，已在 P3 与 \`clear-mind-skill/\` 同步；\`diff -qr\` 验证两者一致。后续源包变更仍需显式同步安装副本。`
- after：`已安装副本位于 \`/Users/bigo/.agents/skills/clear-mind/\`，与 \`clear-mind-skill/\` 保持同步；\`diff -qr\` 验证两者一致。后续源包变更仍需显式同步安装副本。`
- 变更点：删除内部阶段号「P3」，改为版本无关现在时（D001 修正：不用日期也不用阶段号）

---

## 5. `README_EN.md`（P-10）

- 位置：Project layout 表后（L97）
- before：`The installed copy is at \`/Users/bigo/.agents/skills/clear-mind/\` and was synchronized with \`clear-mind-skill/\` in P3; \`diff -qr\` verifies parity. Future source changes still require an explicit installed-copy sync.`
- after：`The installed copy is at \`/Users/bigo/.agents/skills/clear-mind/\` and stays in sync with \`clear-mind-skill/\`; \`diff -qr\` verifies parity. Future source changes still require an explicit installed-copy sync.`
- 变更点：同 P-09，删除「in P3」，版本无关现在时（与 README.md 成对镜像）

---

## 6. 未触碰文件（Anti Goal 确认）

- `clear-mind-skill/references/honest-limitations.md`、`clear-mind-skill/references/templates/decision.md`：无变更
- `archive/**`、`/Users/bigo/.agents/skills/**`（安装副本，T005 职责）、`.playbook/**`：无变更
- `.enloom/**`：仅本 packet 的 `runs/T002-proposal-implementation/` 产物（output.md / report.md）写入
- 语义契约 6 项（direct/decision、两轴、四标签、evidence_mode、阈值四条件、Handoff 边界）：全部保持完整（验证见 report.md R3）

---

## 7. 验证摘要

- R1（8 项批准变更落地）：PASS
- R2（P-11 行 12 列齐全）：PASS
- R3（语义契约 6 项仍在）：PASS
- R4（变更范围闭合，仅 5 个唯一文件）：PASS
- R5（引用完整性：锚点 + 路径存在）：PASS

`git diff --stat`（仅本任务 5 个唯一文件）：`5 files changed, 8 insertions(+), 7 deletions(-)`：
- PLAYBOOK.md：+4 / -3（3 行修改 + 1 行新增）
- README.md：+1 / -1
- README_EN.md：+1 / -1
- clear-mind-skill/SKILL.md：+1 / -1
- clear-mind-skill/references/trigger-contract.md：+1 / -1
