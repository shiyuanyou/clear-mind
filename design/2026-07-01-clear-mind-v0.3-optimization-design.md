# Clear-Mind v0.3 优化设计规格

日期：2026-07-01
版本：v0.3 spec（评审裁决版——已合并 2026-07-01 评审）
状态：评审完成——逐条裁决标记 ✅采纳 / 🟡降级澄清 / ⏸️推迟 / ❌不做，优先级表已重排

> **修订记录**：
> - 初稿：基于 dev-wiki 160 页面知识库交叉评估，诊断局限 + 给出优化方向。共 8 条建议 + 2 条交叉局限。clear-mind 当前比 enloom 晚一个版本代际（v0.2 刚完成 explore 阶段），本次优化有结构性补课性质。
> - **评审版（本次）**：对照 clear-mind-skill/ 实现做行级核查。关键变化：**C1 吸收 C3 和 C5**（三者同病同方，不再单列）；**C2 前提纠正并大幅降级**（A/B/E 已自包含，C/D/F 按设计不该补）；**C8 高→中-低**（写作自律，非结构性缺陷）；**C7 推迟到 dogfood**（worked example 是验证产物，不是设计产物）；X1 归 Non-Goals。

---

## 0. 给 brainstorming / enloom 的执行说明

本 spec 是 v0.3 的**诊断输入**，不是锁定设计。建议路径：

1. **brainstorming** 先逐条确认（按本文 §6 评审后优先级表），锁定决策栈
2. **enloom triage** 后进入生命周期执行。建议优先用 enloom 跑这次开发（dogfood）
3. clear-mind 当前状态：v0.1 文档层完成、v0.2 explore 阶段完成、**prompt-assets 尚未提炼、evals 尚未建立、尚未全局安装**。本 spec 的优化建议应与这些待完成项统一规划

**本 spec 已完成交叉评估，所引 wiki 概念页均为 dev-wiki 已编译页面。**

---

## 0.A. 评审 meta-observation（理解全部裁决的前提）

初稿的诊断框架来自 **dev-wiki 交叉评估**，而该 wiki 沉淀自 **art_lab 31 批 ingest 流水线**——一个真实的、大批量、多 sub-agent 并行的场景。但 clear-mind **当前在单 agent 串行模式下运行**（explore 模式 A 的 enloom dispatch 基本不触发，默认走模式 B 内联）。

这造成一个**系统性偏差**：初稿把"大规模并行流水线的教训"移植到"尚未达到那个规模的 skill"上。因此凡是针对**文档完整性 / 闸门机械化 / 诚实盲区**的建议（C1、X2）与规模无关，是真正的结构性补课，应优先；凡是被套用了并行场景框架的建议，需重新定性。同 enloom v0.5 评审 meta-observation。

另一条评审前提：clear-mind 的设计 rigor 很高（v0.1 十条锁定决策、v0.2 八条），但它**缺一个重要环节——被实跑诊断**。enloom v0.3→v0.4 的所有变化全是 art_lab 实跑暴露的。clear-mind 还未经历过一次"从真实提案到三态裁决"的完整演练。dev-wiki 的教训提供了一条"代偿验证路径"——不需要等 clear-mind 自己跑才发现这些问题。

---

## 1. 一句话定义

v0.3 修 clear-mind 的局限。评审后聚焦：**落盘闸门（C1，吸收 C3/C5）+ 诚实盲区声明（X2）+ 若干低成本对齐**（C4/C6/C8）；C2 因前提纠正大幅降级；C7 推迟到 dogfood；X1 归 Non-Goals。

---

## 2. 诊断背景

clear-mind 的设计 rigor 很高——v0.1 经过 brainstorming 10 条锁定决策、v0.2 explore 经过 8 条锁定决策、methodology 哲学层扎实。但它缺少一个重要环节：**被实跑诊断**。enloom v0.3→v0.4 的所有变化全是 art_lab 实跑暴露的（`tasks/``runs/` 全空、命名空间冲突、铁律缺机械闸门）。clear-mind 还未经历过一次"从真实提案到三态裁决"的完整演练。

dev-wiki 的知识积累（[[落盘时序契约]]、[[闸门前置]]、[[上下文工程]]、[[子任务计不可信]]）恰好提供了一条"代偿验证路径"——不需要等 clear-mind 自己跑才发现这些问题，wiki 中 enloom 的教训直接可迁移。

---

## 3. 8 条局限与优化建议（含评审裁决）

### C1 · 缺落盘闸门——对标 enloom v0.4 的 Landing Contract（吸收 C3、C5）

**评审裁决：✅ 采纳，本轮第一优先级。C3 和 C5 不再单列——三者同病同方，并入 C1 一并实现**

**现状**：评审通读 SKILL.md / plan-method / review-method / explore-method，**确认没有任何机械闸门**。SKILL.md 描述了 plan→review 的阶段流及产物应落盘到 `.clear-mind/<project>/plan.md` 和 `review.md`（SKILL.md:108-124 File Protocol 段），但全是"应落盘"的文字描述，无任何"必须落盘否则不准过"的检查。一个 agent 可以"跑完"两个阶段一次磁盘不碰——这恰好是 enloom v0.3 在 art_lab 实跑中暴露的核心缺陷。

**C3 的现状（并入此处）**：plan-method §0（`plan-method.md:13`）"若 `.clear-mind/<proj>/explore.md` 存在，先读它"——一行文字纪律，不落盘、不被检查。

**C5 的现状（并入此处）**：review-method §4.3（`review-method.md:57-66`）规范很强（"没有 reframing 方向的 KILL 不成立——回炉重想"），`templates/review.md:64-68` 有 `reframing 方向(破中有立,必填)` 字段，**但无出口机械检查** reframing 段是否真含至少一个方向语句。

**wiki 依据**：[[落盘时序契约]]——"模板存在但'何时写、写进哪个文件'从未命令化。agent 可全程在上下文里'走完'阶段，一次磁盘不碰。" [[闸门前置]]——"修复成本 ≈ 10× 预防成本。"

**建议**：为 clear-mind 加最小落盘闸门表（只 4 个，不是 enloom 那种全 7 Stage 的）：

| Stage | 入口闸门 | 出口闸门 |
|-------|---------|---------|
| **explore**（可选） | 无（或用户显式触发） | `explore.md` 存在（若 prepare/gather 有中间产物则 `explore-prep.md` + `gather-summary.md` 可选检查） |
| **plan**（Stage 1） | **若 `.clear-mind/<proj>/explore.md` 存在 → 必须先读它（原 C3）**；plan.md 开头应引用 explore.md 的信息充分度判断 | `plan.md` 存在 |
| **review**（Stage 2） | `plan.md` 存在（若独立跑 review 则跳过此项） | `review.md` 存在 + verdict 段含 WORTH-IT / CONDITIONAL / KILL-OR-REFRAME 之一 + **若 verdict=KILL-OR-REFRAME 则 reframing 段非空且句子数 ≥1（原 C5）** |

执行规则（对标 enloom 双保险，但用轻量版）：
- **agent 自检**：每个 Stage 入口检查前段出口产物文件是否存在。缺→回退。
- **轻量自检行**：Stage 之间加一行自检（如 `[gate] plan.md exists? → yes`），**不引入完整的 Health Check 段**（那是 enloom 的 heavy 机制，clear-mind 暂不需要）。

**改动范围**：`SKILL.md`（加 Landing Discipline 段，对标 enloom 同段的最小版）+ `plan-method.md` §0（"先读它"→"入口硬条件" + plan.md 开头引用 explore.md 充分度）+ `review-method.md` §4.3（KILL-OR-REFRAME 出口加结构检查）+ `explore-method.md`（出口加文件存在性确认）+ `templates/plan.md` / `templates/review.md`（reframing 段加结构提示 + 引用 explore.md 充分度的占位）+ `glossary.md`（加 Gate 术语）。

> **【评审裁决】** 这是本轮**最高杠杆项**。它修的正是 enloom v0.3→v0.4 修过的同一个 bug 的一对一镜像（`tasks/`/`runs/` 全空但 project_state 声称完成），而 clear-mind 此刻正暴露在这个失败模式里——agent 可以在上下文里"跑完"两阶段一次磁盘不碰。
>
> **C3、C5 不再作为独立条目排期**——它们与 C1 同病（规范在、机械闸门缺）同方（加出口/入口检查），并列为两个「高」是重复计数：
> - C3 就是 C1 闸门表里 plan 入口那一行（"explore.md 存在→必须先读"）；
> - C5 就是 C1 闸门表里 review 出口那一行的 KILL 分支（"reframing 段非空 + 句数≥1"）。
>
> 三者合并为 C1 一项实现。C5 的机械门槛故意设低（只判存在不判质量），防最差情况——这与 enloom "evidence 非空"硬约束同精神。

---

### C2 · askBQ 引擎定义不在 skill 自身内，不可达

**评审裁决：🟡 前提纠正，大幅降级 高→「微小澄清」。原建议不采纳，因其与 skill 自身设计冲突**

**初稿现状描述**：SKILL.md 引用 `references/askbq-framework.md`，plan-method 说 plan 只用 A/B/E。但 askBQ 的完整六模块结构原始 prompt 嵌在 `design/2026-06-30-clear-mind-v0.1-design.md` §11.E，不在 framework 里。

**评审核查**：通读 `references/askbq-framework.md`（194 行），**A/B/E 三个模块已完整定义**——§1 模块 A（A.1/A.2/A.3 三层 + 输出格式）、§2 模块 B（B.1/B.2/B.3 三版 + 输出格式）、§3 模块 E（E.1-E.5 五子项 + 输出格式），均含子项、示例、格式模板。§4 有一张表**命名并归类了 C/D/F**（领域拓展 / 领域类似 / 简单结论+评分），并解释了为什么归 review。

**wiki 依据**：[[上下文工程]]——"core definitions should not live exclusively in design docs。"

**原建议**：将 askBQ 完整六模块结构（含 C/D/F 内部定义）写入 `references/askbq-framework.md`，plan-method 继续引用 A/B/E，review-method 明确"不使用 C/D/F 格式"。

> **【评审裁决】** 初稿的前提**有误**。plan **只用 A/B/E**（决策 #6），而这三者已经在 framework 里自包含完整。C/D/F 是 review 的职责，而 **review-method.md §2（:20-24）明确"不复用、不照搬 askBQ 的 C/D/F 模块，裁决种子由 Stage 2 自己产出"**——review 用的是自己的 feasibility / analogy / expansion 三框架，**故意不沿用 askBQ 的 F 格式**。
>
> 因此把 C/D/F 的**内部结构**补进 askbq-framework，反而会**与 skill 自身设计冲突**：暗示 review 该用 askBQ 的 F 格式裁决，而它明确不用。这会把决策 #6 辛苦建立的"plan/review 干净分离"重新搅混。
>
> **裁决**：
> 1. **不补全 C/D/F 的内部定义**。framework §4 已有的归类表（命名 C/D/F + 说明归 review + 解释原因）已足够——一个新 agent 读完知道"A/B/E 在这里、C/D/F 是 review 的事、review 不用 askBQ 格式"。
> 2. 唯一可做的微小澄清：在 §4 表下加一句"C/D/F 的实际职责由 `feasibility-framework.md` / `analogy-framework.md` / `expansion-framework.md` 承载，不复用 askBQ 格式"，并补三个链接。这是 3 行编辑，不是结构改动。
> 3. 初稿定「高」基于错误前提，**降为最低档**。

---

### C4 · 一次输出节奏下信息不足时用户需翻全文找不确定项

**评审裁决：✅ 采纳，优先级 中（低成本导航辅助）**

**现状**：plan/review 都是一次输出完整文档，不确定项内嵌在文中标注"可能 / 不足以判断"。plan.md 模板 §5 有"不确定项标注"但在底部；review.md 无顶部摘要。用户想快速判断"这个分析有多可靠"，需通读全文自己找所有标注。

**wiki 依据**：[[上下文工程]]——"'Just in time' 优于全量前置。"

**建议**：plan.md 和 review.md 顶部加 **"不确定项摘要"** 段（≤5 行），列出全文的 uncertain 标注，指向具体章节。格式：

```
## Uncertain Items Summary

- 诉求的深层目标是否为 Y（待确认）→ §1.2
- PRIMARY CONSTRAINT 基于"用户效率即时间"假设（弱证据）→ §2.2
- 可行性扫描：数据库选型缺性能基准（不足以判断）→ §Review.3
```

用户先看这段判断可靠性，再决定是否深入细节。完整文档仍在，只是加了快速导航。

**改动范围**：`templates/plan.md`（加 Uncertain Items Summary 段）+ `templates/review.md`（同）+ `templates/explore.md`（同，信息充分度判断本身已有类似结构，对齐即可）。

> **【评审裁决】** 导航辅助，≤5 行，与"看全才有想法"不冲突（全文仍在）。对一个**裁决类 skill**，前置标记不确定性特别有价值——用户/下游 agent 先看可靠性再决定深入。低成本。文档定「中」略偏高，但无害，可做。维持「中」（实际偏低端）。

---

### C5 · KILL-OR-REFRAME 的"必须给 reframing 方向"缺结构检查

**评审裁决：✅ 已并入 C1（见 C1 的 review 出口闸门 KILL 分支）。不再单列。**

**现状**：review-method §4.3 明确"KILL-OR-REFRAME 必须给至少一个 reframing 方向"，review.md 模板 §4 有 `reframing 方向(破中有立,必填)`，但无出口闸门检查"reframing 段是否包含至少一个具体的方向语句"。

**建议**：见 C1——review 出口闸门在 verdict=KILL-OR-REFRAME 时检查 reframing 段非空 + 句子数≥1。

> **【评审裁决】** 与 C1 同类病（规范在、闸门缺）同方（加机械检查），不单列。详见 C1。

---

### C6 · explore 的"模式选择"逻辑脆弱，"enloom 在场"的判定定义模糊

**评审裁决：✅ 采纳，优先级 低（清理真正的反模式）**

**现状**：explore-method §3（`explore-method.md:89-97`）模式 A 触发条件含"clear-mind 检测到 `.enloom/` 存在且任务需要并行收集"——**隐性、不可靠的依赖**（另一个项目的历史残留不等于当前可调用），且使 clear-mind 对 enloom 产生隐性耦合。

**wiki 依据**：[[编组工具交接模式]]——"两个独立编排能力的 skill 通过明确的接口契约在特定节点完成控制权转移。"mode 选择应是公开声明，不是暗地检测。

**建议**：简化模式选择逻辑：
```
模式选择规则（简化版）：
- 用户显式要求 enloom dispatch → 模式 A
- 其他所有情况 → 模式 B
```
去掉"检测 `.enloom/` 存在性"的隐性条件。

**改动范围**：`explore-method.md` §3（模式选择规则简化）+ `trigger-contract.md`（同对齐）。

> **【评审裁决】** 文档指对了问题。"检测 .enloom/ 存在"是真正的反模式（隐性依赖 + 误判风险：别的项目残留的 .enloom/ 不等于当前可调用）。简化为"用户显式要求 → A，其他 → B"更可预测、无隐性依赖。低成本清理。维持「低」。

---

### C7 · 缺完整 dogfood 实例——无真实跑过的 work example

**评审裁决：⏸️ 推迟到 dogfood，不作为本轮设计项。记为已知 TODO**

**现状**：clear-mind 有方法论、模板、trigger-contract，但无一个**真实跑过的 worked example**。enloom 有 `references/examples/art-lab-worked-example.md` + art_lab 实跑全程。

**wiki 依据**：无需引用——方法论完备性的基本要求。

**原建议**：增加 `references/examples/clear-mind-worked-example.md`，运行一次真实 clear-mind 流程（如裁 enloom v0.5 优化设计），产出完整 explore/plan/review 落盘。

> **【评审裁决】** worked example **应该从第一次真实运行中长出来，不能凭空撰写**。在 skill 尚未稳定（prompt-assets/evals 未建、未全局安装）时就写 example 等于写 fiction——它会锚定一个未必正确的形态，反而阻碍后续修正。文档自己都建议拿"enloom v0.5 优化设计"来 dogfood——那等 dogfood 真跑了，example 自然就是那次产出。
>
> **裁决**：**作为已知 TODO 记录，但不进 v0.3 设计改动清单**。它是验证产物，不是功能设计。当 dogfood 跑完一次真实流程后，将那次落盘的 plan.md/review.md 提炼为 example。

---

### C8 · 无上下文预算意识——plan/review 产出可能膨胀

**评审裁决：✅ 采纳机制，但优先级 高→中-低（写作自律声明，非结构性缺陷，不应与 C1 同列）**

**现状**：clear-mind 对 plan.md / review.md 长度无建议，对 attention budget 无约束。plan-method 说"一次性输出完整"但无预算上限。

**wiki 依据**：[[上下文工程]]——"Attention Budget 是有限资源。Context Rot 是真实的性能梯度。"plan/review 产出是 System Instructions 层。

**建议**：不加硬长度限制（那违反"看全才有想法"哲学），但加**长度建议 + 阅读预算声明**：
- plan.md 建议 2000-4000 字（≈3-6 KB）。超过时开头加 "Reading Budget" 行声明预估阅读时间。
- review.md 建议 2000-5000 字（≈3-8 KB）。超过时同样。
- explore.md 建议控制 3000-6000 字——它是材料预处理，不应展开成完整报告。

这是写作者的自律声明，对标 enloom Review Budget（"先声明成本，再产出"）。

**改动范围**：`plan-method.md`（加长度建议段）+ `review-method.md`（同）+ `explore-method.md`（同）+ `templates/plan.md` / `templates/review.md` / `templates/explore.md`（加 Reading Budget 行模板）。

> **【评审裁决】** 机制本身廉价且对齐（模板加一行、method 加一句）。但**初稿把它和 C1 并列为「高」是夸大**——C1 是结构性缺陷（可致整个流程空转、是 art_lab 实跑暴露的真 bug），C8 是写作自律声明，不在一个量级。
>
> 额外价值：Reading Budget 也是跨 skill 接口契约——下游 enloom Orient 读 `.clear-mind/` 时知道预期成本。但这不改变定性。**降为「中-低」**。

---

## 4. 交叉局限（与 enloom 共享）

以下两条同时影响 enloom 和 clear-mind。与 enloom v0.5 优化设计文档中的 X1 / X2 评审后一致。

### X1 · 交接方向单向，缺回退路径

**评审裁决：❌ 不做正式协议，归入 Non-Goals（与 enloom 侧一致）**

**现状**：clear-mind review.md Handoff 段（`review-method.md:83-90` / `templates/review.md:70-78`）只指向前（WORTH-IT → enloom），缺接收反向信号的能力。

**wiki 依据**：[[编组工具交接模式]]——交接点必须是产物边界。

**原建议**：review.md Handoff 段加"接收 enloom 退回"场景，定义 direction-review-needed marker。

> **【评审裁决】** 与 enloom 侧 X1 同裁决：**投机的、双向耦合的、低触发频率**。要工作需双边协同，而 clear-mind 尚未全局安装、两者从未联合跑过。两个 skill 都明确"正交、可独立运行"，引入正式 marker 契约是过早集成。
>
> **裁决**：归入 Non-Goals。最多在 Handoff 段保留一句人话（"若执行阶段发现方向有误，可回来重跑 review"），**不定义 marker 格式、不建协议**。

---

### X2 · 单 agent 隔离 = 纯靠文件约束的诚实盲区未声明

**评审裁决：✅ 采纳，优先级 高（clear-mind 比 enloom 更需要这个）**

**现状**：clear-mind **完全没有**平行声明（评审全 grep "honest-limitation" 零命中）。plan 和 review 在同一个 agent（甚至同一个 session）中运行，"review 对 plan 的裁决独立性"只靠"review 独立编写、不引用 askBQ C/D/F"这一条纪律（review-method.md §2）来维护——这不是执行层隔离，是同一模型上下文在先后扮演两个角色。

**wiki 依据**：[[Sub-agent计数不可信]]（单 agent 模式的系统性偏差）+ [[上下文工程]]（信任度降至 29%）。

**建议**：新增 `references/honest-limitations.md`（对齐 enloom Evidence Contract §Honest Blind Spot 的风格），声明：
1. **角色隔离靠声明**：plan/review 两阶段在单 agent 环境下，review 的裁决独立性依赖 agent 遵守"不重复使用 plan 的 askBQ C/D/F 格式"的纪律，而非真实执行隔离。
2. **一次性输出的代价**：plan 和 review 都是一次性输出，没有"事后补充信息→修正"的循环。信息不足时标注"可能 / 不足以判断"是唯一止损机制。
3. **不验证下游是否读了**：clear-mind 产出 plan.md/review.md 后，不确保下游 skill（enloom Orient）真的读了（"上游不写"由 C1 闸门修，"下游不读"是另一个盲区，当前靠 trust 而非 check）。

**改动范围**：新增 `references/honest-limitations.md` + `SKILL.md` References 段加链接。

> **【评审裁决】** clear-mind 比 enloom **更**需要这个——它的整个设计前提是 plan→review 两阶段裁决，而**同一个 agent（甚至同一 session）扮演两个角色**，review 的"独立性"本质上是声明出来的而非隔离出来的。诚实声明这一点是可信度的底线。三个声明项都站得住。低成本、高价值、对齐 enloom Evidence Contract 习惯。
>
> 注：第 3 项（"不验证下游是否读了"）与 C1 形成互补——C1 用闸门修"上游不写"，X2 诚实声明"下游不读"暂无法机械保证。两者一起构成对文件接口可靠性的完整诚实姿态。

---

## 5. Non-Goals（本轮明确不做）

- 不做 scheduler / CLI / 常驻 agent（守 clear-mind 核心 Non-Goals）
- 不做 prompt-assets（clarifier/adjudicator 提炼）——那是 v0.2→v0.3 的另一个独立小阶段
- 不做 evals——同 prompt-assets 阶段一起
- 不做全局安装——等待 dogfood 验证后再装
- 不改变三态裁决的语义（WORTH-IT / CONDITIONAL / KILL-OR-REFRAME 定义不动）
- 不改变"看全才有想法"的一次性输出节奏哲学
- 不强制所有任务跑 explore
- **【评审新增】不补全 askBQ C/D/F 内部定义（C2）——A/B/E 已自包含，C/D/F 按决策 #6 归 review 且 review 不复用 askBQ 格式；补全会与 plan/review 干净分离冲突**
- **【评审新增】不本轮撰写 worked example（C7）——推迟到 dogfood；它是验证产物不是设计产物**
- **【评审新增】不做 enloom↔clear-mind 失败降级正式协议（X1）——投机性双向耦合，两 skill 尚未联合运行；Handoff 最多保留一句人话**

---

## 6. 改动清单（评审后重排）

| 评审优先级 | 条目 | 裁决 | 改动文件（核心） |
|---|---|---|---|
| **高** | C1·落盘闸门（**吸收 C3 explore 读入 + C5 reframing 结构检查**） | ✅ 采纳（第一优先级） | `SKILL.md` / `plan-method.md` / `review-method.md` / `explore-method.md` / `templates/plan.md` / `templates/review.md` / `glossary.md` |
| **高** | X2·honest-limitations.md 盲区声明 | ✅ 采纳 | 新增 `references/honest-limitations.md` / `SKILL.md` |
| **中** | C4·"不确定项摘要"顶部段 | ✅ 采纳 | `templates/plan.md` / `templates/review.md` / `templates/explore.md` |
| **中-低** | C8·上下文预算（长度建议 + Reading Budget） | ✅ 采纳（从高降级） | `plan-method.md` / `review-method.md` / `explore-method.md` / 三份 templates |
| **低** | C6·explore 模式选择简化 | ✅ 采纳 | `explore-method.md` §3 / `trigger-contract.md` |
| **微** | C2·askBQ C/D/F 归类澄清（**不补内部定义，只补链接**） | 🟡 前提纠正+降级 | `askbq-framework.md` §4（加 3 行链接） |
| ⏸️ 推迟 | C7·worked example | ⏸️ 待 dogfood | —（记为 TODO，不本轮做） |
| ❌ 不做 | C3·单列 | ✅ 已并入 C1 | — |
| ❌ 不做 | C5·单列 | ✅ 已并入 C1 | — |
| ❌ 不做 | X1·接收退回协议 | ❌ 归 Non-Goals | — |

**与初稿优先级表的关键差异**：
- C1：高（吸收 C3、C5——三者合并为一项实现）
- C2：高 → 微（前提纠正：A/B/E 已自包含，C/D/F 按设计不该补）
- C3/C5：高 → 并入 C1，不再单列
- C8：高 → 中-低（写作自律，非结构性缺陷，不应与 C1 同列）
- C7：低 → ⏸️ 推迟到 dogfood
- X1：交叉 → ❌ 归 Non-Goals
- X2：高（维持）

---

## 7. 验证标准（评审后修订）

1. **C1**：SKILL.md 含 Landing Discipline 段（4-行闸门表）；plan 入口闸门含"explore.md 存在→必须先读"（原 C3）；review 出口闸门含 verdict 段三态之一 + **KILL 时 reframing 段非空且句数≥1**（原 C5）；plan-method/review-method/explore-method 各自出口含文件存在性确认。
2. **X2**：`references/honest-limitations.md` 存在，含三项声明（角色隔离靠声明 / 一次性输出代价 / 不验证下游是否读）；SKILL.md References 段含链接。
3. **C4**：plan.md / review.md / explore.md 模板含 "Uncertain Items Summary" 顶部段（≤5 行，指向具体章节）。
4. **C8**：三份模板含 Reading Budget 声明行；三份 method 含长度建议（plan 2000-4000 / review 2000-5000 / explore 3000-6000 字）。
5. **C6**：explore 模式选择规则简化为"用户显式要求 → 模式 A，其他 → 模式 B"；删除"检测 `.enloom/` 存在"的隐性条件。
6. **C2**：`askbq-framework.md` §4 表下含一句"C/D/F 实际职责由 feasibility/analogy/expansion-framework 承载，不复用 askBQ 格式"+ 三链接；**不含 C/D/F 内部定义**。
7. **C3 / C5**：确认为 C1 的组成部分，不单独验证。
8. **C7**：确认为 TODO；本轮不产出 example 文件。
9. **X1**：确认为 Non-Goals；Handoff 段最多含一句可选人话，无 marker 协议。
10. **零回归**：三态裁决语义不变。一次性输出节奏不变。透镜归属（plan=诉求/第一性/askBQ A/B/E，review=可行/他山/拓展）不变。哲学底色不变。决策 #6（plan/review 干净分离）不被 C2 破坏。
11. **dogfood**：用 clear-mind 自身分析 enloom v0.5 优化设计（或另一真提案），产出落盘到 `.clear-mind/2026-07-01-<project>/`——这次 dogfood 产出未来提炼为 C7 的 worked example。
