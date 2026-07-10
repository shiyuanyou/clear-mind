# Review · clear-mind-self

```yaml
created: 2026-07-01
project: clear-mind-self
stage: review
status: draft
input: plan.md（2026-07-01-clear-mind-self）
```

> **Reading Budget**: ~7 min read（约 3200 字，三块分析 + 裁决 + handoff，路径漂移修 1 行的修复成本远低于裁决本文的写作成本——但这恰是 clear-mind 的价值：花裁决的时间省走错路的时间）

## Uncertain Items Summary

- v0.3 路径的"正确性"是推演出来的而非验证出来的（缺乏 dogfood 证据）→ §1（可行性）
- enloom art_lab 的并行经验迁移到单 agent 串行场景的有效性前提未完全闭合 → §2（他山之石）
- "根本重新设计"的方向尚未收到用户具体输入，无法评估其可行性 → §3（拓展）

## 0. 被裁决的方案（一句话）

> 继续 v0.3 spec 定义的增量优化路径（完成剩余极少量的收尾修正 + 执行 dogfood 验证），vs 推倒重新设计 clear-mind。

## 1. 可行性（4 维工程扫描）

| 维度 | 判定 | 信号/证据 |
|---|---|---|
| 性能与容量 | 可接受 | 纯文档技能，无性能瓶颈。12 个 reference 文件 + 1 个 SKILL.md 的规模对一个方法论技能是合理的（对比：enloom 有 20+ 文件） |
| 可靠性与失效模式 | **有风险** | **最致命的弱点**：v0.3 路径的正确性从未被 dogfood 验证。所有诊断（C1 落盘闸门、X2 诚实盲区、C4 不确定项摘要等）都是推演正确性，不是验证正确性。如果 dogfood 暴露"agent 根本不会遵守 Landing Discipline 的自检纪律"，则 C1 的整个闸门设计前提崩溃 |
| 可维护性与技术债 | 可接受 | 当前剩余技术债极低：1 行路径漂移修正 + 至多 3 行 askBQ 链接 + README 同步。v0.3 已消除了 C1/C3/C5/C6/C8/X2 共 6 项结构性缺陷 |
| 实施复杂度与风险 | 低 | 剩余修正全是文档编辑，单文件、单行级别，零回归风险 |

**领域特定维度**：

- **方法论一致性**：v0.3 优化路径与其自身的哲学底色（调查优先/抓主要矛盾/破中有立/实践→认识→再实践）是一致的。Landing Discipline 修的就是 enloom 已验证的同一类失败模式。诚实盲区声明也不与任何已有纪律冲突。
- **复杂度通胀风险**：clear-mind 当前 12+ reference 文件 + glossary + templates + honest-limitations 的体量，对于一个"pre-commitment 裁决工具"来说，可能存在过度工程化的倾向。但这本身不是 bug——它是一个设计选择。如果 dogfood 显示 agent 能有效地 load-on-demand（只读需要的 reference），复杂度就不是问题。

**最致命的工程弱点**：v0.3 路径的硬件——Landing Discipline 的闸门检查——依赖 agent 在阶段间**自觉执行**文件存在性自检。这是一个**信任链**：agent 遵守 SKILL.md 的纪律→ agent 做自检→ 自检失败时 agent 回退。这条链在真实运行中是否可靠，尚未验证。

**边界应力测试**：

| 边界 | 满足度 | 降级路径 |
|---|---|---|
| agent 严格遵守 Landing Discipline | 待验证（dogfood） | 如果 agent 不遵守，C1 退化为"仅文字描述"（回到 v0.2 状态），但不影响 plan/review 的核心裁决能力 |
| enloom 目录结构稳定 | 80% | 路径漂移修正是对 enloom v0.4+ 结构的依赖。如果 enloom 再变，需再次同步——但这是一个单行改动，边际成本极低 |
| 用户接受"不修 TODO 而先裁决" | 100%（用户主动要求） | N/A |

## 2. 他山之石（3 条件结构相似性闸门）

召回的类比对象：
- **enloom v0.3→v0.4**：从"文件存在但为空"到"Landing Contract 机械闸门"
- **aolun-ground**：从"攻击性语气 + 硬闸门"到 clear-mind 的"冷静语气 + 软纪律"

| 类比对象 | ①本质约束相同？ | ②机制可映射？ | ③约束可对齐？ | 结论 |
|---|---|---|---|---|
| enloom v0.3→v0.4 | ✓ 同一类失败模式：规范在、闸门缺 | ✓ Landing Contract 的闸门表可直接镜像为 clear-mind 的 Landing Discipline | ✓ 约束规模更小（enloom 7 阶段 vs clear-mind 3 阶段），更简单 | **真类比**——enloom 的教训直接可迁移 |
| aolun-ground | ✗ aolun 是完整方法论体系，clear-mind 只是一个技能 | 部分可映射（调查优先/抓主要矛盾/破中有立），但 aolun 的"强制前置"设计被 clear-mind 刻意弱化为"可选前置" | ✗ aolun 为人类设计的工作流 vs clear-mind 为 agent 设计的指令 | **需改造**——哲学借用有效，但架构决策不能简单类比 |

**历史失败归因**：

enloom v0.3 的失败模式：agent "跑完"流程但一次磁盘不碰 → `tasks/`/`runs/` 全空但 project_state 声称完成。根因：只有文字描述"产物应落盘"，没有机械闸门"不落盘不准过"。

clear-mind v0.2 暴露在同一失败模式下：一个 agent 可以上下文里"跑完" explore→plan→review，一次磁盘不碰——恰好是 enloom v0.3 的同一 bug 的一对一镜像。v0.3 C1 的 Landing Discipline 已经修了这个根因。因此当前路径不是在修新问题，而是在完成一个已被验证正确的修复的收尾。

**他山之石的裁决信号**：enloom 的历史为当前路径提供了强正向信号——走的是同一条被验证过的修复路径，且 clear-mind 的版本更轻量（4 闸门 vs 7 闸门），风险更低。

## 3. 拓展（主要矛盾 + MEP）

### want vs need vs 假性需求

- **用户说想要（want）**："分析 TODO 修复方案，甚至考虑根本重新设计"
- **用户真正需要（need）**：确认 clear-mind 当前走在正确的路上，或者如果路不对，知道该换哪条
- **假性需求**："推倒重来" —— 这不是基于 clear-mind 的已知缺陷，而是基于"README 有两个 TODO，可能说明问题很大"的猜测。实际问题是 README 没同步，不是 clear-mind 结构有根本性缺陷

### 主要矛盾识别

这个方案的真正主要矛盾不是"C1 落盘闸门要不要加"或"路径漂移要不要修"——那些已经裁决过了。

**真正的主要矛盾是**：v0.3 优化路径建在一个尚未被验证的地基上——enloom 的并行教训（art_lab）→ clear-mind 的单 agent 串行场景——这个迁移是推演正确但未经验证的。Landing Discipline 的闸门在真实 agent 运行中是否会自觉执行？如果不会，C1 就白加了。

这个主要矛盾不意味着当前路径是错的。它意味着**这条路是正确的，但需要验证**。它不是"路不对所以重来"，而是"路看着对但还没走过，走一遍才知道"。

### MEP（最小有效实践）

小 / 真 / 有反馈的最小实践单元：

**MEP 1：修复剩余 TODO（30 分钟内完成）**
- 修 `explore-method.md:104` `.enloom/runs/` → `.enloom/<project>/runs/`
- 同步检查 `explore-method.md:49` 和 `:107` 的 `.enloom/` 引用
- 确认 C2 askBQ 那 3 行链接是否已加（读 `askbq-framework.md` §4）
- 同步 README 状态（更新 TODO 列表反映 v0.3 实现后的真实状态）
- 反馈：这些修正能否顺利完成？有没有遗漏？

**MEP 2：独立 session 跑 dogfood（这是真正的验证关）**
- 拿一个真实提案（如 enloom v0.5 优化设计，或当前这个 clear-mind-self 分析本身），在独立 session 跑完整 explore→plan→review
- 关键验证点：agent 是否真的在阶段间做 `[gate] xxx.md exists? → yes` 自检？
- 反馈：Landing Discipline 的闸门在真实运行中是有效的纪律约束，还是形同虚设？
- 如果闸门有效 → v0.3 路径验证通过，可以正式关闭 v0.3 开发周期
- 如果闸门形同虚设 → 需要重新设计闸门的执行机制（可能引入更强的约束，或者接受当前状态并诚实声明）

## 4. 三态裁决（出口）

- ☐ **WORTH-IT** —— 不值得直接标"立刻全速推进"（因为 dogfood 验证尚未完成，存在一个不可忽视的未知）
- ☑ **CONDITIONAL** —— v0.3 路径是正确的，但需要满足条件后才完全确认

  **硬条件 H1（不做就不能确认路径正确）**：
  - 在独立 session 跑一次完整的 explore→plan→review dogfood，验证 Landing Discipline 的闸门在真实 agent 运行中是否被执行
  - 满足后：如果闸门有效 → WORTH-IT，路径验证通过；如果闸门形同虚设 → 需重新设计闸门执行机制（但这不代表推倒重来，只代表 C1 实现方式需加固）

  **软条件 S1（不做不影响路径判断，但做了更好）**：
  - 修复 explore-method.md 路径漂移（1 行改动）——纯粹的单行 bugfix，零风险
  - 同步 README 的 TODO 列表与 v0.3 spec 的实现状态——消除用户的认知偏移
  - 不满足则：README 继续展示过时信息，可能误导下一个读 README 的人

- ☐ **KILL-OR-REFRAME** —— 不适用。当前路径没有不可绕过的致命弱点。推倒重来没有依据——它是一个基于过时信息（README）产生的假性需求。

### 为什么不选 KILL-OR-REFRAME

推倒重来的前提是"当前路径有根本性缺陷"。从目前所有材料看：
- v0.3 的 8+2 条诊断是扎实的（基于 dev-wiki 160 页面交叉评估，经过评审裁决）
- 5 项核心改动（C1/C4/C6/C8/X2）已实现，收敛干净
- 剩余项不是裂缝（裂缝会蔓延），是收尾（修完就完）
- 唯一的"可能裂缝"——Landing Discipline 闸门在真实运行中是否有效——是一个待验证假设，不是一个已被证实的缺陷。在验证前推倒重来，是恐慌性重建，不是理性裁决

### reframing 方向（如果未来 dogfood 暴露问题）

即使 dogfood 暴露 C1 闸门形同虚设，reframing 方向也不是"推倒重来"：
- **方向 1：加固闸门**——从"agent 自检"改为"SKILL.md 里用更强制性的语言 + 在 review-method 出口处写死'若 review.md 不存在→禁止声明完成'"
- **方向 2：降低闸门要求**——接受单 agent 环境下无法保证机械闸门，诚实声明这一点（在 honest-limitations.md 中已有 X.2/X.3，可以加 X.4），并让下游 enloom Orient 在读 `.clear-mind/` 时自行检查文件存在性
- **方向 3：重新框定 clear-mind 的定位**——如果闸门根本不可靠，不如把 clear-mind 从"结构化文档生成器"重新定位为"对话式裁决辅助"：不要 explore/plan/review 三份文件，只需要在对话中给出裁决。但这会丢掉"文件即接口"的核心设计——它需要独立的证据支持

## 5. Handoff（后续去向建议）

**CONDITIONAL 的路径**：

1. **立即做（软条件 S1，本次 session 即可完成）**：
   - 修复 `explore-method.md:104` 的路径漂移（1 行编辑）
   - 同步检查 `explore-method.md:49`、`:107` 的 `.enloom/` 引用
   - 确认 `askbq-framework.md` §4 的 C/D/F 链接（读文件，如需补则 3 行编辑）
   - 更新 `README.md` 的 TODO 列表，反映 v0.3 实际实现状态

2. **在独立 session 做（硬条件 H1）**：
   - 建议用 enloom v0.5 优化设计（或本 session 的 clear-mind-self 分析）作为 dogfood 素材
   - 在独立 session 跑完整 explore→plan→review，观察 Landing Discipline 闸门的实际执行
   - 如果 dogfood 通过→ close v0.3 cycle，进入 prompt-assets / evals / 全局安装
   - 如果 dogfood 暴露问题→回到本文 §4 的 reframing 方向，重新裁决

3. **不做**：
   - 不要基于当前信息（dogfood 前）推倒重来——那是恐慌性重建
   - 不要把"推倒重来"当作一个对称选项——它需要独立的证据，而当前证据不支持它

> clear-mind 只产出文件 + 建议，不强制后续去向。建议用 enloom 跑 MEP 2 的 dogfood（enloom 自己也需要这个 dogfood 来验证它在 clear-mind 类文档任务上的可用性——双向收益）。
