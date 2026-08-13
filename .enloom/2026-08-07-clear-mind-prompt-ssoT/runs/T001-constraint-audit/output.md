# T001-constraint-audit — output.md（约束清单 + 分类 + 提案）

- 审计对象：7 文件（全部只读）
- 工作目录：`/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind`
- 证据方法：逐文件逐条审读 + `git log --oneline`（版本历史佐证）+ `ls` 目录结构佐证（fold 事实）
- 分类：`current` / `outdated` / `redundant` / `drift`
- 语义契约 6 项（Anti Goal）在本审计中保持完整，提案不触碰（R4 确认见 §6）

---

## 0. 佐证事实（非审计对象，仅作 outdated 判定依据）

| # | 事实 | 证据 |
|---|---|---|
| F1 | 3 个 closed enloom 项目已 fold 到 `.enloom/archive/`（2026-08-07，packet 给定事实） | `ls .enloom/` = `2026-08-07-clear-mind-prompt-ssoT / archive / task_board.md`；`ls .enloom/archive/` = `2026-07-01-clear-mind-fixes / 2026-07-10-clear-mind-doc-focus / 2026-07-31-clear-mind-convergence` |
| F2 | fold 后每个 archived run 保持 `project_state.md` 在 run 根下 | `ls .enloom/archive/<run>/` 三个目录均含 `project_state.md` |
| F3 | 顶层 run 目录已在工作树删除（fold 为未提交的工作树变更） | `git status --short`：104 条 ` D`（顶层路径），`?? .enloom/archive/`（未跟踪），另有 ` M .enloom/task_board.md`、`?? .enloom/2026-08-07-clear-mind-prompt-ssoT/` |
| F4 | PLAYBOOK.md 自 Playbook Contract v2 迁移（47303c9）与注册 2 run（a783b88）后，最近一次提交为 4f0d570（证据模式）；fold 之后无 PLAYBOOK 提交 | `git log --oneline -- PLAYBOOK.md`（4 commits，最新 4f0d570） |
| F5 | `clear-mind-skill/references/` 三个引用文件与 `templates/decision.md` 均存在 | `ls clear-mind-skill/references/` + `ls .../templates/` |
| F6 | 收敛项目完成四文件表面 + P4 证据模式 + 源/安装 parity（2026-07-31，packet 给定事实） | packet §2 + PLAYBOOK 收敛行 summary |

---

## 1. `clear-mind-skill/SKILL.md`（声明为可执行 SSOT：README.md:82 / README_EN.md:87）

| ID | 位置 | 内容（摘要） | 分类 | 说明 |
|---|---|---|---|---|
| S-01 | frontmatter（L2-3） | `name: clear-mind`；description：何时用/何时不用 | current | 与 trigger-contract direct/decision 信号一致 |
| S-02 | L8 | 决策压缩器定位；非默认需求分析管线/执行工作流 | current | 契约 1、6 一致 |
| S-03 | L10-16 | First Move：先跑 trigger check；direct → 正常完成、无卡无文件；decision → 只查会改变建议的证据 → 一张卡 | current | 契约 1 |
| S-04 | L18-25 | Facts / Assumptions / Preferences / Recommendation 四标签 | current | 契约 3 |
| S-05 | L27-34 | `worth_doing=yes\|conditional\|no` + `do_now=now\|later\|no` 两轴；`worth_doing=no` 需 reframe/学习步；`do_now=later` 需可观察 revisit 条件 | current | 契约 2 |
| S-06 | L38 首句 | 「Gather deeper evidence only when an unknown could reverse the recommendation or failure cost is high.」 | **redundant**（弱） | 与同文件 L14「inspect only evidence that could change the recommendation or whose failure cost is material」及 trigger-contract.md §Evidence Mode（L26-28）双写同一「仅查决定性证据」规则；且措辞先于 P4 机制术语（evidence_mode）。→ P-08 |
| S-07 | L40-47 | 持久化阈值四条件（跨 session / 代价高难回滚 / 多 owner / 证据争议）；否则不写文件；持久记录含来源定位、开放假设、revisit 条件、handoff 状态 | current | 契约 5 的规范 owner；模板/trigger-contract 均引用此处 |
| S-08 | L49-51 | Handoff 边界：只建议 Enloom；从不调用、不派发、不建 `.enloom/**`、不自动开始执行 | current | 契约 6 |
| S-09 | L53-57 | Live Reference Map 三链接 | current | 目标文件存在（F5） |
| S-10 | L59-61 | History 指向 archive/history；provenance 非当前指令 | current | — |

小计：10 条，1 提案。

---

## 2. `clear-mind-skill/references/trigger-contract.md`

| ID | 位置 | 内容（摘要） | 分类 | 说明 |
|---|---|---|---|---|
| T-01 | L3 | 两路由 `direct`/`decision`；不为模糊请求建独立生命周期 | current | 契约 1 |
| T-02 | L5-7 | direct 定义与信号清单 | current | — |
| T-03 | L9-20 | decision 定义；至多一个路由问题；不作仪式 | current | — |
| T-04 | L22-30 | Evidence Mode：`none\|repository\|external`，缺省 `none`；只服务一张卡，不建探索生命周期 | current | 契约 4 的规范 owner |
| T-05 | L32-37 | decision Route 步骤 1-4（正/负目标、仅查允许证据、现实选项、一张内联卡） | current | — |
| T-06 | L38 | Route 步骤 5：持久化阈值四条件 | **redundant**（弱） | 与 SKILL.md L40-45（S-07，规范 owner）双写同一阈值；SKILL.md 是可执行 SSOT。→ P-07 |
| T-07 | L42-44 | Boundary With Execution：只建议 Enloom，不调用、不建状态 | current | 契约 6 |

小计：7 条，1 提案。

---

## 3. `clear-mind-skill/references/honest-limitations.md`

| ID | 位置 | 内容（摘要） | 分类 | 说明 |
|---|---|---|---|---|
| H-01 | §1 L5-7 | 决策卡不是独立复核；高影响决策应外部复核 | current | — |
| H-02 | §2 L9-11 | 证据受检范围约束；缺席/过时来源可反转结论；Facts 需 locator；无据主张保持 Assumption + 反转条件 | current | 与 P4「Not checked」机制一致 |
| H-03 | §3 L13-15 | 偏好不可证明；多 owner 分歧需持久记录 + 人工裁决 | current | 契约 3、5 一致 |
| H-04 | §4 L17-19 | 持久记录不保证被消费；handoff 字段只记录推荐 | current | — |
| H-05 | §5 L21-23 | Clear-Mind 不验证执行；决策质量与执行质量分离 | current | 契约 6 一致 |

小计：5 条，0 提案。

---

## 4. `clear-mind-skill/references/templates/decision.md`

| ID | 位置 | 内容（摘要） | 分类 | 说明 |
|---|---|---|---|---|
| D-01 | L3 | 内联默认；仅阈值满足时持久化为唯一文件 | current | 契约 5 一致 |
| D-02 | L5-16 | YAML：created / question / positive_target / negative_target / worth_doing / do_now / handoff / evidence_mode | current | 契约 2、4 全字段在 |
| D-03 | L18-32 | Facts（locator）/ Assumptions（反转条件）/ Not Checked（模式排除、来源不可用、冲突）/ Preferences | current | 契约 3 + P4 Not checked |
| D-04 | L34-38 | Key Conflict 与 Realistic Options 表格 | current | — |
| D-05 | L40-42 | Recommendation：服务正目标、不违反负目标 | current | — |
| D-06 | L44-46 | Next Step：最小安全承诺；`do_now=later` 含可观察 revisit 条件 | current | 契约 2 |
| D-07 | L48-52 | Reframe or Learning Step：`worth_doing=no` 必填 | current | 契约 2 |
| D-08 | L54-61 | Durable Record Additions：Sources / Open assumptions / Revisit when / Persistence trigger 四值 | current | 契约 5 词汇一致 |

小计：8 条，0 提案。

---

## 5. `README.md`

| ID | 位置 | 内容（摘要） | 分类 | 说明 |
|---|---|---|---|---|
| R-01 | L3 | 中文 tagline：可选决策压缩 skill | current | — |
| R-02 | L5 | 非硬性门槛、不自动启动执行流程 | current | 契约 6 一致 |
| R-03 | L7-19 | 当前流程两路由 + 两轴 + `worth_doing=no`/`do_now=later` 规则 | current | 契约 1、2 |
| R-04 | L21-23 | `evidence_mode=none\|repository\|external`，缺省 none，只服务一张卡 | current | 契约 4 |
| R-05 | L25-64 | 三个可复制提示词块（none / repository / external） | current | 与 trigger-contract §Evidence Mode 语义一致 |
| R-06 | L66-76 | 产物：默认内联卡；四条件阈值；模板同一卡服务内联与持久 | current | 契约 5（用户层重述，见观察 O-1） |
| R-07 | L78-82 | 边界：只建议 Enloom，不调用、不建 `.enloom/**`、不派发；L82 声明 SKILL.md 为可执行 SSOT | current | 契约 6；SSOT 声明基准 |
| R-08 | L84-90 | 项目布局表（clear-mind-skill / archive/history / .enloom） | current | — |
| R-09 | L92 | 「已安装副本位于 `/Users/bigo/.agents/skills/clear-mind/`，已在 P3 与 `clear-mind-skill/` 同步；`diff -qr` 验证两者一致。后续源包变更仍需显式同步安装副本。」 | **outdated**（弱） | 「P3」是已归档项目内部阶段号（收敛项目完成于 P4，含 parity 复核，F6）；用户文档引用内部阶段号不可解析。→ P-09 |

小计：9 条，1 提案。

---

## 6. `README_EN.md`（README.md 的英文镜像，成对设计，非冗余）

| ID | 位置 | 内容（摘要） | 分类 | 说明 |
|---|---|---|---|---|
| E-01 | L3-5 | EN tagline + 定位 | current | — |
| E-02 | L7-19 | Current flow 两路由 + 两轴 + 负向/延后规则 | current | 契约 1、2 |
| E-03 | L21-23 | evidence_mode 三值、缺省 none、单卡 | current | 契约 4 |
| E-04 | L25-69 | 三个可复制提示词块 | current | 与 R-05 镜像 |
| E-05 | L71-81 | Artifacts：内联默认 + 四条件阈值 + 模板 | current | 契约 5（用户层重述，见 O-1） |
| E-06 | L83-87 | Boundary + 「For the executable source of truth, see SKILL.md」 | current | 契约 6；SSOT 声明基准 |
| E-07 | L89-95 | Project layout 表 | current | — |
| E-08 | L97 | 「The installed copy is at `/Users/bigo/.agents/skills/clear-mind/` and was synchronized with `clear-mind-skill/` in P3; `diff -qr` verifies parity. Future source changes still require an explicit installed-copy sync.」 | **outdated**（弱） | 同 R-09：「in P3」为内部阶段号。→ P-10 |

小计：9 条，1 提案。

---

## 7. `PLAYBOOK.md`

| ID | 位置 | 内容（摘要） | 分类 | 说明 |
|---|---|---|---|---|
| P-01 | L2 | frontmatter `playbook_contract: 2` | current | — |
| P-02 | L9-11 | Contract note：字段定义/生命周期值/Drydock Index schema 归 Playbook Contract v2 + workspace-playbook 词汇表 | current | — |
| P-03 | L13-19 | Source Priority 规则 1-4（Product SSOT 拥有产品事实 / state_source 拥有 run 详情 / handoff 拥有关系与闭环 / 本文件只拥有身份、生命周期摘要、指针） | current（内容本身） | 与 README:82 的 SSOT 声明不冲突（同一文件） |
| P-04 | L20 | 「If this file conflicts with a source, repair this file.」 | **drift** | 文件声明自修复契约，但 Fleet 行指针已与事实冲突（F1/F2/F3）而未修复。→ P-06（执行 P-01..P-05 即修复本文件） |
| P-05 | L22-24 | 新 run 规则：同一变更中创建本地权威源 + 写行；不为计划中的源加行 | current | — |
| P-06 | L30 行 clear-mind-fixes | `run_dir: .enloom/2026-07-01-clear-mind-fixes`；`state_source: .enloom/2026-07-01-clear-mind-fixes/project_state.md`；lifecycle `docked`；updated_at 2026-07-01 | **outdated** | 路径已 fold 到 `.enloom/archive/2026-07-01-clear-mind-fixes/`（F1/F2），顶层路径已删除（F3）；违反 Source Priority 规则 2。→ P-01 |
| P-07 | L31 行 clear-mind-doc-focus | 同上，`2026-07-10-clear-mind-doc-focus` | **outdated** | 同上。→ P-02 |
| P-08 | L32 行 clear-mind-convergence | 同上，`2026-07-31-clear-mind-convergence`；summary 含「optional Enloom reader migration remains separate」 | **outdated** | 同上。→ P-03 |
| P-09 | L30-32 三行 lifecycle/updated_at | 三行均为 lifecycle `docked`、updated_at=创建日 | **outdated** | fold 后（2026-08-07）无任何行更新（F4 佐证：无 post-fold 提交）；lifecycle 未反映归档状态。→ P-04 |
| P-10 | L34-37 Drydock Index | 表头存在但**零行** | **outdated** | 3 个 run 已于 2026-08-07 fold（F1），Drydock Index 无任何 archived 记录。→ P-05 |

小计：10 条，7 提案。

---

## 8. 提案 diff 条目（outdated=7 / redundant=2 / drift=1，共 10 条）

```
[P-01] PLAYBOOK.md:30 — outdated — clear-mind-fixes 行 run_dir/state_source 指向已删除的顶层路径 — 引用更新：run_dir 改为 `.enloom/archive/2026-07-01-clear-mind-fixes`，state_source 改为 `.enloom/archive/2026-07-01-clear-mind-fixes/project_state.md`（F2 已验证该路径存在） — 3 个 closed run 已于 2026-08-07 fold 到 `.enloom/archive/`，顶层目录已删除（F1/F3）
[P-02] PLAYBOOK.md:31 — outdated — clear-mind-doc-focus 行同样指向已删除路径 — 引用更新：run_dir → `.enloom/archive/2026-07-10-clear-mind-doc-focus`，state_source → `.enloom/archive/2026-07-10-clear-mind-doc-focus/project_state.md` — 同 P-01
[P-03] PLAYBOOK.md:32 — outdated — clear-mind-convergence 行同样指向已删除路径 — 引用更新：run_dir → `.enloom/archive/2026-07-31-clear-mind-convergence`，state_source → `.enloom/archive/2026-07-31-clear-mind-convergence/project_state.md` — 同 P-01
[P-04] PLAYBOOK.md:30-32 — outdated — 三行 lifecycle 仍为 `docked`、updated_at 未反映 08-07 归档 — 措辞/取值更新：lifecycle 改为 `archived`（取值以 workspace-playbook skill 词汇表为准，若词汇表无 `archived` 则沿用 fold 约定值并在 Drydock 记录，control 需先核验词汇表），updated_at 改为 2026-08-07 — 已 fold 的 run 不应继续标为 docked 活动态（F1/F4）
[P-05] PLAYBOOK.md:34-37 — outdated — Drydock Index 零行，3 次归档无记录 — 新增 3 行：work_id=clear-mind-fixes / clear-mind-doc-focus / clear-mind-convergence，archived_at=2026-08-07，record=`.enloom/archive/<run>/project_state.md`（或 fold 记录路径），summary 复用现 Fleet 行 summary — 该表即归档登记处（表头 schema 已存在），fold 事实（F1）
[P-06] PLAYBOOK.md:20 — drift — 「If this file conflicts with a source, repair this file」未被执行，Fleet 行与事实冲突 — 执行 P-01..P-05（即按本文件自声明契约修复本文件）— 自修复条款是文件自己的规范；当前状态违反 Source Priority 规则 2（state_source 必须拥有其 run 的详情状态）
[P-07] trigger-contract.md:38 — redundant — Route 步骤 5 重写 SKILL.md L40-45 的持久化阈值 — 措辞简化：替换为「Persist one `decision.md` only if the persistence threshold in SKILL.md §Evidence and Persistence is met (cross-session / costly-or-irreversible / multi-owner / evidence-dispute).」— 单一 owner = SKILL.md（可执行 SSOT，README:82 声明）；阈值规则双写需收敛
[P-08] SKILL.md:38 首句 — redundant — 「Gather deeper evidence only when …」与同文件 L14 及 trigger-contract.md §Evidence Mode 双写同一「仅查决定性证据」规则，且措辞先于 P4 术语 — 措辞简化：替换为「Evidence depth is selected via `evidence_mode` (`none` default | `repository` | `external`) — see trigger-contract.md §Evidence Mode.」— 证据范围规则的单一 owner = trigger-contract.md §Evidence Mode；同时补上 SKILL.md（声明 SSOT）对 P4 机制（语义契约第 4 项）的零提及缺口（见 O-2）
[P-09] README.md:92 — outdated — 「已在 P3 与 clear-mind-skill/ 同步」引用已归档项目的内部阶段号 — 措辞简化：改为「已安装副本位于 `/Users/bigo/.agents/skills/clear-mind/`，已于 2026-07-31 收敛项目完成时与 `clear-mind-skill/` 同步，`diff -qr` 验证两者一致；后续源包变更仍需显式同步安装副本。」— 「P3」对用户不可解析，且收敛项目完成于 P4（含源/安装 parity 复核，F6）；日期表述自洽且可验证
[P-10] README_EN.md:97 — outdated — 「was synchronized with clear-mind-skill/ in P3」同 R-09 — 措辞简化：改为「The installed copy is at `/Users/bigo/.agents/skills/clear-mind/` and was synchronized with `clear-mind-skill/` when the 2026-07-31 convergence project completed; `diff -qr` verifies parity. Future source changes still require an explicit installed-copy sync.」— 同 P-09（中英成对修改，保持镜像一致）
```

---

## 9. 观察项（非提案，仅供 control 知情；不计入提案数）

- O-1：README.md:68 / README_EN.md:73 重述四条件持久化阈值（SKILL.md L40-45）。判定为**用户层有意的分层重述**（README:82 自声明 SKILL.md 为 SSOT，用户文档需自足），不按 redundant 处理。若项目追求严格单写，可改为「阈值见 SKILL.md §Evidence and Persistence」——此为可选，control 决定，未提为正式提案。
- O-2：SKILL.md（可执行 SSOT）全文零提及 `evidence_mode`（语义契约第 4 项）；机制仅经 First Move 步骤 1 → trigger-contract.md 可达。P-08 的替换句顺带闭合此缺口；若 control 否决 P-08，此缺口仍在。
- O-3：P-04 依赖 workspace-playbook skill 词汇表的生命周期取值（如 `archived` 是否存在）。词汇表位于 `/Users/bigo/.agents/skills/**`，超出本审计边界（Anti Goal），control 执行前需核验。
- O-4：fold 目前是**未提交的工作树变更**（F3：104 条删除 + `?? .enloom/archive/`）。PLAYBOOK 修复应与 fold 的提交/检查点动作协调（提交顺序、drydock 记录与 git 历史一致）。
- O-5：README.md 与 README_EN.md 为成对双语镜像（9b91e01 起），属设计而非冗余定义中的「双写同一规则」，未分类为 redundant；P-09/P-10 必须成对落地以保持镜像。
- O-6：git log 佐证（F4）：PLAYBOOK 最近一次相关提交 4f0d570（feat: add explicit evidence modes），之后无 post-fold 提交——与 P-01..P-05 的 outdated 判定一致。

---

## 10. 语义契约保留确认（R4）

| # | 契约项 | 保留位置（现状） | 提案影响 |
|---|---|---|---|
| 1 | `direct\|decision` 两路由 | SKILL.md S-03、trigger-contract T-01/02/03、README R-03/E-02 | 无提案触碰 |
| 2 | `worth_doing=yes\|conditional\|no` × `do_now=now\|later\|no` 两轴 | SKILL.md S-05、模板 D-02/06/07、README R-03/E-02 | 无提案触碰 |
| 3 | Facts / Assumptions / Preferences / Recommendation 四标签 | SKILL.md S-04、模板 D-03/05、README R-03 | 无提案触碰 |
| 4 | `evidence_mode=none\|repository\|external`（缺省 none） | trigger-contract T-04（owner）、模板 D-02、README R-04/E-03 | P-08 仅给 SKILL.md 增加指向性提及，owner 文本不动 |
| 5 | 持久化阈值四条件 | SKILL.md S-07（owner）、模板 D-01/08 | P-07 只把 trigger-contract 步骤 5 改为指向 SKILL.md，阈值本体不动 |
| 6 | Handoff 边界（只建议、不调用、不建 `.enloom/**`、不自动执行） | SKILL.md S-08、trigger-contract T-07、README R-07/E-06、honest-limitations H-05 | 无提案触碰 |

---

## 11. 统计（R5）

- 审计文件数：**7**（SKILL.md / trigger-contract.md / honest-limitations.md / templates/decision.md / README.md / README_EN.md / PLAYBOOK.md）
- 分类条目总数：**58**（SKILL.md 10 / trigger-contract 7 / honest-limitations 5 / template 8 / README 9 / README_EN 9 / PLAYBOOK 10）
- 提案条数：**10** = outdated **7**（P-01, P-02, P-03, P-04, P-05, P-09, P-10）+ redundant **2**（P-07, P-08）+ drift **1**（P-06）
- 观察项（不计入）：6（O-1..O-6）
