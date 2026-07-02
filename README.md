# Clear-Mind

> A pre-stage clarification + solution-adjudication skill that sits *before* Enloom.
> enloom 的前置阶段——澄清真正诉求 + 裁决方案值不值得做。

Clear-Mind is an **optional phase -1** that runs before [Enloom](../enloom/). Where Enloom orchestrates *how to execute complex work well*, Clear-Mind decides *whether the work is worth doing at all and in which direction*——before any commitment. It is one skill with two internal stages: `plan`（诉求 / 第一性原理 / askBQ A-F）→ `review`（可行性 / 他山之石 / 拓展 → 三态裁决，二次验证）.

Clear-Mind 是 [Enloom](../enloom/) 的**可选前置阶段（phase -1）**。Enloom 解决"怎么把复杂活儿做扎实",Clear-Mind 解决"在动手前,这事到底要不要做、做哪个方向"。一个 skill,内部 `plan → review` 两阶段,产出落盘到 `.clear-mind/<project>/`,通过文件约定被 enloom 的 Orient 自然读入。

> Clear-Mind is **not a hard gate**——enloom's triage only *suggests* running Clear-Mind first, never *forces* it. Either skill can run independently.
> Clear-Mind **不是硬闸门**——enloom 的 triage 只会*建议*先跑 Clear-Mind,不会*强制*。两个 skill 都可独立运行。

---

## Status · 状态

**v0.5 SSOT 对齐 + dogfood 通过**（2026-07-02）—— askBQ A-F 合并（决策 #6 推翻）+ review 重定义为二次验证/应力测试，已落地到 skill 包（9 文件编辑）。用 animist-agents 真实题目跑了一轮完整 `explore → plan(A-F) → review(二次验证)` dogfood，验证：plan 拼读成本下降（A-F 单文件）、review 不复读（产出 plan 没有的增量）。详见 `.clear-mind/2026-07-02-clear-mind-todo-rethink/review.md`（CONDITIONAL 裁决）和 `../animist-agents/.clear-mind/2026-07-02-animist-dogfood/`（dogfood 产物）。

### v0.5 SSOT 对齐（2026-07-02 · MEP 0+1+2）

**v0.5 D1/D2 已落地** —— 基于 2026-07-02 review（CONDITIONAL）的硬条件 H1，先重建 SSOT 再做功能方向：
- ✅ **MEP 0 SSOT 对齐审计** —— 三层漂移识别（installed skill 停 v0.4 / v0.5 spec 超前 / 术语不一致），10 个冲突点定位
- ✅ **MEP 1 A-F 合并 + review 重定义** —— 9 文件编辑落地：plan 输出全 A-F、review 改为二次验证/应力测试、决策 #6 标记推翻但保留溯源、honest-limitations X.1 重写、self-dogfood example 加 v0.4 历史标注、v0.5 spec 加 2026-07-02 修订（收窄 sub-agent 范围）
- ✅ **MEP 2 同题 dogfood** —— animist-agents 真实题目跑完整流程，验证 A-F 拼读成本下降 + review 二次验证不复读

**grep 闸门通过**：v0.4 的「plan 只用 A/B/E」「review 独立编写」作为当前规则零命中；A-F / 二次验证正向声明覆盖 8 文件。

### v0.5 设计（2026-07-01 锁定，2026-07-02 修订）

基于 dogfood 暴露的三个痛点（废话文学 / askBQ 方向空洞 / 单窗口认知污染），经两轮 self-review 锁定两条核心架构变更：

1. **askBQ 全模块合并**（D1/D2，已落地）—— 推翻决策 #6，C/D/F 从 review 移回 plan，一次输出完整 A-F；review 改为二次验证/应力测试
2. **sub-agent 上下文隔离**（D3-D10，**条件性推进**）—— 2026-07-02 裁决收窄：只先做 2-3 个高杠杆角色（B question-optimizer / D analogy-mapper），不预设全 9 角色；MoE 术语多样性未背书，待 dogfood。前置条件：MEP 0-2 通过（已满足）

设计 spec：[design/2026-07-01-clear-mind-v0.5-subagent-design.md](design/2026-07-01-clear-mind-v0.5-subagent-design.md)（含 §0.5 2026-07-02 裁决修订）。

**剩余待办**：
- [x] **[MEP 0] SSOT 对齐审计** —— 三层漂移识别完成
- [x] **[MEP 1] A-F 合并 + review 重定义** —— 9 文件编辑落地
- [x] **[MEP 2] 同题 dogfood** —— animist-agents 验证通过
- [ ] **[MEP 3] sub-agent 2-3 角色实验** —— 条件通过后：建 B/D 角色 + state packet + 对照实验（见 v0.5 spec §8 Phase 1）
- [ ] **[方案 C] 假设确认门** —— 等有使用信号后再裁决

### 历史版本

- **v0.4**（2026-07-01）：自适应短路 + askBQ 方向推演
- **v0.3**（2026-07-01）：落盘闸门 / 诚实盲区 / 不确定项摘要 / 上下文预算 / 模式简化 / Glossary 同步
- **v0.2**（2026-06-30）：explore 独立前置阶段
- **v0.1**（2026-06-30）：文档层完成

**设计 spec**：
- v0.5 sub-agent：[design/2026-07-01-clear-mind-v0.5-subagent-design.md](design/2026-07-01-clear-mind-v0.5-subagent-design.md)（§3 十决策锁定 / §5 MoE-aware prompt 规范 / §8 两阶段交付）。
- v0.3 优化：[design/2026-07-01-clear-mind-v0.3-optimization-design.md](design/2026-07-01-clear-mind-v0.3-optimization-design.md)（8+2 局限诊断 / 评审裁决 / 优先级表）。
- v0.2 explore：[design/2026-06-30-clear-mind-v0.2-explore-design.md](design/2026-06-30-clear-mind-v0.2-explore-design.md)（§3 八决策锁定 / §13 自审通过）。
- v0.1：[design/2026-06-30-clear-mind-v0.1-design.md](design/2026-06-30-clear-mind-v0.1-design.md)（含完整的锁定决策栈、技能包结构、透镜归属、哲学底色、reading list、TDD 起步法）。

**可运行 skill 包**：[clear-mind-skill/](clear-mind-skill/)。

---

## How it works · 阶段流

```
                              (可选)
clear-mind:   explore   ──→   plan     →   review
             (phase -2)      (phase -1)    (phase 0 裁决)

explore 内部(三阶段,镜像 auto-research DAG):
  prepare  → 归一化诉求 + 信源优先级 + 搜索策略生成 + 检测读 wiki   →  explore-prep.md
  gather   → 双模式收集 4 信源(enloom 并行 / 内联降级)            →  gather-summary.md
  synthesize → 结合知识库 orient + 语义线索 + 信息充分度判断       →  explore.md ★

Stage 1 · plan    →  诉求 + 第一性原理 + askBQ(A-F)  →  .clear-mind/<proj>/plan.md
Stage 2 · review  →  可行性 + 他山之石 + 拓展         →  .clear-mind/<proj>/review.md
                  (对 plan 结论做二次验证/应力测试 → 三态裁决: WORTH-IT / CONDITIONAL / KILL-OR-REFRAME)
```

- **explore**（可选前置）：在 plan/review 之前预处理多源材料（本地一手 / 现有 wiki / Web / LLM 内置），产出 `explore.md` 让下游「拿着真实材料而非训练印象」下判断。**不做裁决**，只产材料 + 语义线索 + 充分度（充分/部分/不足）。不跑时 plan 内联做最小调查（v0.1 兼容）。
- **plan**：一次性输出完整 askBQ A-F 六模块（诉求剖析 / 优化问题 / 领域拓展 / 领域类似 / 隐含假设 / 结论评分），不中途打断用户;输出后用户补充细节、多维度选择。v0.5 起 C/D/F 从 review 移回 plan，用户一份文件看完全貌。
- **review**：对 plan 的 A-F 结论做**二次验证/应力测试**（v0.5 重定义）——边界验证、假类比猎杀、主要矛盾应力测试，以三态裁决收尾。不做首次裁决（plan 的 F 模块已给），增量在于「指出 plan 结论在哪里站不住、在哪里需要加条件」。
- **节奏哲学**:看全才有想法——明确反对 superpowers 的"一次一问",偏好"一次性输出 → 用户下钻确认"。

---

## Philosophy · 哲学底色

借 aolun 的方法论与哲学（调查优先 / 抓主要矛盾 / 实践→认识→再实践 / 破中有立）,弃其攻击语气。详见 spec §10。

---

## Relationship to Enloom · 与 enloom 的关系

```
clear-mind  →  enloom
(phase -1)     (phase 0-6)
```

- **文件即接口**:Clear-Mind 产物在 `.clear-mind/`,enloom 产物在 `.enloom/`,互不侵入内部。
- **条件前置**:enloom 的 triage 在判定为新想法时建议先跑 Clear-Mind,但不强制。
- **正交**:任一 skill 可独立运行。

详见 spec §5（接口）、§6（衔接）。
