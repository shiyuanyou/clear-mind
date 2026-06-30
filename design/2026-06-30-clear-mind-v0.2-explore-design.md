# clear-mind v0.2 设计 spec —— explore 阶段(auto-research 前置)

> 设计代际:v0.2,叠加在 v0.1 文档层之上。本文是 explore 阶段的锁定设计。
> 状态:brainstorming 已完成(4 轮澄清),进入 spec 自审。

---

## §0 执行说明(给实现者读)

本 spec 给 clear-mind 新增 **explore 阶段**(auto-research 前置)。explore 把 v0.1 plan-method §0 那条「调查优先」一行纪律,升级为**独立、结构化、可复用**的前置阶段。实现范围见 §11(交付清单)。所有锁定决策在 §3,不可偏离。

---

## §1 一句话定义

explore 是 clear-mind 的**独立前置阶段**:在 plan/review 之前,先**预处理预定概念 + 结合已有知识库 + 自动收集多源信息**,产出一个让 plan/review「拿着真实材料而非训练印象」下判断的 `explore.md`。可单独跑、可串在 plan 前、可借 enloom 做 auto-research。

---

## §2 设计动因(差距诊断)

v0.1 的 clear-mind 有「调查优先」哲学,但**只有一行纪律、无结构**(plan-method.md §0):

> "在剖析任何诉求之前,先做一件事:读真实材料,不要从训练数据印象下判断。"

这是**靠意愿执行,不靠结构执行**。对照参考实现:

- **aolun-ground** 已是「前门调查 skill」:两模块(感性认识建立 + 阶段判断),预定义信源优先级 + 预定义提取三类东西。aolun 生态自答「不熟时先跑 ground 吗?是」。
- **aolun-prepare-docs** 是「只准备不分析」的文档归一化 + 索引生成,含 Part 4.2「搜索策略动态生成」(频率阈值关键词 → 搜索策略)。
- **aolun-scan-orchestrator** 是「单消息并行派多个 subagent → 汇总一份」的 fan-out/fan-in 机制。
- **pi-sdk-pipelines** 的 auto-research DAG(stage 00 准备 → 01-07 分析,每段一文件、文件路径交接、不同阶段不同模型)证明这个模式可自动化跑通。
- **llm-wiki** 是 Karpathy 风格知识库(raw/wiki/schema 三层),explore 可「可选读」它作上下文。

clear-mind 缺的正是这个结构性前置。explore 补上它,但保持 clear-mind 的**冷静 tone**(弃 aolun 攻击语气)和**非目标**(无 scheduler/CLI/常驻 agent,文件即接口)。

---

## §3 锁定决策(实现时不可偏离)

| # | 决策点 | 选择 | 理由 |
|---|---|---|---|
| 1 | explore 定位 | **独立前置阶段(可单独跑)** | 用户确认。可串在 plan 前、可喚 plan、可喚 review、可独立产出 explore.md。不绑死在 plan 前面。 |
| 2 | 拓扑关系 | **explore → plan → review**(explore 可选) | explore 是可选前置;不跑 explore 时 clear-mind 回退到 plan→review 两阶段(plan-method §0 保留内联最小调查)。 |
| 3 | 知识库耦合 | **可选读现有 wiki** | 检测项目内有无 wiki(llm-wiki 产物),有则读作上下文,无则跳过。松耦合、文件即接口。**不创建持久化 wiki**(违反非目标)。 |
| 4 | 调度机制 | **双模式:enloom dispatch + 内联** | 横切机制(见 §6)。enloom 在场→派并行 worker(真 auto-research);无 enloom→当前 agent 顺序内联收集(降级但可用)。两模式产同一份 explore.md。 |
| 5 | 信源范围 | **4 类全收:本地一手 / 现有 wiki / Web / LLM 内置** | 用户多选确认。配 clear-mind 版信源优先级(见 §7)。 |
| 6 | 内部切阶段 | **三阶段:prepare → gather → synthesize** | 用户确认。镜像 auto-research DAG,每段独立落盘,边界清晰可独立验证。 |
| 7 | 落盘位置 | **全落 `.clear-mind/<proj>/`** | explore.md + 中间产物(explore-prep.md / gather-summary.md)都落 clear-mind 自己的隐藏目录。不混用 .enloom/。enloom dispatch 的 runs 仍落 .enloom/(那是 enloom 的),最终汇总 copy/引用到 .clear-mind/。 |
| 8 | 节奏 | **继承「看全才有想法」一次性输出** | explore 的 synthesize 一次性产出完整 explore.md,不中途提问。gather 阶段并行收集后一次汇总。 |

---

## §4 拓扑:explore → plan → review

```
                         (可选)
clear-mind:  explore  ──→  plan    →  review
             (phase -2)   (phase -1)  (phase 0 裁决)
                │
                └─ 可单独跑 / 可串 plan 前 / 可只跑 explore 不跑后面

explore 内部(三阶段,镜像 auto-research DAG):
  prepare     →  预处理 + 预定概念 + 搜索策略生成 + 检测读 wiki   →  explore-prep.md
  gather      →  借 enloom dispatch 并行收集 4 信源(或内联降级)   →  gather-summary.md
  synthesize  →  结合知识库 orient + 语义线索累积                  →  explore.md
```

- **prepare**:归一化原始诉求,预定义信源优先级(clear-mind 版),从诉求高频术语动态生成搜索策略(借 aolun-prepare-docs Part 4.2),检测并可选读现有 wiki。
- **gather**:双模式收集(§6)。4 信源维度各收集,汇总成一份。
- **synthesize**:结合知识库做阶段判断/orient(借 aolun-ground 模块 B 精神,但 clear-mind 版不做"持久战三阶段",做"信息充分度判断"),累积语义线索给下游,落 `explore.md`。

---

## §5 接口:文件即接口(松耦合)

```
<project-root>/
├─ .clear-mind/<created>-<project>/
│   ├─ explore-prep.md      ← prepare 产物(中间)
│   ├─ gather-summary.md    ← gather 产物(中间)
│   ├─ explore.md           ← synthesize 最终产物 ★ plan/review 读这个
│   ├─ plan.md              ← Stage plan(若跑)
│   └─ review.md            ← Stage review(若跑)
└─ .enloom/<created>-<project>/   ← 若借 enloom dispatch,worker runs 落这
    └─ runs/explore-*/            ← enloom 的 worker 产出(中间),最终汇总到 .clear-mind/
```

- explore 产 `explore.md` 作为 plan/review 的**可选输入**。plan-method §0 改为:"若 explore.md 存在,先读它;否则内联做最小调查"。
- explore 不侵入 enloom 内部,只产文件。enloom dispatch 的 runs 落 .enloom/,最终 gather-summary.md 引用/汇总到 .clear-mind/。

---

## §6 双模式调度机制(横切,决策 #4)

explore 的 gather 阶段有两种执行模式,**两模式产同一份 gather-summary.md**,下游不关心谁收集的:

### 模式 A:enloom 模式(真 auto-research)
- 触发:enloom 在场(用户显式调用 enloom,或 clear-mind 检测到 .enloom/ 存在且任务复杂)。
- 机制:explore-prep.md 作为 enloom 的 phase plan 输入。enloom 按 Ownership Table 派并行 worker,每个 worker 收集一个信源维度:
  - worker-local:Read/Grep 实读代码/文档/配置。
  - worker-wiki:读现有 wiki 页面(llm-wiki 产物)。
  - worker-web:WebSearch/WebFetch(配独立验证,aolun-ground 把营销/二手转述列为禁用)。
  - worker-llm:LLM 内置领域知识(仅补充,不作判断依据)。
- 各 worker 写 output.md + report.md(落 .enloom/runs/),汇总成 gather-summary.md(落 .clear-mind/)。
- 借 pi-sdk 的「cheap-gather / quality-analyze」精神:收集用快/便宜并行,分析(plan/review)用质量模型。

### 模式 B:内联模式(降级但可用)
- 触发:无 enloom(独立跑 clear-mind,或任务简单不需要 worker)。
- 机制:当前 agent 顺序内联执行 4 信源收集(不分派 worker),直接产 gather-summary.md。
- 保持 explore 可独立运行(不硬依赖 enloom)。

### 模式选择规则(SKILL.md First Move 决定)
- 若 explore 是 enloom lifecycle 的一部分 → 模式 A。
- 若 explore 独立跑 / 无 enloom → 模式 B。
- 不确定时:默认模式 B(更轻),用户可显式要求 enloom dispatch 切模式 A。

---

## §7 信源优先级(clear-mind 版,借 aolun-ground 改写)

**信源优先级(高→低)**:
1. **本地一手**:诉求指向的代码库/文档/配置的实读(Read/Grep)。最高优先级。
2. **现有 wiki/知识库**:项目内已有的 llm-wiki 编译页(若存在)。
3. **外部网络(Web)**:WebSearch/WebFetch。**配独立验证**——aolun-ground 把营销材料/厂商白皮书/二手转述列为禁用,clear-mind 继承:Web 信源需交叉验证,单一未验证来源不作事实依据。
4. **LLM 内置领域知识**:仅作补充(背景常识),**不作判断依据**。clear-mind「调查优先」明确反「用训练印象解剖」。

**每个信源只提取三类东西**(借 aolun-ground Step A3):
- 可量化的事实(数字/规模/具体条件)。
- 边界条件(在什么情况下该描述成立)。
- 内部矛盾(来源本身前后不一)。

**禁止**:编造、凭印象下结论、把单一未验证 Web 来源当事实。信息不足标"可能"/"不足以判断"。

---

## §8 prepare 的「预定概念 + 搜索策略生成」(借 aolun-prepare-docs Part 4.2)

prepare 阶段从原始诉求动态生成搜索策略(不是硬编码):

1. 从诉求文本提取高频术语(grep 关键词,频率 > 2 取前 10 作领域关键词)。
2. 从术语提取核心概念。
3. 生成领域相关搜索策略(3-5 条)。
4. 附加跨领域通用策略(3 条固定,如"X 的官方文档/规格"、"X 的失败案例"、"X 与 Y 的对比")。
5. 检测项目内 wiki:若有 llm-wiki 产物,把 wiki index 加入信源清单。

产出 `explore-prep.md`:含归一化诉求 + 信源优先级 + 搜索策略 + wiki 检测结果。

---

## §9 synthesize 的「结合知识库 orient + 语义线索」

### 阶段判断(clear-mind 版,不做持久战三阶段)
借 aolun-ground 模块 B 的「orient」精神,但 clear-mind 版做**信息充分度判断**(不是战略阶段):

| 信息状态 | 特征 | explore 建议 |
|---|---|---|
| 充分 | 一手材料覆盖主要概念,事实可量化,无关键缺口 | 直接进 plan,explore.md 标"充分"。 |
| 部分 | 覆盖主干但有关键缺口 | explore.md 标"部分"+ 列缺口,建议 plan 阶段标注假设或先补调查。 |
| 不足 | 一手材料几乎缺失,主要靠 LLM 印象/Web | explore.md 标"不足",强烈建议先补一手调查再 plan;或 plan 明确标注"基于弱证据"。 |

### 语义线索累积(借 aolun-fileflow)
synthesize 把 gather 各维度的**关键发现位置索引**累积到 explore.md 的「语义线索」段:核心声称所在文件/行、疑似概念混淆处、关键论证起点。plan/review 按需读这些线索,不必重读全部原始材料。

---

## §10 与 v0.1 文件的集成点(最小侵入)

| v0.1 文件 | 改动 |
|---|---|
| `SKILL.md` | First Move 增 explore 触发分支;拓扑图加 explore;References 增 explore-method.md。 |
| `plan-method.md` | §0「调查优先」改为:"若 explore.md 存在先读它;否则内联最小调查"。 |
| `trigger-contract.md` | 增 explore 触发条件(不熟悉领域/诉求指向代码库/信息明显不足)。 |
| `glossary.md` | 增 explore 术语(explore / prepare / gather / synthesize / 信源优先级 / 语义线索)。 |
| `templates/` | 增 `explore.md` 模板(含 prepare/gather/synthesize/语义线索/阶段判断)。 |

**不改**:review-method(review 仍独立,只是可选读 explore.md)、三个 framework(可行性/他山/拓展)、askbq、whole-picture-first。

---

## §11 交付清单(v0.2 explore)

| # | 文件 | 动作 |
|---|---|---|
| 1 | `references/explore-method.md` | **新增** —— explore 三阶段方法(prepare/gather/synthesize)+ 双模式调度 + 信源优先级 + 阶段判断。 |
| 2 | `references/source-priority.md` | **新增** —— clear-mind 版信源优先级 + 三类提取 + 禁止清单(独立成文,explore-method 引用)。 |
| 3 | `references/search-strategy.md` | **新增** —— prepare 的搜索策略生成规则(借 aolun-prepare-docs Part 4.2)。 |
| 4 | `references/templates/explore.md` | **新增** —— explore 输出模板(三段 + 语义线索 + 阶段判断)。 |
| 5 | `SKILL.md` | **改** —— First Move + 拓扑 + References。 |
| 6 | `references/plan-method.md` | **改** —— §0 改为读 explore.md。 |
| 7 | `references/trigger-contract.md` | **改** —— 增 explore 触发条件。 |
| 8 | `references/glossary.md` | **改** —— 增 explore 术语。 |

**不在本轮**:prompt-assets/(clarifier/adjudicator)仍是 v0.2 另一小阶段或 v0.3;evals 留后;enloom-side 衔接留独立小阶段。

---

## §12 非目标(诚实边界)

- **不创建持久化 wiki**:explore 只**读**现有 wiki,不初始化/维护(违反 clear-mind「无 scheduler/CLI/常驻 agent」)。
- **不硬依赖 enloom**:enloom dispatch 是可选模式 A;无 enloom 时模式 B 内联降级。explore 可独立跑。
- **不侵入 enloom 内部**:enloom 的 runs 落 .enloom/,explore 只产 .clear-mind/ 文件。
- **不替换 aolun-ground**:取其骨架(两模块)+ 方法论(信源优先级/三类提取),弃攻击 tone,clear-mind 版 orient 做信息充分度而非持久战三阶段。
- **explore 不做裁决**:那是 review 的事。explore 只产"材料 + 线索 + 充分度判断",不给 WORTH-IT/KILL。
- **不强制所有任务跑 explore**:plan→review 两阶段仍可独立跑(v0.1 兼容)。

---

## §13 Spec 自审

1. **占位符扫描**:无 TBD/TODO。决策 #4 双模式、#7 落盘是用户确认的明确选择,非占位。✓
2. **内部一致性**:决策 #1(独立前置)+ #2(可选)一致——可单独跑,也可串 plan 前,也可不跑。决策 #4 双模式与 #7 落盘一致——两模式产同一份 explore.md,落 .clear-mind/。决策 #3(只读 wiki)与 §12(不创建 wiki)一致。✓
3. **范围检查**:explore 是单一新阶段 + 对 v0.1 的 5 处最小侵入改动,一个实现计划可承载。✓
4. **歧义检查**:决策 #4 模式选择规则已明确(不确定默认 B)。信源优先级 §7 明确(Web 需独立验证、LLM 内置不作判断依据)。✓
