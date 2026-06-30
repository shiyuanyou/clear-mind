# Clear-Mind

> A pre-stage clarification + solution-adjudication skill that sits *before* Enloom.
> enloom 的前置阶段——澄清真正诉求 + 裁决方案值不值得做。

Clear-Mind is an **optional phase -1** that runs before [Enloom](../enloom/). Where Enloom orchestrates *how to execute complex work well*, Clear-Mind decides *whether the work is worth doing at all and in which direction*——before any commitment. It is one skill with two internal stages: `plan`（诉求 / 第一性原理 / askBQ）→ `review`（可行性 / 他山之石 / 拓展 → 三态裁决）.

Clear-Mind 是 [Enloom](../enloom/) 的**可选前置阶段（phase -1）**。Enloom 解决"怎么把复杂活儿做扎实",Clear-Mind 解决"在动手前,这事到底要不要做、做哪个方向"。一个 skill,内部 `plan → review` 两阶段,产出落盘到 `.clear-mind/<project>/`,通过文件约定被 enloom 的 Orient 自然读入。

> Clear-Mind is **not a hard gate**——enloom's triage only *suggests* running Clear-Mind first, never *forces* it. Either skill can run independently.
> Clear-Mind **不是硬闸门**——enloom 的 triage 只会*建议*先跑 Clear-Mind,不会*强制*。两个 skill 都可独立运行。

---

## Status · 状态

**v0.1 设计中** —— 设计 spec 已完成（brainstorming 8 轮确认），尚未实现 SKILL.md / references / prompt-assets / evals。后续将用 enloom 跑完实现流程。

**设计 spec**：[design/2026-06-30-clear-mind-v0.1-design.md](design/2026-06-30-clear-mind-v0.1-design.md)（含完整的锁定决策栈、技能包结构、透镜归属、哲学底色、reading list、TDD 起步法）。

---

## How it works · 两阶段

```
Stage 1 · plan    →  诉求 + 第一性原理 + askBQ     →  .clear-mind/<proj>/plan.md
Stage 2 · review  →  可行性 + 他山之石 + 拓展       →  .clear-mind/<proj>/review.md
                                                       (三态裁决: WORTH-IT / CONDITIONAL / KILL-OR-REFRAME)
```

- **plan**：一次性输出完整的诉求剖析 + 优化问题 + 隐含假设（askBQ 引擎），不中途打断用户;输出后用户补充细节、多维度选择。
- **review**：一次性输出可行性（4 维工程框架）+ 他山之石（3 条件结构相似性闸门）+ 拓展（最小有效实践 MEP）,以三态裁决收尾。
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
