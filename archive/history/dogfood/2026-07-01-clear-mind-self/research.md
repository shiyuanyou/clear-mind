# Research · 外部调研：Superpowers 类 skill 设计模式

```yaml
created: 2026-07-01
project: clear-mind-self
stage: research (补充 explore)
input: "有没有成熟的方案，比如superpower类的skill是如何设计的"
```

> **Reading Budget**: ~4 min read（约 1800 字，调研了 5 个来源，提取与 clear-mind 最相关的 4 个模式差异）

## 0. 调研来源

| 来源 | 类型 | 可信度 |
|------|------|--------|
| [superpowers brainstorming SKILL.md](https://github.com/obra/superpowers/blob/refs/heads/main/skills/brainstorming/SKILL.md) | 一手（开源 skill 源码） | 高 |
| [superpowers #1642](https://github.com/obra/superpowers/issues/1642) | 一手（issue：用户反馈 + 维护者裁决） | 高 |
| [Clarify skill (team-attention)](https://github.com/team-attention/plugins-for-claude-natives/blob/main/plugins/clarify/skills/vague/SKILL.md) | 一手（开源 skill 源码） | 高 |
| [Anthropic skill 最佳实践](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) | 一手（官方文档） | 高 |
| [AgentPatterns.ai · Interactive Clarification](https://agentpatterns.ai/agent-design/interactive-clarification-underspecified-tasks/) | 二手（社区总结，引用了学术论文） | 中 |

## 1. 核心发现：四个本质差异

clear-mind 当前的设计决策 #7（"看全才有想法"，反对 superpowers 的"一次一问"）在对比真实 superpowers 实现后，暴露出一个**偷换概念**：它把 superpowers 的"一次一问"等效为"碎片的、无上下文的提问"，但 superpowers 的实际设计远不止于此。

### 差异一：假设驱动提问（Hypothesis-driven），不是发散提问

Superpowers 的"一次一问"不是问开放性问题。它每条消息给出 2-3 个**假设选项**：

> "Prefer multiple choice questions when possible"
> "Each option is a testable hypothesis about what the user actually means"

Clarify skill 更强硬：

> "Present plausible interpretations as options instead of asking open questions. Each option is a hypothesis."

**clear-mind 对应缺口**：plan.md 的 Summary Confirmation Gate 只做标注（"你的诉求我理解如下，请确认"），不做假设选项（"你的场景是 A / B / C，哪个最接近？"）。标注是**被动等待纠正**，假设选项是**主动缩小不确定性**。

### 差异二：逐段增量验证（Incremental validation），不是全量 dump

Superpowers 的关键设计：

> "Present design in sections of 200-300 words, checking after each section whether it looks right so far"

这是它与 clear-mind 最深的分歧点。clear-mind 的"看全才有想法"假设用户需要全貌才能判断；superpowers 假设用户可以在**逐步确认中拼出全貌**，且每一段的确认都是对下一段的输入（下一段会因上一段的确认而调整方向）。

clear-mind 的 C4（Uncertain Items Summary）试图补偿这个问题——把全文的不确定项汇总到顶部导航——但它仍然是**被动**的：用户得自己去翻对应章节、自己判断。

### 差异三：Propose > Ask（提案优于追问）

Superpowers 的完整流程：

```
Ask clarifying questions → Propose 2-3 approaches (with trade-offs + recommendation) → Present design → Validate
```

注意 **Propose 是独立步骤**，在"问清楚"之后、"呈现设计"之前。这意味着：不是把所有问题都问完才开始，而是带着假设去提案。

**clear-mind 对应缺口**：askBQ B 产出三版问题（B.1/B.2/B.3），它们是**对问题的再框定**，不是**对方案的提案**。B.3 偶尔能触达升维方向（如"clear-mind 是否太重了"），但产出后就停在模板里，没有进入推演。plan 和 review 之间缺了一个"带着升维方向做一次试探性推演"的步骤。

### 差异四：复杂度自适应（Adaptive depth）

Superpowers #1642 暴露了"一次一问"对简单任务过度设计的反噬：

> "For simple tasks, batch questions. For complex tasks, keep one-at-a-time."

维护者裁决：**接受了 Adaptive questioning 的建议**——在探索项目上下文后做复杂度评估，简单任务允许批量提问。

**clear-mind 对应缺口**：当前 trigger-contract 有三态（direct / light / clear-mind），但一旦进入 clear-mind，就是全量 explore→plan→review，没有"复杂度够低就降级输出"的机制。你之前两次用 clear-mind（修 enloom、分析自己）都属于"信息已经足够"的场景，但都被推进了全流程。

## 2. 与 clear-mind 已有机制的对应地图

| Superpowers 机制 | clear-mind 已有对应 | 缺失什么 |
|---|---|---|
| Hypothesis-driven asking | Summary Confirmation Gate（被动标注） | 假设选项格式：把标注升级为 "A / B / C？" |
| Incremental validation | C4 Uncertain Items Summary（导航） | 主动确认：挑最关键项，用假设选项问 |
| Propose 2-3 approaches | askBQ B（三版问题） | **推演**：从 B.3 方向中挑一个，实际走一步 |
| Adaptive depth | trigger-contract 三态 triage | clear-mind 分支内的降级：信息充分时跳过全流程 |

## 3. 语义线索

- **核心声称位置**：superpowers SKILL.md 步骤 3-4（问 → 提案）的衔接 → 是 clear-mind plan → review 之间最关键的缺失
- **疑似概念混淆处**：clear-mind 的"反对一次一问"可能偷换了概念——它反对的是"无上下文的碎片提问"，但 superpowers 的"一次一问"是**带假设选项的、逐段验证的**，不是碎片化的
- **关键论证起点**：差异二（Incremental validation）是否与 clear-mind 的决策 #7 根本冲突？如果冲突不可调和 → 只能改进差异一/三/四；如果可以调和 → 可以引入某种形式的增量验证
