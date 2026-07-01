# Clear-Mind

> A pre-stage clarification + solution-adjudication skill that sits *before* Enloom.
> enloom 的前置阶段——澄清真正诉求 + 裁决方案值不值得做。

Clear-Mind is an **optional phase -1** that runs before [Enloom](../enloom/). Where Enloom orchestrates *how to execute complex work well*, Clear-Mind decides *whether the work is worth doing at all and in which direction*——before any commitment. It is one skill with two internal stages: `plan`（诉求 / 第一性原理 / askBQ）→ `review`（可行性 / 他山之石 / 拓展 → 三态裁决）.

Clear-Mind 是 [Enloom](../enloom/) 的**可选前置阶段（phase -1）**。Enloom 解决"怎么把复杂活儿做扎实",Clear-Mind 解决"在动手前,这事到底要不要做、做哪个方向"。一个 skill,内部 `plan → review` 两阶段,产出落盘到 `.clear-mind/<project>/`,通过文件约定被 enloom 的 Orient 自然读入。

> Clear-Mind is **not a hard gate**——enloom's triage only *suggests* running Clear-Mind first, never *forces* it. Either skill can run independently.
> Clear-Mind **不是硬闸门**——enloom 的 triage 只会*建议*先跑 Clear-Mind,不会*强制*。两个 skill 都可独立运行。

---

## Status · 状态

**v0.3 优化阶段完成**（2026-07-01）—— 基于 dev-wiki 160 页面交叉评估，8+2 条局限经评审裁决后，6 项结构性改进已落地到安装 skill 包（C1 落盘闸门 / X2 诚实盲区 / C4 不确定项摘要 / C8 上下文预算 / C6 模式简化 / Glossary 同步）。Changelog 见 [design/2026-07-01-clear-mind-v0.3-optimization-design.md](design/2026-07-01-clear-mind-v0.3-optimization-design.md)。**v0.2 explore 阶段**（2026-06-30）新增 explore 独立前置阶段，3 新 reference + 1 新 template + 4 处编辑，用 enloom 生命周期交付。下一步:方案 A+B 落地 → dogfood → prompt-assets/evals → 全局安装。

### v0.3 优化（2026-07-01 · 基于 dev-wiki 交叉评估 + 外部 review）

**v0.3 已完成** —— 6 项结构性改进已落地到安装的 skill 包：
- ✅ C1 · 落盘闸门（Landing Discipline）—— 修复 enloom v0.3 同款 bug（agent 可一次磁盘不碰声称完成）
- ✅ X2 · honest-limitations.md 盲区声明（角色隔离 / 一次性输出 / 下游不读）
- ✅ C4 · 不确定项摘要（Uncertain Items Summary）—— 三份模板顶部导航
- ✅ C8 · 上下文预算自律（Reading Budget）—— 三份模板 + 三份 method
- ✅ C6 · explore 模式选择简化（用户显式要求 → A，其他 → B）
- ✅ Glossary 术语同步（Landing Discipline / Gate / Reading Budget / Honest Limitations）

**v0.4 已完成（2026-07-01）** —— 自 dogfood 暴露了"废话文学"和"askBQ 方向未推进"两个痛点，先跑 clear-mind self-review（`.clear-mind/2026-07-01-clear-mind-self/` 完整 explore/plan/review），再调研 superpowers 等 5 个来源，裁定两项轻量优化（方案 A+B）：自适应短路 + askBQ 方向推演。用 enloom 生命周期交付（3/3 worker PASS），已落地到 `clear-mind-skill/`。

**v0.5 设计锁定（2026-07-01）** —— 基于 dogfood 暴露的第三个痛点（单窗口认知污染），经过两轮 clear-mind self-review（askBQ 合并 + sub-agent 隔离），锁定两条核心架构变更：
1. **askBQ 全模块合并**：推翻决策 #6，C/D/F 从 review 移回 plan，一次输出完整 A-F
2. **sub-agent 上下文隔离**：每个 askBQ 模块由独立 sub-agent 运行，不同术语体系编写 prompt 以最大化 MoE routing 多样性，主窗口只做编排与装配

设计 spec：[design/2026-07-01-clear-mind-v0.5-subagent-design.md](design/2026-07-01-clear-mind-v0.5-subagent-design.md)（10 条锁定决策 / 两阶段交付 / MoE-aware prompt 规范）。**下一步：Phase 1 建 B+D 角色跑对照实验，验证隔离价值。**

**剩余待办**：
- [x] **[worked example] 提炼范式案例** —— `clear-mind-skill/references/examples/clear-mind-self-dogfood.md`
- [ ] **[v0.5 Phase 1] 建 B/D 两个最高杠杆角色 + 对照实验** —— 见 v0.5 spec §8
- [ ] **[方案 C] 假设确认门** —— 等有使用信号后再裁决

**v0.1 文档层完成**（2026-06-30）—— `clear-mind-skill/SKILL.md` + `references/`（12 文件）已用 enloom 生命周期（并行 worker 蒸馏 + control 串行收口）交付,纯文档,镜像 enloom 自己的 v0.1 起点。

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
