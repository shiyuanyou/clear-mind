# Plan · 优化方案（基于外部调研的修订版）

```yaml
created: 2026-07-01
project: clear-mind-self
stage: plan (v2，基于 research.md 修订)
status: draft
input: research.md + 用户反馈"废话文学"+"askBQ 有好方向但没推进"
```

> **Reading Budget**: ~4 min read（约 2200 字）

> 前置 explore.md 判定材料：充分。research.md 补充了 5 个外部来源。

## Uncertain Items Summary

- 方案 C 与决策 #7 存在冲突，是否值得为此改变核心节奏哲学 → §3
- Anthropic 建议 SKILL.md 控制在 500 行内——clear-mind 当前已接近该上限 → §4

## 0. 原始诉求（用户原话）

> 可以如何优化呢？有没有成熟的方案，比如superpower类的skill是如何设计的，可以用clear-mind重新调研一下

## 1. 诉求剖析

**表层意图**：调研 superpowers 类 skill 的设计，找可借鉴的模式。

**深层目标**：修复 clear-mind 的两个体验问题——① 信息够的时候还跑全流程（废话文学）② askBQ 产生了有价值的方向但没有追下去。调研是手段，方案是目的。

**期望结果类型**：实操方案。要的不是"superpowers 怎么做的"知识，而是"基于调研，clear-mind 应该改什么"的清单。

## 2. 优化方案（四项，按与现有哲学的兼容度排序）

### 方案 A · 自适应短路（兼容 ✅，直接改 trigger-contract）

**改什么**：在 trigger-contract 的 `clear-mind` 分支里加一层：

```
clear-mind → 先做"信息充分度判断"（light 级，不落文件）
  → 充分：condensed verdict（3-8 行，落 .clear-mind/<proj>/verdict.md）
  → 部分/不足：正常进 explore→plan→review
```

**触发标准**：
- 诉求指向一个已有代码库 → Read 关键文件 → 判断后，核心事实已明确，剩余不确定性不足以支撑 2000+ 字分析
- 或：用户已明确表达方向（如"就修这个 bug"），cleaning 阶段的输出增量趋近于零

**改动范围**：
- `trigger-contract.md`："clear-mind"分支加一层 split（充分→condensed，否则→全量）
- `SKILL.md`：First Move 段加 condensed verdict 的说明
- 新增 `references/templates/verdict.md`（condensed 输出模板，≤1 KB）

**代价**：几乎为零。trigger-contract 已经有 `light` 模式（只命中 1 个 trigger），condensed 是它和全量 clear-mind 之间的第三种状态。

---

### 方案 B · askBQ 方向推演（兼容 ✅，plan.md 内部加一段）

**改什么**：plan.md 模板的 §3（askBQ B）末尾，加：

```
## 3.1 方向推演（从 B.3 中挑一条推进）

选 B.3 升维破局版中最戳到真问题的一个方向，推到底：
- 如果这个方向是对的，最小可验证的假设是什么？
- 当前方案在这个假设下，哪一步先站不住？
- 不建议推多条。一条推到底 > 三条点到为止。
```

**为什么关键**：这解决你发现的"askBQ 有好方向但没推进"的问题。B.3 的方向（比如"clear-mind 是否本就不该这么重"）不再只是悬在模板里的一句话——review 阶段的 feasibility scan 可以拿它作为假设直接验证。

**改动范围**：
- `templates/plan.md`：加 §3.1 段
- `plan-method.md`：askBQ 衔接段加"方向推演"说明
- `askbq-framework.md`：模块 B 尾部加方向推演的调用说明

**代价**：plan.md 增加 100-200 字，对长度在建议范围内的 plan 完全可吸收。

---

### 方案 C · 假设确认门（半兼容 ⚠️，Summary Confirmation Gate 的格式升级）

**改什么**：plan.md 的 Summary Confirmation Gate（§5），从"标注不确定性等用户自己读"改成：

```
## 5. Summary Confirmation Gate

> 核心理解摘要。挑 1 个最关键的不确定项，用假设选项确认。

**我的理解**：<一句话>
**主要矛盾**：<一句话>

**待确认（假设选项）**：
- A. <假设 A>
- B. <假设 B>
- C. <以上都不对，你来补充>

> 其余不确定项见 §4 缺失信息段。
```

**与决策 #7 的关系**：这个改动**不违反一次性输出**——plan.md 仍然是完整的一次性输出，用户仍然可以看到全貌。差异在于：它不是把确认门降级成"请自行翻阅"，而是升级成"这里有一个关键判断需要你选，选完 review 可以带着你的选择继续"。本质是：**输出完整性不变，但输出后多了一个主动锚点**。

**争议点**：如果这个确认需要用户响应后 review 才能继续，那就破了"一次性输出后停"的纪律——review 不能立即跟着写。一个折中：确认门不阻塞 review——review 仍可立即生成，但在 Handoff 段声明"基于 plan 的假设 X，若用户确认选择不同，需重新裁决"。

**改动范围**：
- `templates/plan.md`：Summary Confirmation Gate 加假设选项格式
- `plan-method.md` §1.4：更新确认门变体说明
- `whole-picture-first.md`：补充"一次性输出 + 主动锚点"的立场

---

### 方案 D · 逐段验证（不兼容 ❌，暂不推荐）

Superpowers 的逐段验证（每 200-300 字确认一次）直接违反决策 #7。引入它等于推翻"看全才有想法"的节奏哲学——这会波及整个 skill 的身份认同。

**暂不推荐**，但保留为未来狗粮暴露问题后的备选方向。如果 dogfood 反复证明"一次性输出"导致用户漏掉关键不确定性，届时再考虑。

---

## 3. 优先级与可选组合

| 方案 | 兼容度 | 风险 | 解决哪个痛点 | 推荐 |
|------|--------|------|-------------|------|
| A · 自适应短路 | ✅ | 极低 | "废话文学" | **第一优先** |
| B · askBQ 方向推演 | ✅ | 极低 | "有好方向没推进" | **第一优先** |
| C · 假设确认门 | ⚠️ | 中（决策 #7 边界） | "被动标注体验差" | 第二优先（先狗粮验证再决定是否加） |
| D · 逐段验证 | ❌ | 高（推翻决策 #7） | "增量确认" | 暂不推荐 |

推荐组合：**A + B 本轮做（低成本、零风险、直接命中两个痛点）。C 推迟到狗粮后**（等验证了"一次性输出 + 主动锚点"在实践中的冲突程度再决定）。

## 4. 非方案性约束

调研中发现的额外约束（不是改动建议，但值得注意）：

- Anthropic 建议 SKILL.md 控制在 **500 行以内**。clear-mind 当前 SKILL.md 为 149 行，远低于上限，但考虑加入 Landing Discipline + condensed verdict 说明后可能在 160-180 行，仍安全。
- Clarify skill 的 **5-8 个问题硬上限**是一个有用的参考——clear-mind 的 askBQ 虽然没有问题数量的硬限制，但它产出的方向数（A/B/E 三个模块 + B 的三版）已经是一个自然的收敛点。方向推演时如果要推多条，建议不超过 2 条。
