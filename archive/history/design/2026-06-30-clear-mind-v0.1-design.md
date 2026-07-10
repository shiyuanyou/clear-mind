# Clear-Mind v0.1 设计规格 —— enloom 的前置澄清 + 方案裁决 skill

日期：2026-06-30
版本：v0.1 spec（待实现）
状态：设计已逐节确认（brainstorming 8 轮），自带上下文与 reading list，待 enloom 流程执行

> **修订记录**：初稿"两个 skill（clear-mind + enloom-review）"，第 1 节确认时合并为"一个 skill 两阶段"。随后引入 askBQ 与 aolun 两轮输入，确认"流程不变，方法论与哲学融入"。最终定稿见下。

---

## 0. 给 enloom 的执行说明（你后续跑流程时先读这段）

这份文档是 clear-mind v0.1 的**设计 spec**，也是 enloom 的**任务输入**。建议执行路径：

1. **triage**：这是一个多阶段、要 review、要 archive 的方法论 skill 项目 → 进 enloom 生命周期。
2. **Orient**：读本 spec 的「§3 锁定决策」「§7 技能包结构」「§11 reading list」定位范围。
3. **Plan（Phase 1）**：只 plan 第一个 phase —— 建议 = **写 clear-mind-skill/SKILL.md + references/ 骨架**（v0.1 纯文档，参照 enloom 自身的 v0.1 起源）。
4. 后续 phase：prompt-assets 提炼 → evals → dogfood（clear-mind 跑自己的设计 review）→ 全局安装。
5. **每个 phase 产物的 ownership / evidence / review** 走 enloom 标准 Evidence Contract。

**本 spec 已完成 brainstorming 决策栈（§3），不需要再做设计讨论；enloom 直接进 Plan。**

---

## 1. 一句话定义

clear-mind 是 enloom 的**可选前置阶段（phase -1）**：在做任何事之前，先**想清楚真正在诉求什么 + 裁决这个方案值不值得做**。一个独立 skill，内部 `plan → review` 两阶段，产出落盘到 `.clear-mind/<project>/`，通过文件约定被 enloom 的 Orient 自然读入。**不是硬闸门** —— enloom 的 triage 只会*建议*先跑 clear-mind，不会*强制*。

enloom 解决"怎么把复杂活儿做扎实"（执行编排），clear-mind 解决"在动手前，这事到底要不要做、做哪个方向"（前置澄清）。两者正交、文件即接口、互不依赖。

---

## 2. 设计起因（gap 诊断）

brainstorming 阶段的代码探索暴露结构性缺口：

- **enloom 有严格的"落盘"前置（gates = 文件存在性）和"流程"前置（Ownership Table before parallel），但没有"任务可行性/诉求清晰度"前置。** enloom 的 Stage 0 triage 只是**复杂度阈值过滤器**（命中 ≥2 trigger 才进生命周期），不是可行性分析。生命周期从 triage 直接跳进 Orient/Plan，**默认这件事已经值得做、范围已经清楚**。
- 这是有意为之。enloom 在 `design/skill-reference-notes.md` 明确写："借鉴阶段门禁…但**不要照搬'所有任务都必须设计审查**'"。enloom 刻意把设计审查挡在生命周期外。
- **缺口因此成立**：没有前置阶段评估"这活儿值不值得做、feasible 吗、诉求清楚吗"。clear-mind 填这个缺口，且尊重 enloom 哲学 —— 作为**可选前置**而非硬闸门。

**三条输入线（brainstorming 确认）：**
1. **superpowers brainstorming** 给了*流程骨架*（HARD-GATE、2-3 approaches、spec self-review），但五个分析透镜（诉求/可行性/拓展/他山之石/askBQ）**在 superpowers 里不存在** —— 它们是用户自创框架，只见于历史会话记录。
2. **用户的 3 个 opencode agent**（Core-Objective-Designer / Core-Problem-Analyzer / Requirements-Distiller）已覆盖需求分析/第一性原理/清晰化的*能力*，将被提炼为 prompt-assets。
3. **aolun skill 生态**（17 个 skill）提供了可移植的*方法论*（4 维工程框架 / 3 条件他山闸门 / MEP）和*哲学底色*（实践论/矛盾论/调查优先/破中有立），但语气是攻击型（战斗文本），clear-mind 取其冷静方法论、弃其攻击语气。

---

## 3. 锁定的 10 条设计决策（实现时不得偏离）

| # | 决策点 | 选择 | why |
|---|---|---|---|
| 1 | 交付形态 | **一个 skill 两阶段** | 初稿"两个 skill"，用户指出 feasible.md 放 .clear-mind/ 是跨目录所有权混乱，合并 |
| 2 | 接口 | **独立文档，文件即接口** `.clear-mind/` → `.enloom/` | 符合 enloom 哲学 + 孵化器"项目互不依赖" |
| 3 | 与 enloom 关系 | **条件前置：建议但不强制** | 保 enloom"能直接做就直接做"的核心 thesis |
| 4 | 透镜归属 | plan=诉求/第一性原理/askBQ；review=可行/他山/拓展 | askBQ 已覆盖 plan 三透镜；review 三透镜在 superpowers 不存在 |
| 5 | 现有 opencode agent | **提炼为 prompt-assets** | 跨运行时，与 enloom researcher/coder/reviewer 一致 |
| 6 | askBQ | **仅 plan 阶段引擎（A/B/E）**，一次性输出 | 避免 askBQ 的 C/D/F 与 review 职责重叠 |
| 7 | 节奏哲学 | **一次性输出 → 用户补充/多维选择** | "看全才有想法"；明确反对 superpowers 的"一次一问" |
| 8 | aolun 整合 | **借骨架+方法论，融入哲学底色，不改流程** | 取冷静方法论（4维工程/3条件闸门/MEP），弃攻击语气 |
| 9 | 孵化器位置 | **顶级项目 `clear-mind/`** | 尊重"项目互不依赖"，跨项目靠文件约定 |
| 10 | 起步法 | **TDD 起步（RED 先看失败）** | writing-skills 铁律：NO SKILL WITHOUT A FAILING TEST FIRST |

---

## 4. 拓扑：一个 skill，两阶段

```
clear-mind  →  enloom
(phase -1)     (phase 0-6)

clear-mind skill 内部:
  Stage 1 · plan    →  诉求 + 第一性原理 + askBQ   →  .clear-mind/<proj>/plan.md
  Stage 2 · review  →  可行性 + 他山之石 + 拓展     →  .clear-mind/<proj>/review.md
```

- **Stage 1 (plan)** —— 弄清诉求 + 第一性原理 + askBQ。引擎是用户原始 askBQ（6 模块结构），plan 阶段只跑 A/B/E（诉求剖析 / 优化问题 / 隐含假设）。
- **Stage 2 (review)** —— 方案裁决。可行性 + 他山之石 + 拓展，**独立编写**（不用 askBQ 的 C/D/F），最后产出三态裁决。
- 两阶段都在 `.clear-mind/<created>-<project>/`（沿用 enloom v0.4 的项目级命名空间惯例：一项目一目录）。
- 可串跑（plan→review 一个项目），可只跑 plan 停下，可只对某个已有方案跑 review。

### 透镜归属（六个透镜全覆盖，边界清晰）

| 透镜 | 阶段 | 来源 |
|---|---|---|
| 诉求（表层/深层意图剖析） | plan | askBQ 模块 A + opencode Core-Objective-Designer 的 Summary Confirmation Gate |
| 第一性原理（拆假设、找主要约束） | plan | askBQ 模块 B + opencode Core-Problem-Analyzer 的苏格拉底框架 + aolun dissect-concept 的定义检验 |
| askBQ（问出更好的问题） | plan | askBQ 模块 E（隐含假设与缺失信息）+ 模块 B（升维破局版） |
| 可行性（工程评估） | review | aolun scan-engineering 的 4 维框架 + inter-dissect-constraint 的边界压力测试 |
| 他山之石（类比/他处教训） | review | aolun other-mountains 的 3 条件结构相似性闸门 + scan-history 的失败归因分类 |
| 拓展（机会与风险） | review | aolun build 的 MEP（最小有效实践）+ attack Layer 1.4 的"立"方向 |

---

## 5. 接口：文件即接口（松耦合）

```
<project-root>/
├─ .clear-mind/<created>-<project>/
│   ├─ plan.md        ← Stage 1 产物（诉求 / 第一性原理 / askBQ）
│   └─ review.md      ← Stage 2 产物（裁决 / 他山之石 / 拓展）
└─ .enloom/<created>-<project>/   ← enloom 照常运行，不动其内部
    └─ project_state.md  (Orient 时若 .clear-mind/ 存在则作为可选上下文读入)
```

- 三个 skill（clear-mind / enloom / 各自独立），各自的隐藏目录，靠文件通信。
- **clear-mind 不侵入 enloom 内部**。enloom 侧改动只有一个：triage 的*建议*分支（见 §6）。
- 符合孵化器 AGENTS.md 的"项目互不依赖、文件系统即接口"。

---

## 6. 与 enloom 的衔接：条件前置（建议但不强制）

唯一跨 skill 接触点，**建议性**、非闸门性。

### enloom 侧改动（最小，3 处）

1. **`enloom-skill/references/trigger-contract.md`** —— 增一节「前置建议」：当 triage 判定 `enloom` 且任务是*新的、范围不清的*想法时，**建议**（非强制）先跑 clear-mind。**不新增 triage 结果码，不加硬闸门** —— 只在现有 `enloom` 结果上加一行建议。
2. **`enloom-skill/references/examples/triage-decision-tree.md`** —— 增一个 worked example 展示建议触发的情况。
3. **`enloom-skill/references/workflow-steps.md` 的 Orient** —— 加一行：若 `.clear-mind/<project>/` 存在，建议作为可选上下文读入。

### clear-mind 侧

`review.md` 模板含一个 **Handoff** 段，指向 enloom（verdict=WORTH-IT/CONDITIONAL 时建议进 enloom；KILL-OR-REFRAME 时在对话里收尾或重构）。

### 显式约束（防 silent dependency）

- enloom **不知道** clear-mind 内部结构，只认 `.clear-mind/` 目录约定。
- clear-mind **不知道** enloom 是否会被调用，只产出文件 + 给 handoff 建议。
- 任一 skill 可独立运行。

---

## 7. 技能包结构（镜像 enloom-skill/）

```
clear-mind/                          ← 顶级项目（enloom 的同级）
├─ README.md                         ← SSOT（镜像 enloom README 的角色）
├─ clear-mind-skill/                 ← 可运行 skill 包
│   ├─ SKILL.md                      ← 入口，frontmatter 走 writing-skills 的 CSO 规则
│   ├─ references/
│   │   ├─ trigger-contract.md       ← 何时跑/不跑/暧昧
│   │   ├─ plan-method.md            ← Stage 1 方法论（诉求/第一性原理/askBQ）
│   │   ├─ review-method.md          ← Stage 2 方法论（可行性/他山/拓展）
│   │   ├─ askbq-framework.md        ← askBQ 技术细节（plan 引擎）
│   │   ├─ feasibility-framework.md  ← 4 维工程框架 + 边界压力测试（提炼自 aolun scan-engineering）
│   │   ├─ analogy-framework.md      ← 3 条件他山闸门 + 失败归因（提炼自 aolun other-mountains）
│   │   ├─ expansion-framework.md    ← MEP + "立"方向（提炼自 aolun build）
│   │   ├─ whole-picture-first.md    ← 节奏 stance 文档（反 superpowers 一次一问）
│   │   ├─ glossary.md               ← 内部词汇（enloom 风格）
│   │   └─ templates/
│   │       ├─ plan.md               ← Stage 1 输出模板
│   │       ├─ review.md             ← Stage 2 输出模板（含 Handoff 段）
│   │       └─ project-entry.md      ← 轻量入口表（可选）
│   ├─ prompt-assets/
│   │   ├─ clarifier.md              ← Stage 1 角色：诉求 + 第一性原理 + askBQ
│   │   └─ adjudicator.md            ← Stage 2 角色：可行性 + 他山 + 拓展 + 裁决
│   └─ evals/
│       ├─ trigger-evals.json        ← 何时触发/不触发（参照 enloom 的 20-query 套件）
│       └─ decision-evals.json       ← plan/review 的正确性
└─ design/                           ← 设计文档（本 spec + stance 记录）
    └─ 2026-06-30-clear-mind-v0.1-design.md  ← 本文件
```

### prompt-assets 提炼策略

| asset | 提炼来源 | 提炼什么 |
|---|---|---|
| **clarifier.md**（Stage 1） | opencode Core-Problem-Analyzer + Core-Objective-Designer + Requirements-Distiller + 用户原始 askBQ | 苏格拉底式剖析、PRIMARY/SECONDARY CONSTRAINT / MINIMAL MVP / REMOVABLE 综合、诉求的 Summary Confirmation Gate、askBQ 的 A/B/E 模块结构、一次性输出节奏 |
| **adjudicator.md**（Stage 2） | aolun scan-engineering + inter-dissect-constraint + other-mountains + build | 4 维工程框架、边界压力测试（80%/50%/完全不满足）、3 条件结构相似性闸门、MEP、冷静裁决语气（弃攻击语气）、三态裁决 |

clarifier 从用户已有资产提炼；adjudicator 主要从 aolun 提炼（可行性/他山/拓展在 superpowers 不存在）。

### 三态裁决（review 的出口，借鉴 enloom Evidence Contract 三态精神）

- **WORTH-IT** —— 值得做，建议进 enloom 执行。
- **CONDITIONAL** —— 有价值但需满足条件 X/Y/Z 才值得；明确列出条件 + 满足后的路径。
- **KILL-OR-REFRAME** —— 不值得原样做；**必须**给 reframing 方向（破中有立），不能纯否定。

---

## 8. SKILL.md 结构（enloom 风格 + writing-skills CSO）

**Frontmatter `description`** = 只写 "Use when…"（writing-skills 的 CSO 铁律：description 只定义*何时用*，绝不写 workflow）。草稿：

> *Use this skill when a user brings a raw idea, vague requirement, or new feature request and needs to clarify the real demand and judge whether the solution is worth doing before committing. Use for "我想做 X 但不太确定", "这事可行吗", first-principles breakdown, surfacing hidden assumptions, or adjudicating whether a proposal is worth pursuing. Do not use for clear bug fixes, single-file edits, direct Q&A, or when the user says "just do it".*

**Body 结构**（enloom 风格）：
- **First Move** —— triage（仅澄清层）：`direct` / `light` / `clear-mind`。与 enloom 的 Stage-0 triage 平行。
- **Ambiguous（只命中 1 trigger）** —— 轻模式，不建文件。
- **Stage 1 · plan** —— 诉求 → 第一性原理 → askBQ，落 plan.md。一次性输出节奏。
- **Stage 2 · review** —— 可行性 → 他山之石 → 拓展，落 review.md，三态裁决收尾。
- **Handoff** —— verdict=WORTH-IT/CONDITIONAL 指向 enloom；KILL-OR-REFRAME 在对话收尾或重构。

---

## 9. 触发契约（trigger-contract.md 草稿）

**Use clear-mind when（命中 ≥2）：**
- 用户带原始想法或模糊需求来（"我想做 X，但不太确定"）
- 是新功能/新项目（范围未定），区别于维护/bug fix
- 诉求背后的 why 不清楚（"他为什么想要这个"）
- 想法有多个可能方向，不清楚哪个是真问题
- 属于那种"一句话说不清"的事

**Do NOT use clear-mind when：**
- 用户已明确需求和目标
- 单文件改动、bug fix、重命名、明显编辑
- 纯事实问答
- 用户说"直接做"/"别讨论了，开干"

**Ambiguous（只命中 1）**：问一个问题 —— "你要的是怎么成事，还是先想清楚要不要做、做哪个？" —— 轻量，不建文件。

---

## 10. 设计哲学（明确 stance，borrowed from aolun，去攻击语气）

clear-mind 借 aolun 的**方法论与哲学底色**，弃其**攻击型语气**（战斗文本/反讽）。哲学融入（不改流程，只渗入两阶段的精神）：

| 哲学 | aolun 出处 | clear-mind 的体现 |
|---|---|---|
| **调查优先**（没有调查就没有发言权） | arming / ground | plan 的 askBQ 不靠训练数据印象下判断，要求先读真实代码/文档/输入再剖析 |
| **抓主要矛盾**（矛盾论） | attack Layer 1 / build | plan 的第一性原理压到 PRIMARY CONSTRAINT；review 裁决围绕"主要矛盾是什么" |
| **实践→认识→再实践**（实践论） | build 的再认识循环 | review 的拓展用 MEP（能产生真实认识的最小实践单元），裁决后建议"先做最小真实实践再迭代" |
| **破中有立** | attack | review 的 KILL-OR-REFRAME **必须给 reframing 方向**；CONDITIONAL 必须给"满足什么条件才 WORTH-IT" |

### 节奏哲学：看全才有想法（明确反对 superpowers 的"一次一问"）

superpowers 的"一次问一个问题"对 clear-mind **过度**。用户明确："很多时候要看全才能有想法"。
- **plan 阶段**：忠于用户原始 askBQ，**一次性输出** A/B/E，**不中途问用户**，输出完整 plan.md。然后用户介入：补充细节、多维度选择、深入某一支。
- **review 阶段**：同理一次性输出完整分析 + 裁决，落 review.md。
- **明确记录**：在 `references/whole-picture-first.md` 立 stance 文档。这是 clear-mind 与 superpowers brainstorming 刻意分道扬镳的地方。

---

## 11. Reading List（要读的内容 —— enloom 执行前 / 提炼 prompt-assets 时读）

### A. enloom（镜像参考 + 衔接目标）—— 必读
- `enloom/README.md` —— SSOT，clear-mind README 要镜像它的角色与风格。
- `enloom/enloom-skill/SKILL.md` —— **结构范本**：First Move / Lifecycle / Five Laws / References 按需读 / File Protocol / Landing Discipline / Review Posture。clear-mind 的 SKILL.md 直接照这个骨架。
- `enloom/enloom-skill/references/trigger-contract.md` —— 触发契约的格式范本（Use when ≥2 / Do NOT / Ambiguous）。clear-mind 的 trigger-contract.md 照此。
- `enloom/enloom-skill/references/workflow-steps.md` —— 六阶段生命周期 + 五律。clear-mind 借鉴其"stage + sub-action + gate"的骨架（但只有 plan/review 两阶段）。
- `enloom/enloom-skill/references/landing-contract.md` —— 落盘时序契约。clear-mind 的 plan.md/review.md 落盘借鉴。
- `enloom/enloom-skill/references/glossary.md` —— 词汇表风格范本。
- `enloom/enloom-skill/prompt-assets/researcher.md` —— **prompt-asset 格式范本**（Version / Purpose / Role / Permissions / Output / How to work / Done Signal）。clear-mind 的 clarifier.md/adjudicator.md 照此。
- `enloom/design/v0.4-project-namespace-spec.md` —— 项目级命名空间设计（.clear-mind/<proj>/ 的来源）。
- `enloom/design/skill-reference-notes.md` —— **关键**：enloom 刻意不照搬"所有任务都必须设计审查"的论证。clear-mind 必须读懂这条边界，才能正确地做"可选前置"而非"硬闸门"。

### B. opencode 源 agent（提炼 clarifier.md）—— 必读
- `~/.config/opencode/agents/Core-Problem-Analyzer.md` —— 苏格拉底式 1-3 尖锐问题、PRIMARY/SECONDARY CONSTRAINT / MINIMAL MVP / REMOVABLE 综合。**第一性原理 + askBQ 的主要来源。**
- `~/.config/opencode/agents/Core-Objective-Designer.md` —— First Principles、Radical Focus（压到 1-2 核心目标）、**Summary Confirmation Gate**（强制确认才出文档）、PRD-Lite / Architecture-Lite 双文档契约。**诉求剖析 + 确认门的主要来源。**
- `~/.config/opencode/agents/Requirements-Distiller.md` —— 需求压缩为可验证 TODO、**Critical Gap Check（只问一个问题）**。**清晰化的来源。**

### C. aolun skill 生态（提炼 adjudicator.md + 哲学底色）—— 必读
- `~/.aolun_skill/.agents/skills/aolun-scan-engineering/SKILL.md` —— **可行性框架主源**：4 维通用扫描（性能与容量 / 可靠性与失效模式 / 可维护性与技术债 / 实施复杂度与风险）+ 各领域专项 + 「最致命的工程弱点」输出。
- `~/.aolun_skill/.agents/skills/aolun-other-mountains/SKILL.md` —— **他山之石主源**：3 条件结构相似性闸门（①本质约束相同 ②机制可映射 ③约束可对齐）+ 禁止伪类比 + 跨领域映射矩阵 + 4 步召回框架。
- `~/.aolun_skill/.agents/skills/aolun-build/SKILL.md` —— **拓展/MEP 主源**：调查先于方案（want vs need vs 假性需求）+ 主要矛盾识别 + **MEP（最小有效实践，小/真/有反馈三原则）** + 再认识循环 + 阶段转换信号。**哲学底色（实践论/矛盾论）的核心载体。**
- `~/.aolun_skill/.agents/skills/aolun-inter-dissect-constraint/SKILL.md` —— 边界压力测试（"约束满足 80%? 50%? 完全不满足?"）+ 优雅降级 vs 灾难性失效。可行性框架的补充。
- `~/.aolun_skill/.agents/skills/aolun-scan-history/SKILL.md` —— 历史失败归因分类（时代/成本/组织/本质缺陷/市场时机）+ "当前版本是否真的解决了历史失败因"的检验。他山之石的补充。
- `~/.aolun_skill/.agents/skills/aolun-dissect-concept/SKILL.md` —— 概念解剖（定义自洽性 / 知识谱系 / 普遍性边界检验）。第一性原理的补充（plan 阶段也可借）。
- `~/.aolun_skill/.agents/skills/aolun-arming/SKILL.md` —— 路由哲学（解剖先于攻击，立论重于驳论）。**哲学底色**。
- `~/.aolun_skill/docs/aolun.skill/2026-06-08-ri-ji-zong-jie-prompt-v51/` —— worked example，看 aolun 全流程怎么跑（**只取方法论，不取战斗语气**）。

### D. superpowers（流程骨架 + 反面参照）—— 选读
- `~/.zcode/cli/plugins/cache/zcode-plugins-official/superpowers/5.1.0/skills/brainstorming/SKILL.md` —— 流程骨架（HARD-GATE / 2-3 approaches / spec self-review 4 检查）。**注意：它的"一次一问"被 clear-mind 明确拒绝（见 §10）。**
- `~/.zcode/cli/plugins/cache/zcode-plugins-official/superpowers/5.1.0/skills/writing-skills/SKILL.md` —— **skill 编写规范**：CSO 铁律（description 只写 when-to-use）、TDD 起步（RED 先看失败）、rationalization-table 漏洞堵法。**起步法（决策 #10）的来源。**
- `~/.zcode/cli/plugins/cache/zcode-plugins-official/superpowers/5.1.0/skills/writing-plans/SKILL.md` —— 实现计划编写规范（enloom 跑流程时用）。

### E. 用户原始 askBQ prompt（提炼 clarifier.md 的 askBQ 引擎）—— 内嵌参考
用户在 brainstorming 第 3 节确认轮提供的原始 askBQ（6 模块结构）。plan 阶段只用 A/B/E：

```
A. 意图与目标剖析 —— 表层意图 / 深层目标 / 期望结果类型（事实陈述|逻辑推演|实操方案|方向验证）
B. 优化问题（3 版）—— 聚焦表层版 / 直击核心版 / 升维破局版
C. 领域拓展问题 —— 【review 用，plan 不用】
D. 领域类似问题与可能结论 —— 【review 用，plan 不用】
E. 问题缺少的信息与隐含假设 —— 隐含前提 / 前提成立条件 / 可验证性 / 可能错误的预设 / 缺失信息
F. 简单结论（有限度）+ 问题评分 —— 【裁决种子，review 独立编写不用此格式】
```
**节奏铁律**（来自用户原 prompt，clear-mind plan 继承）：一次性给完整分析，不向用户提问，不要求补充信息，不闲聊，不解释流程，信息不足时标注"可能"或"不足以判断"。输出后用户选择深入方向再继续。

---

## 12. 开发起步法：TDD（writing-skills 的铁律）

"Writing skills IS Test-Driven Development applied to process documentation." 铁律：**NO SKILL WITHOUT A FAILING TEST FIRST** —— 先看 agent *没有* skill 时在哪失败，再写 skill 修。

起步顺序：
1. **RED**：把 clear-mind 的 prompt-assets 作为裸 prompt（无 skill 框架）跑，压力场景看 agent 在哪失败（如：跳过 askBQ 模块 E、没出裁决、错误地开对话循环而不是一次性输出、KILL 没给 reframing）。
2. **GREEN**：写 SKILL.md + references，修失败。
3. **REFACTOR**：堵漏洞（writing-skills 的 rationalization-table —— 明确堵"这想法很简单，跳过 clear-mind 直接做"这个 rationalization）。
4. **Evals**：trigger-evals.json + decision-evals.json。

### 版本节奏（参照 enloom PROGRESS）

clear-mind 从 **v0.1**（纯文档，参照 enloom 自身的起源）起步 → v0.2（加 prompt-assets + evals）→ 自用 dogfood → 全局安装到 `~/.agents/skills/clear-mind/`（就像 enloom 已安装在那）。

---

## 13. 非目标（borrowed from enloom 的诚实原则）

- **不是闸门** —— enloom 能不跑 clear-mind 直接跑；clear-mind 也能不接 enloom 独立跑。
- **没有 scheduler、没有 CLI、没有常驻 agent**（纯文件协议，与 enloom 完全一致）。
- **不取代用户现有 3 个 opencode agent** —— 提炼为 prompt-assets；agent 继续存在，用户在 opencode 运行时里自选。
- **askBQ 不规定 review 的结构**（两段独立）。
- **不借 aolun 的攻击语气**（只借方法论与哲学底色）。
- **不强行把所有任务塞进 clear-mind**（与 enloom 的"能直接做就直接做"平行）。

---

## 14. 孵化器登记

根 `README.md` 的项目表加一行（位置：enloom 行之后）：

```
| [clear-mind](clear-mind/) | enloom 的前置澄清 + 方案裁决 skill（plan: 诉求/第一性原理/askBQ · review: 可行性/他山/拓展） | v0.1 设计中 | [clear-mind/README.md](clear-mind/README.md) |
```

---

## 15. Spec Self-Review（已过）

1. **Placeholder 扫描**：SKILL.md description 与 trigger 契约是"草稿"，标记清楚，实现时定型 —— 非 TBD 遗漏。✓
2. **内部一致性**：10 条决策无矛盾。决策 #6（askBQ 仅 plan）与哲学表（review 的 MEP 借 aolun build，不借 askBQ）一致。✓
3. **Scope 检查**：一个 skill 两阶段，范围单一，可一个实现计划承载。✓
4. **歧义检查**：决策 #3 的"建议"形式已固化（"不新增 triage 结果码、不加硬闸门、只加一行建议"）。✓
