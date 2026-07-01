# Clear-Mind

> A pre-stage clarification + solution-adjudication skill that sits *before* Enloom.
> enloom 的前置阶段——澄清真正诉求 + 裁决方案值不值得做。

Clear-Mind is an **optional phase -1** that runs before [Enloom](../enloom/). Where Enloom orchestrates *how to execute complex work well*, Clear-Mind decides *whether the work is worth doing at all and in which direction*——before any commitment. It is one skill with two internal stages: `plan`（诉求 / 第一性原理 / askBQ）→ `review`（可行性 / 他山之石 / 拓展 → 三态裁决）.

Clear-Mind 是 [Enloom](../enloom/) 的**可选前置阶段（phase -1）**。Enloom 解决"怎么把复杂活儿做扎实",Clear-Mind 解决"在动手前,这事到底要不要做、做哪个方向"。一个 skill,内部 `plan → review` 两阶段,产出落盘到 `.clear-mind/<project>/`,通过文件约定被 enloom 的 Orient 自然读入。

> Clear-Mind is **not a hard gate**——enloom's triage only *suggests* running Clear-Mind first, never *forces* it. Either skill can run independently.
> Clear-Mind **不是硬闸门**——enloom 的 triage 只会*建议*先跑 Clear-Mind,不会*强制*。两个 skill 都可独立运行。

---

## Status · 状态

**v0.2 explore 阶段完成**（2026-06-30）—— 新增 **explore 独立前置阶段**（auto-research 前置）：3 新 reference（`explore-method` / `source-priority` / `search-strategy`）+ 1 新 template（`templates/explore.md`）+ 4 处外科手术式编辑（`SKILL.md` / `plan-method` §0 / `trigger-contract` / `glossary`），把 v0.1 plan-method §0 那条「调查优先」一行纪律升级为独立、结构化、可复用的前置阶段。用 enloom 生命周期交付（并行 4 worker 蒸馏 + control 串行收口），grounded 在真实源（aolun-ground / aolun-prepare-docs / pi-sdk DAG）。下一步:enloom-side §6 衔接 → prompt-assets/evals → dogfood → 全局安装到 `~/.agents/skills/clear-mind/`。

### 下一步待办（2026-07-01 · 外部 review + dogfood）

来自对 enloom × clear-mind 组合的外部 review，已核实为真漂移。clear-mind 当前成熟度判断为 **CONDITIONAL**（方法论完整，但缺真实 dogfood / worked example / eval 级验证，弱于 enloom）。

- [ ] **[文档·路径漂移] `explore-method.md` 的 enloom runs 路径修正** —— 现状：`explore-method.md:104` 仍写「落在 `.enloom/runs/`」，而 enloom v0.4 后实际结构是 `.enloom/<project>/runs/`（项目级命名空间）。第 49/107 行「那是 enloom 自己的 runs 目录」也是同一旧认知。修法：改成 `.enloom/<project>/runs/`，与 enloom v0.4+ 落盘契约对齐。
- [ ] **[成熟度·dogfood] 跑一次真实提案，落 `explore.md` / `plan.md` / `review.md`，提炼 worked example** —— 现状：clear-mind 方法论强，但缺像 enloom 那样从真实 dogfood 沉淀的 worked example，也缺 trigger/decision eval 证据。修法：拿一个真实提案实跑 explore→plan→review 全流程，从结果提炼首份 worked example（参考 enloom 的 `art-lab-worked-example.md` 范式）。**建议作为独立 session 实跑**，不夹在文档任务里。

**v0.1 文档层完成**（2026-06-30）—— `clear-mind-skill/SKILL.md` + `references/`（12 文件）已用 enloom 生命周期（并行 worker 蒸馏 + control 串行收口）交付,纯文档,镜像 enloom 自己的 v0.1 起点。

**设计 spec**：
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

Stage 1 · plan    →  诉求 + 第一性原理 + askBQ     →  .clear-mind/<proj>/plan.md
Stage 2 · review  →  可行性 + 他山之石 + 拓展       →  .clear-mind/<proj>/review.md
                                                       (三态裁决: WORTH-IT / CONDITIONAL / KILL-OR-REFRAME)
```

- **explore**（可选前置）：在 plan/review 之前预处理多源材料（本地一手 / 现有 wiki / Web / LLM 内置），产出 `explore.md` 让下游「拿着真实材料而非训练印象」下判断。**不做裁决**，只产材料 + 语义线索 + 信息充分度（充分/部分/不足）。不跑时 plan 内联做最小调查（v0.1 兼容）。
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
