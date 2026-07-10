# Clear-Mind v0.5 设计规格 —— 单 pass 输出 + sub-agent 上下文隔离

日期：2026-07-01（2026-07-02 修订）
版本：v0.5 spec（设计锁定，待实现）
状态：两轮 clear-mind self-review 完成（askBQ 合并 + sub-agent 隔离），决策栈锁定

> **修订记录**：v0.5 设计源于 dogfood 暴露的三个痛点（废话文学 / askBQ 方向空洞 / 单窗口认知污染），经过两轮 clear-mind self-review 裁决（WORTH-IT × 2），最终锁定为两条核心架构变更。详细裁决见 `.clear-mind/2026-07-01-v0.5-askbq-merge/` 和 `.clear-mind/2026-07-01-v0.5-subagent-isolation/`。

---

## §0.5 2026-07-02 裁决修订（sub-agent 方向收窄）

> **触发**：2026-07-02 第三轮 clear-mink review（`.clear-mind/2026-07-02-clear-mind-todo-rethink/review.md`，CONDITIONAL）对 sub-agent 方向做了进一步收窄，本 spec 的部分决策需按此裁决降级标注。

**修订要点**：

| 原决策 | 2026-07-02 裁决后状态 | 影响 |
|---|---|---|
| D4（review 三框架 sub-agent 全量化，Phase 2） | **推迟**——本轮裁决要求 sub-agent 单独立项，MEP 3 只在 MEP 0-2（SSOT 对齐 + A-F 合并 dogfood）通过后才考虑 | §3 D4、§4.1 Phase 2、§8 Phase 2 交付清单不再预设全 9 角色 |
| §5 MoE 术语多样性（D5 锁定不可偏离） | **未背书**——2026-07-02 裁决未提及 MoE，不作为当前硬约束 | §5 整章标注为"待 dogfood 验证"，不作为 Phase 1 前置 |
| §8 Phase 1 交付（B+D 两角色 + 对照实验） | **保留**，但与 2026-07-02 MEP 3 对齐：先做 SSOT 对齐（MEP 0）+ A-F 合并（MEP 1）+ 同题 dogfood（MEP 2），sub-agent 实验在其后 | §8 Phase 1 前置条件增加 |
| 全 9 角色 prompt-assets（§4.2） | **不预设**——规模以 dogfood 结果为准，可能只保留 2-3 个高杠杆角色 | §4.2 目录树标注为"目标态，非当前交付" |

**推进顺序（2026-07-02 锁定）**：MEP 0 SSOT 对齐 → MEP 1 A-F 合并 + review 重定义 → MEP 2 同题 dogfood → MEP 3 sub-agent 2-3 角色实验（条件通过后）。跳过顺序则高风险。

> 下文 §1-§10 保留原始 2026-07-01 内容，读者需结合本节修订标注理解。

---

## §0 执行说明（给实现者读）

本 spec 定义 clear-mind v0.5 的两条核心架构变更：

1. **askBQ 全模块合并**：将 C/D/F 从 review 移回 plan，使 plan 一次输出完整 A-F
2. **sub-agent 上下文隔离**：为每个 askBQ 模块创建独立 prompt-assets 角色，主窗口编排调用

实现分两阶段：
- **Phase 1**：建 2-3 个最高杠杆角色（B + D），跑对照实验验证隔离价值
- **Phase 2**：全 6 角色资产化 + 主窗口装配逻辑 + review 侧跟进

所有锁定决策在 §3，不可偏离。建议用 enloom 跑 Phase 1。

---

## §1 一句话定义

v0.5 将 clear-mind 从"单 agent 串行指令集"重新架构为**轻量编排器 + 可插拔分析角色**。每个 askBQ 模块（A-F）由独立 sub-agent 运行、用不同术语体系编写 prompt 以最大化 MoE 路由多样性；主窗口做命题分发→结果收集→装配成单份 plan.md，用户看到的一次性输出不变。review 侧跟进后，feasibility / analogy / expansion 三框架同样 sub-agent 化。

---

## §2 设计动因（gap 诊断）

v0.4 的 dogfood（`.clear-mind/2026-07-01-clear-mind-self/`）暴露了三个结构性 gap：

### Gap 1：决策 #6 的"干净分离"创造了用户负担

决策 #6 将 askBQ 拆成两半——plan 只用 A/B/E，C/D/F 归 review。原始理由是"避免职责重叠"。

dogfood 暴露了问题：在单 agent 串行场景下，plan 和 review 是**同一个人在同一会话中**先后做两件事。拆分不增加独立性——只增加用户的拼读成本。用户需要读两份文件（plan.md + review.md）才能看到完整结论。用户的自由 askBQ prompt（A-F 全模块单 pass 输出）证明了：**一份文件给完，用户不觉得重，只觉得有用。**

### Gap 2：单窗口认知污染

即使合并了 A-F 全模块到单份 plan.md，生成过程仍然是单 agent 在**一个上下文窗口**内串行推理。前一个模块的推理路径会污染后一个模块：

- A 模块分析了"当前架构基本正确"→ B.3（升维破局版）自然倾向于"不需要推翻"
- D 模块的领域检索如果知道 C 模块已得出"这是 X 型问题"→ 检索方向被锚定

这不是输出格式的问题——是生成过程的认知污染。enloom 的 art_lab 经验已经证明：**dispatched worker 的输出比 in-context 推理更不容易被前序偏差污染。**

### Gap 3：MoE 路由的单一性

同一个 agent context 下的连续推理，token pattern 集中在少量相似路径上，可能反复路由到同一组 expert。如果不同角色用**不同的术语体系**（隐喻、动词、分析框架）编写 prompt，prompt embedding 的差异可以天然触发更分散的 MoE routing——获得更丰富的视角多样性。这不是工程优化，是 prompt engineering 在 MoE 场景下的杠杆。

---

## §3 锁定决策

| # | 决策 | 裁决来源 | 不可偏离 |
|---|------|---------|---------|
| **D1** | 推翻决策 #6——askBQ C/D/F 三个模块从 review 移回 plan，plan 一次输出完整 A-F | v0.5-askbq-merge review（WORTH-IT） | 是 |
| **D2** | review 角色重定义：从"独立裁决"变为"二次验证/应力测试"——对 plan 结论做边界验证，不做首次判断 | v0.5-askbq-merge review | 是 |
| **D3** | plan 的每个 askBQ 模块（A-F）由独立 sub-agent 运行，主窗口做编排和装配 | v0.5-subagent-isolation review（WORTH-IT） | 是 |
| **D4** | review 的 feasibility / analogy / expansion 三框架同样 sub-agent 化 | v0.5-subagent-isolation review | 否（Phase 2，等 Phase 1 验证后） |
| **D5** | 每个角色 prompt 用不同术语体系编写，最大化 MoE routing 多样性 | 用户输入 + 本 spec §5 | 是 |
| **D6** | 主窗口只做编排：命题分发→结果收集→装配成 plan.md / review.md。不做二次推理 | 设计结论 | 是 |
| **D7** | 用户看到的一次性输出不变（plan.md 完整落盘后用户才看），sub-agent 串行发生在背后 | 与决策 #7（whole-picture-first）一致 | 是 |
| **D8** | 不引入 enloom 的 Registry / Evidence Contract / Ownership Table——clear-mind 的 sub-agent 是分析角色，不是执行工人 | 边界决策 | 是 |
| **D9** | 分阶段实现：Phase 1 建 B+D 两个最高杠杆角色，跑对照实验；Pass 后 Phase 2 全部展开 | v0.5-subagent-isolation review | 否（顺序可调，但验证逻辑不可跳） |
| **D10** | 每个 sub-agent 只注入其角色需要的最小信息——不注入其他模块的完整输出，防止锚定 | v0.5-subagent-isolation review | 是 |

---

## §4 架构变更（v0.4 → v0.5）

### 4.1 运行模型

```
v0.4（单 agent 串行）:
  SKILL.md 指令流 → plan（A/B/E in-context）→ review（三框架 in-context）
  全部在同一上下文窗口内推理

v0.5（编排器 + 可插拔角色）:
  主窗口（编排器）
    ├─ Phase 1（plan 生成）
    │   ├─ [sub-agent] clarifier          → A 模块：意图与目标剖析
    │   ├─ [sub-agent] question-optimizer → B 模块：优化问题三版
    │   ├─ [sub-agent] domain-scanner     → C 模块：领域拓展问题
    │   ├─ [sub-agent] analogy-mapper     → D 模块：领域类似问题与结论
    │   ├─ [sub-agent] assumption-auditor → E 模块：隐含假设与缺失信息
    │   └─ [sub-agent] conclusion-drafter → F 模块：简单结论 + 评分
    │          ↓ 结果收集 + 一致性 scan + 装配
    │        plan.md（用户看到的完整输出）
    │
    └─ Phase 2（review 生成，等 Phase 1 验证后）
        ├─ [sub-agent] feasibility-scanner  → 4 维工程扫描
        ├─ [sub-agent] analogy-validator    → 3 条件类比闸门
        └─ [sub-agent] expansion-architect  → 主要矛盾 + MEP
               ↓ 结果收集 + verdict assembly
             review.md
```

### 4.2 文件结构变更

```
clear-mind-skill/
├── SKILL.md                    # 编排指令（~200 行，改描述 sub-agent 流程）
├── references/
│   ├── ...（现有文件，内容更新）
│   └── templates/
│       ├── plan.md             # 加 C/D/F 段 + 评分段
│       ├── review.md           # 加"二次验证"职责说明
│       └── ...
├── prompt-assets/              # ★ 新增：可插拔分析角色
│   ├── clarifier.md            # A：意图与目标剖析
│   ├── question-optimizer.md   # B：优化问题三版
│   ├── domain-scanner.md       # C：领域拓展问题
│   ├── analogy-mapper.md       # D：领域类似问题与结论
│   ├── assumption-auditor.md   # E：隐含假设与缺失信息
│   ├── conclusion-drafter.md   # F：简单结论 + 评分
│   ├── feasibility-scanner.md  # review 侧 · 4 维工程扫描
│   ├── analogy-validator.md    # review 侧 · 3 条件类比闸门
│   └── expansion-architect.md  # review 侧 · 主要矛盾 + MEP
└── examples/
    └── clear-mind-self-dogfood.md  # v0.4 已完成
```

### 4.3 数据流（单模块示例）

```
主窗口：用户原始诉求 = "我想做一个 X，但不确定…"

Step 1 · 派发 A 模块
  → sub-agent task: clarifier
  → 注入：{ 原问题原文, clarifier prompt 模板 }
  → 产出：{ 表层意图, 深层目标, 期望结果类型 }

Step 2 · 派发 B 模块
  → sub-agent task: question-optimizer
  → 注入：{ 原问题原文, A 的深层目标摘要（非全文）, question-optimizer prompt 模板 }
  → 产出：{ B.1 聚焦表层版, B.2 直击核心版, B.3 升维破局版, 方向推演 }

...（C/D/E/F 类似，各注入最小必要上下文）

Step 7 · 装配
  → 读全部 sub-agent 输出
  → 一致性 scan：A 的深层目标 vs B.2 的对齐度、D 的结论 vs F 的评分一致性
  → 标注矛盾（不强行缝合）
  → 按 plan.md 模板装配
  → 落盘 plan.md
```

---

## §5 MoE 感知的角色 prompt 设计规范

### 5.1 设计原则

每个角色的 prompt 使用**不同的术语体系**来描述同类任务。目的不是 style，是让 prompt embedding 最大化差异→触发更分散的 MoE routing→获得更丰富的视角多样性。

### 5.2 术语映射表

| 角色 | 模块 | 不用 | 改用 | 隐喻基调 |
|------|------|------|------|---------|
| clarifier | A | 分析、诉求、意图 | surface hidden intent, reverse-engineer the ask, peel the stated goal | 侦探/考古 |
| question-optimizer | B | 优化、问题、改问法 | reframe the tension, find the sharpest edge version, collapse to primary contradiction | 刀具/刃 |
| domain-scanner | C | 领域、拓展、迁移 | map the adjacent territory, port the tension to another domain, cross-pollinate | 地图/跨界 |
| analogy-mapper | D | 类似、结论、共识 | what have others already figured out, scavenge prior art, map the isomorphic pattern | 考古/盗墓 |
| assumption-auditor | E | 假设、前提、检查 | hunt the unspoken premise, what must be true for this to hold, stress the silent foundation | 爆破/审计 |
| conclusion-drafter | F | 结论、评分、总结 | triangulate the signals into a verdict, calibrate question sharpness, name the primary tension | 三角测量/校准 |
| feasibility-scanner | review-1 | 可行、检查、风险 | stress the architecture to failure, find the first crack, boundary-load the claim | 压力测试/裂纹 |
| analogy-validator | review-2 | 类比、映射、迁移 | is this a real analogy or a surface match, gate the isomorphism, hunt the false-friend | 闸门/滤网 |
| expansion-architect | review-3 | 拓展、矛盾、MEP | identify the load-bearing contradiction, what's the smallest true thing to build first, collapse to leverage | 结构/杠杆 |

### 5.3 角色 prompt 模板结构

每个 `prompt-assets/<role>.md` 遵循统一骨架：

```markdown
# <Role Name>

## Purpose（用该角色的术语体系写）
<一句话，用 §5.2 的隐喻基调>

## Input
- 原问题原文
- <该角色特定的最小上下文注入，如 A 的摘要>

## How to Work
<分析步骤，用该角色的术语体系写>

## Output Format
<结构化模板，方便主窗口解析和装配>

## Constraints
- 不向用户提问。不要求补充信息。
- 信息不足时标注"可能"或"不足以判断"。
- 输出只含本模块负责的内容，不越界。
```

### 5.4 验证标准（MoE 多样性）

Phase 1 对照实验的验证维度：

| 维度 | 测量方式 |
|------|---------|
| B.3 原创性 | 独立评分（1-5）——升维破局版是否提出了单 agent 模式不会想到的框架 |
| D 检索广度 | 领域数量 × 每个领域的结论特异性——是否覆盖了非显而易见的领域 |
| 措辞多样性 | 角色输出中的动词/隐喻与角色 prompt 基调的一致性——是否真的"拿到了不同的词典" |

---

## §6 与现有组件的兼容性

### 保留不变
- **Landing Discipline**（4 闸门）：explore/plan/review 的落盘纪律不变
- **一次性输出节奏**（决策 #7）：用户仍看到完整 plan.md 后才交互，只是生成方式变了
- **三态裁决**（WORTH-IT / CONDITIONAL / KILL-OR-REFRAME）：语义不变
- **文件协议**（`.clear-mind/<project>/`）：不变

### 仅修改
- **SKILL.md**：编排指令从"你该怎么做 A/B/E"改为"调用这些 sub-agent 角色，收集结果，按模板装配"
- **askbq-framework.md**：模块归属表 A/B/E → A-F；加角色 prompt 设计规范引用
- **plan-method.md**：范围声明 A/B/E → A-F；加 sub-agent 编排流程
- **review-method.md**：§2 边界重写；"独立编写"→"二次验证/应力测试"
- **templates/plan.md**：加 C/D/F 段 + 评分段
- **templates/review.md**：加"二次验证"职责说明

### 新增
- **prompt-assets/（9 个角色文件）**：Phase 1 先建 2-3 个，Phase 2 补全
- **可能新增 `templates/score.md`**：评分维度参考表

---

## §7 风险与降级

| 风险 | 概率 | 降级方案 |
|------|------|---------|
| sub-agent 隔离后产出空心（信息注入不足） | 中 | 增大注入集——这是 Phase 1 对照实验的核心验证目标 |
| 装配逻辑出错（sub-agent 输出格式不统一） | 低 | 角色 prompt 都定义固定 Output Format，主窗口做格式校验；失败则退回重跑 |
| 延迟过长（6 串行 × 10s = 60s+） | 中 | Phase 2 改为 B/C/D 并行派发，总延迟降至 20-30s |
| 隔离后 plan.md 内部自相矛盾（A 说 X，B 围绕 Y） | 中 | 主窗口装配时做一致性 scan，标注矛盾不缝合 |
| MoE 路由差异效果不显著 | 低 | 即使 MoE 效应不成立，角色 prompt 的术语多样性对**人类维护者**也有独立价值（清晰的角色边界） |

---

## §8 交付清单

### Phase 1（验证隔离价值）

| # | 产出 | 类型 | 验证目标 |
|---|------|------|---------|
| 1 | `prompt-assets/clarifier.md` | 新文件 | A 模块独立运行质量 |
| 2 | `prompt-assets/question-optimizer.md` | 新文件 | B 在隔离后的 B.3 原创性 |
| 3 | `prompt-assets/analogy-mapper.md` | 新文件 | D 隔离后的检索广度 |
| 4 | 对照实验（同一问题 × 隔离 vs 串行） | 验证 | 主要矛盾是否真实存在 |
| 5 | 实验报告（含 B.3 原创性 / D 广度 / 措辞多样性评分） | 验证 | Phase 2 的 go / no-go |

### Phase 2（全量展开，Phase 1 Pass 后）

| # | 产出 | 类型 |
|---|------|------|
| 6 | `prompt-assets/domain-scanner.md` | 新文件（C） |
| 7 | `prompt-assets/assumption-auditor.md` | 新文件（E） |
| 8 | `prompt-assets/conclusion-drafter.md` | 新文件（F） |
| 9 | `templates/plan.md`（加 C/D/F 段 + 评分段） | 编辑 |
| 10 | `askbq-framework.md`（模块归属表 + 评分细则） | 编辑 |
| 11 | `plan-method.md`（范围声明 + sub-agent 编排流程） | 编辑 |
| 12 | `SKILL.md`（编排指令改写） | 编辑 |
| 13 | `templates/review.md`（"二次验证"职责） | 编辑 |
| 14 | `review-method.md`（§2 边界重写） | 编辑 |
| 15 | `prompt-assets/feasibility-scanner.md` | 新文件（review-1） |
| 16 | `prompt-assets/analogy-validator.md` | 新文件（review-2） |
| 17 | `prompt-assets/expansion-architect.md` | 新文件（review-3） |
| 18 | 并行调度优化 | 编辑（SKILL.md） |

---

## §9 哲学锚点

v0.5 的架构变更背后有一条一致的线索：

- **v0.1-0.3**：把"想清楚再说"变成结构化流程（plan→review 两阶段）
- **v0.4**：让流程自我感知（自适应短路——"信息够就不跑"）
- **v0.5**：让流程内部获得认知独立性（sub-agent 隔离——"每个视角不被其他视角污染"）

这不是功能的堆叠。每一步都在解决同一条线的更深处：**怎样在不动手之前，把问题想得更干净。** v0.1-0.3 解决了"想没想"（有流程），v0.4 解决了"该不该想"（信息够就不想），v0.5 解决"想得够不够独立"（每个视角在自己的窗口里想）。

MoE-aware prompt 设计是这条线的自然延伸——如果"想得更干净"的瓶颈之一是模型内部的 routing bias，那就用 prompt diversity 去撬开更多 expert。

---

## §10 阅读清单

| 文档 | 位置 | 用途 |
|------|------|------|
| v0.5 askBQ 合并 plan | `.clear-mind/2026-07-01-v0.5-askbq-merge/plan.md` | D1/D2 的完整推理 |
| v0.5 askBQ 合并 review | `.clear-mind/2026-07-01-v0.5-askbq-merge/review.md` | D1/D2 的裁决依据 |
| v0.5 sub-agent 隔离 plan | `.clear-mind/2026-07-01-v0.5-subagent-isolation/plan.md` | D3-D10 的完整推理 |
| v0.5 sub-agent 隔离 review | `.clear-mind/2026-07-01-v0.5-subagent-isolation/review.md` | D3-D10 的裁决依据 |
| v0.4 dogfood worked example | `clear-mind-skill/references/examples/clear-mind-self-dogfood.md` | v0.5 设计起因的实证来源 |
| v0.1 设计 spec | `design/2026-06-30-clear-mind-v0.1-design.md` | 原始决策栈（含决策 #6 的原始理由） |
| v0.3 优化 spec | `design/2026-07-01-clear-mind-v0.3-optimization-design.md` | 评审后优先级表（v0.5 继承的修复项） |
