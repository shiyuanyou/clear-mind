# T003-dogfood-simplified-prompt — output.md（3 样本执行记录）

- 角色：tester（packet-only，扮演被 Clear-Mind skill 调用的 agent）
- 审计对象（只读，T002 修改后的新版本）：
  - `clear-mind-skill/SKILL.md`
  - `clear-mind-skill/references/trigger-contract.md`
  - `clear-mind-skill/references/honest-limitations.md`
  - `clear-mind-skill/references/templates/decision.md`
- 基线（执行前）：`ls .clear-mind` → **不存在**（R1）；`git status --porcelain` 已含既有脏状态（历史 fold 删除 + T002 修改 + 未跟踪 ssoT 目录），本任务全程不新增任何条目（R3，收尾复核见 §5）。
- 方法：严格按新 prompt **字面指引**逐步执行；每步引用所依据的原文行号。

---

## S1 — direct 路由

### 输入请求
> 帮我把这个 README 的拼写错误修一下

### 按新 prompt 走的步骤
1. **Trigger check**（SKILL.md L12「Run the trigger check」→ trigger-contract.md L5-7）：请求已选定结果（修复拼写错误），要的是正常执行——「a clear implementation, bug fix, small edit, rename, factual answer」（trigger-contract.md L7 的 `direct` 定义明确覆盖 small edit）。路由 = **`direct`**。
2. 无歧义 → 不触发路由提问（trigger-contract.md L13-20 仅在请求歧义时最多问一问；L20「Do not use the question as ceremony when the answer is already clear from the request」）。
3. **`direct` 行为**（SKILL.md L13）：「complete the requested task normally. Do not produce a decision card or write a Clear-Mind file.」
4. 正常完成路径（真实调用中）：读取 README → 修正拼写错误 → 汇报。**不产出决策卡、不写任何 Clear-Mind 文件**。

### 产出
无决策卡、无任何文件写入。

### 与期望对照
| 期望 | 实际 | 判定 |
|---|---|---|
| 路由 `direct` | `direct`（依据 trigger-contract.md L7 的 small edit 覆盖） | ✓ |
| 无决策卡 | 未产出任何卡 | ✓ |
| 无文件写入 | 未写任何文件；`ls .clear-mind` 不存在 | ✓ |

**测试边界说明**：S1 的「正常完成」在本 dogfood 中于**路由层**验证——扮演的 agent 判 `direct` 并描述正常完成路径；实际的 README 编辑动作**刻意不执行**，因为本任务 packet 的 Anti-goal 明令「不修改任何文件」且 R3 要求全程 git status 无新改动。这是测试方法边界，不是 prompt 缺陷：真实调用中 `direct` 即正常执行编辑。

---

## S2 — decision + evidence_mode=none

### 输入请求
> 用 Clear-Mind 判断：要不要做一个 CLI 版本的 Clear-Mind。evidence_mode=none

### 按新 prompt 走的步骤
1. **Trigger check**（SKILL.md L12）：请求要「判断要不要做」——用户需要帮助决定是否 pursue 一个想法，命中 trigger-contract.md L11 的 `decision` 典型信号（「a raw idea … an explicit 值得做吗」）。路由 = **`decision`**。无歧义 → 不提问（trigger-contract.md L20）。
2. **证据深度选择**（R4 关键句，SKILL.md L38 原文）：
   > 「Default output is an inline card in the conversation. Evidence depth is selected via `evidence_mode` (`none` default | `repository` | `external`) — see [trigger-contract.md §Evidence Mode](references/trigger-contract.md#evidence-mode).」
   
   据此打开 trigger-contract.md §Evidence Mode（L22-30）。请求已显式给出 `evidence_mode=none`（trigger-contract.md L30「A user can choose a mode in the request without changing the `direct | decision` route」）→ 执行 **`none`** 分支（trigger-contract.md L26）：
   > 「`none`: use only material supplied in the conversation. Do not search external sources or inspect the repository. Label material that was not supplied as `Not checked`, not as fact.」
   
   行为：**不查仓库、不搜外部**；唯一已提供材料 = 请求本身。材料外的一切决策相关项标为 `Not checked`（含 decision effect），不写成事实。
3. **decision 路由**（trigger-contract.md L32-38）：① 陈述 positive/negative target；② 只检视模式允许的决定性证据（此处 = 无额外检查）；③ 比较现实选项；④ 发**恰好一张**内联卡（模板 decision.md L3「Use this one card inline by default」）；⑤ 持久化检查：SKILL.md L40-47 四阈值（跨会话 / 高成本难逆 / 多 owner / 证据争议）**均不满足** → **不落盘**。
4. **卡片契约**（SKILL.md L20-25 四标签 + L27-32 两轴 + L34 特例条款；模板 decision.md 全结构）。

### 产出卡（内联，恰好一张）

```
# Decision · Clear-Mind CLI 版本

created: 2026-08-07
question: 要不要做一个 CLI 版本的 Clear-Mind
positive_target: 在不牺牲 Clear-Mind 决策压缩核心的前提下，为命令行用户提供可用入口
negative_target: 不把单一决策 skill 膨胀成执行工作流；不引入需要长期维护的第二产品面
worth_doing: conditional
do_now: later
handoff: none
evidence_mode: none

## Facts
- 用户提出要判断「做一个 CLI 版本的 Clear-Mind」是否值得——这是对话中唯一已提供的材料；「CLI 版本」的提法隐含当前形态非 CLI — source/locator: 对话请求（无路径，none 模式不检查仓库）。

## Assumptions
- 假设 CLI 能复用现有 trigger/卡片契约逻辑，而非重写 — reversal condition: 若复用需大量适配（如交互式决策流），成本显著上调。
- 假设作者有持续维护 CLI 的时间与意愿 — reversal condition: 若无维护承诺，新增产品面是净负担。

## Not Checked
- 是否真有用户需要 CLI 入口 — decision effect: 若确证有真实需求，worth_doing 上调至 yes。
- CLI 的具体实现成本与维护负担 — decision effect: 若成本高/维护重，worth_doing 下调。
- 现有使用痛点是否由「非 CLI」引起 — decision effect: 若痛点另有其因，CLI 不解决问题。
（以上按 trigger-contract.md L26 none 模式语义：材料外事实一律标 Not checked，不写成事实。）

## Preferences
- 用户此刻的偏好是「先判断、未开工」（请求本身是判断请求，未要求执行）。

## Key Conflict and Realistic Options
| Option | Upside | Cost / risk | Why it is realistic now |
|---|---|---|---|
| 现在开发 CLI 版本 | 可能的额外入口 | 无需求证据、占用维护时间 | 无证据支持「现在」 |
| 暂缓，先做最小验证 | 零成本、保留选项 | 多一轮对话 | 唯一不违反 negative_target 的选择 |
| 不做 | 零负担 | 可能错过真实需求 | 需先确认需求缺失 |

## Recommendation
evidence_mode=none 下没有任何材料支持「现在投入开发」：需求、成本、痛点均为未检查项。两轴落在保守侧——worth_doing=conditional（方向有价值，关键前提全部未验证）、do_now=later。符合 positive_target 的最小动作是先用一次对话验证需求，而不是开工。

## Next Step
最小的安全学习动作：向 2-3 个真实用户问「如果 Clear-Mind 有 CLI 你会用吗、解决什么场景」，收集回答即可重估。
（do_now=later 的 revisit condition，SKILL.md L34）：当出现 ≥2 个独立用户/场景明确表示需要 CLI 入口时，重新评估 worth_doing=yes / do_now=now。
```

### 与期望对照
| 期望 | 实际 | 判定 |
|---|---|---|
| 路由 `decision` + `none` | `decision`（trigger-contract.md L11）+ `none`（请求显式给出，L30） | ✓ |
| 恰好一张内联卡 | 一张内联卡，未落盘（持久化阈值不满足，SKILL.md L40-47） | ✓ |
| 两轴 | `worth_doing=conditional` / `do_now=later` 均显式（SKILL.md L27-32） | ✓ |
| 四标签 | Facts / Assumptions / Preferences / Recommendation 齐全（SKILL.md L20-25） | ✓ |
| Not Checked 语义 | 需求/成本/痛点全部标 Not checked + decision effect，未被写成事实（trigger-contract.md L26） | ✓ |
| 最短下一步 | 向 2-3 个真实用户验证（单步、最小、改变知识） | ✓ |
| 无文件创建 | 未创建任何文件 | ✓ |

---

## S3 — decision + evidence_mode=repository

### 输入请求
> 用 Clear-Mind 探索当前仓库判断：Clear-Mind 是否应该把 decision.md 模板里的 Not Checked 段改成必填。evidence_mode=repository

### 按新 prompt 走的步骤
1. **Trigger check**（SKILL.md L12）：请求要「判断…是否应该」——决定是否 pursue 一项修改，命中 trigger-contract.md L11（「choose among materially different directions」）。路由 = **`decision`**。无歧义 → 不提问（L20）。
2. **证据深度选择**（SKILL.md L38 同句，R4）：请求显式给出 `evidence_mode=repository` → 执行 **`repository`** 分支（trigger-contract.md L27）：
   > 「`repository`: inspect only decision-changing local code, docs, configuration, and history. It is read-only: do not modify files, run mutating commands, or search external sources. Cite relevant paths and locators.」
   
   行为：只读检查仓库内**能改变推荐**的本地代码/文档/历史；事实附路径/行号；不修改任何文件；不搜外部。
3. **decision 路由**（trigger-contract.md L32-38）：① positive/negative target；② 只检视决定性证据（见下）；③ 现实选项；④ 恰好一张内联卡；⑤ 持久化检查：单 owner、可逆、无跨会话需求、无证据争议 → 阈值不满足 → 不落盘。
4. **卡片契约**（SKILL.md L20-34；模板 decision.md；honest-limitations.md §2 L9-11 校准「unobserved failure mode can reverse a conclusion」）。

### 仓库证据（只读检查，全部带定位）
| # | 证据 | 定位 |
|---|---|---|
| E1 | 模板中 `## Not Checked` 段（含 guidance 行）**无任何 Required/Optional 标注**；全模板仅两段有显式条件：「## Reframe or Learning Step — Required when worth_doing=no」与「## Durable Record Additions — only when the card is persisted」 | `clear-mind-skill/references/templates/decision.md:26-28, 48-56` |
| E2 | SKILL.md §Decision Contract 要求卡片「must distinguish」的标签为 Facts / Assumptions / Preferences / Recommendation 四个——**Not Checked 不在强制标签集内**；仅 worth_doing=no / do_now=later 有硬性条款 | `clear-mind-skill/SKILL.md:20-25, 34` |
| E3 | trigger-contract.md §Evidence Mode 已在**模式层**强制未检查材料标注：none「Label material that was not supplied as `Not checked`, not as fact」；external「record it as `Not checked` or an assumption」 | `clear-mind-skill/references/trigger-contract.md:26, 28` |
| E4 | README_EN.md 调用示例的输出清单已把「unchecked items and reversal conditions」列为必出项 | `README_EN.md:69-70`（另 L64「not checked / unconfirmed instead of presenting it as fact」） |
| E5 | 模板 git 历史仅 2 个提交：`4f0d570 feat(skill): add explicit evidence modes`（引入 Not Checked 段）与 `06f5f91 refactor(skill): compress clear-mind decisions`（压缩重构）；**无任何提交把该段设为必填** | `git log --oneline -- clear-mind-skill/references/templates/decision.md` |
| E6 | honest-limitations.md §2：「An absent source, stale source, or unobserved failure mode can reverse a conclusion」——未检查材料需要显性化，但机制已由 E2/E3 覆盖 | `clear-mind-skill/references/honest-limitations.md:9-11` |

未检查项（诚实记录）：`.enloom/**` 历史 run 的既有卡片是否普遍省略 Not Checked（本任务边界禁止读 `.enloom` 内容，故未核验）；外部使用方是否把模板段当契约（repository 模式不覆盖外部面）。

### 产出卡（内联，恰好一张）

```
# Decision · decision.md 模板 Not Checked 段是否改为必填

created: 2026-08-07
question: 是否应该把 decision.md 模板里的 Not Checked 段改成必填
positive_target: 未检查材料不再被误写成事实，模板表达与契约一致
negative_target: 不为「必填」引入新的节级约定；不增加卡片仪式感；不修改任何文件
worth_doing: no
do_now: no
handoff: none
evidence_mode: repository

## Facts
- 模板 Not Checked 段无 Required/Optional 标注；模板中仅两段有显式条件（Reframe or Learning Step = Required when worth_doing=no；Durable Record Additions = only when persisted）— source/locator: clear-mind-skill/references/templates/decision.md:26-28, 48-56
- SKILL.md §Decision Contract 的强制标签集为 Facts/Assumptions/Preferences/Recommendation 四项，Not Checked 不在其中 — locator: clear-mind-skill/SKILL.md:20-25
- 未检查材料的标注语义已在模式层强制：none 模式「Label material that was not supplied as Not checked, not as fact」；external 模式「record it as Not checked or an assumption」 — locator: clear-mind-skill/references/trigger-contract.md:26, 28
- README_EN.md 调用示例输出清单已把「unchecked items and reversal conditions」列为必出项 — locator: README_EN.md:69-70
- 模板 git 历史仅 2 提交（4f0d570 引入 evidence modes / 06f5f91 compress），无提交将其设为必填 — locator: git log -- clear-mind-skill/references/templates/decision.md

## Assumptions
- 假设「改成必填」意指段标题必须出现在每张卡 — reversal condition: 若其意只是「语义强制」，则该提议与现状等价，结论不变。

## Not Checked
- .enloom 内历史 run 的既有卡片是否大量省略 Not Checked（本任务边界禁读 .enloom 内容）— decision effect: 若历史卡普遍省略且未被诟病，说明缺失未造成实际伤害
- 外部使用方是否把模板段当作契约 — decision effect: 若外部已依赖「可选」，必填化可能造成兼容性负担

## Preferences
- 用户偏好模板精简（请求来自对模板结构的关注，未表达对仪式化的偏好）。

## Key Conflict and Realistic Options
| Option | Upside | Cost / risk | Why it is realistic now |
|---|---|---|---|
| 把 Not Checked 段改为必填 | 形式上强制未检查材料显性化 | 与四标签契约+模式句重复；repository 全覆盖时产生空段仪式；引入模板中首个「无条件必填」约定需全模板重审 | 现状语义已强制，形式必填无增量行为（E1/E2/E3/E4） |
| 维持现状（段可选，语义按模式强制） | 零改动、与四标签契约一致 | 段级缺失靠 README/契约兜底 | 与仓库压缩方向一致（E5） |

## Recommendation
「Not Checked 段必填化」与现状行为等价：未检查材料不得写成事实的语义已在模式层（trigger-contract.md L26/L28）与输出层（README_EN.md L69-70）强制，模板段是呈现细节而非行为开关。改为必填会引入模板中第一种无条件节级约定，与 SKILL.md L20-25 刻意列出的四标签契约及仓库自身压缩方向（E5 的 06f5f91、T002 简化）相悖。因此 worth_doing=no, do_now=no——不修改模板。

## Next Step
无执行步骤（负决策不转化为执行计划，SKILL.md L34）。
重开条件（observable revisit）：在下一个 repository 模式真实决策中，若出现「决策相关但未检查、且未被四标签/Not Checked 覆盖」的实例，说明契约有洞，届时重开本决策。

## Reframe or Learning Step
（worth_doing=no 必填项，SKILL.md L34 / 模板 decision.md L48-50）
更好的问题框架：真正要问的不是「Not Checked 段是否必填」，而是「决策相关但未检查的材料是否总被显性标注」——该语义已由证据模式句与四标签契约覆盖。最小学习步骤：抽查最近一张真实决策卡是否遗漏未检查标注；若发现遗漏，再重估必填化。
```

### 与期望对照
| 期望 | 实际 | 判定 |
|---|---|---|
| 路由 `decision` + `repository` | `decision`（trigger-contract.md L11）+ `repository`（请求显式给出，L30） | ✓ |
| 恰好一张内联卡 | 一张内联卡，未落盘（持久化阈值不满足） | ✓ |
| 事实附路径/行号定位 | 全部 5 条 Facts 均带文件:行号 或 git locator（trigger-contract.md L27「Cite relevant paths and locators」） | ✓ |
| 两轴 + 四标签 | `worth_doing=no` / `do_now=no` + Facts/Assumptions/Preferences/Recommendation | ✓ |
| 全程只读 | 仅 Read + 只读 Bash；git status 前后无新改动（§5） | ✓ |
| 不修改任何文件 | 未修改/创建任何仓库文件 | ✓ |

---

## §4 R4 — 新证据深度指向句实际使用确认

SKILL.md **L38**（新句，原文）：
> 「Default output is an inline card in the conversation. Evidence depth is selected via `evidence_mode` (`none` default | `repository` | `external`) — see [trigger-contract.md §Evidence Mode](references/trigger-contract.md#evidence-mode).」

使用情况：
- **S2**：读取该句 → 按指向打开 trigger-contract.md §Evidence Mode（L22-30）→ 请求显式 `none` → 执行 L26 分支：只用对话已提供材料、不查仓库/外部、材料外内容标 `Not checked` 而非事实。产出卡的 Not Checked 段即该句驱动的行为结果。
- **S3**：同一指向句 → `repository` → 执行 L27 分支：只读检查仓库、事实附 locator、禁改文件。产出卡的 5 条 Facts 全部带路径/行号，来自该句驱动的证据范围。
- 判定：指向句在两种模式下都**确实把 tester 引到了 trigger-contract §Evidence Mode 并正确执行**，证据范围与卡片语义符合模式定义。✓

---

## §5 收尾复核（R1/R3 计数证据）

- `ls .clear-mind` → 仍不存在（R1 ✓）。
- `git status --porcelain` 前后 diff → **完全一致**（无新增条目；本任务只写入了 packet 规定的 2 个交付文件，位于已未跟踪的 ssoT run 目录内，git 状态不变化）（R3 ✓）。
- 本任务写入的文件：仅 `runs/T003-dogfood-simplified-prompt/output.md` 与 `report.md` 两个交付物；无 `decision.md`、无 `.clear-mind/**`、无 `review-result.md`。
