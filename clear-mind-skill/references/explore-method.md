# Explore 阶段方法论（多源信息前置预处理）

> Stage -2（explore）的执行方法论。本文件定义"怎么做"，不是"何时跑"——何时跑见 [trigger-contract.md](trigger-contract.md)，信源优先级细则见 [source-priority.md](source-priority.md)，搜索策略生成规则见 [search-strategy.md](search-strategy.md)，一次性输出节奏见 [whole-picture-first.md](whole-picture-first.md)，输出格式见 [templates/explore.md](templates/explore.md)。

explore 是 clear-mind 的**独立前置阶段**：在 plan / review 之前，先**预处理预定概念 + 结合已有知识库 + 自动收集多源信息**，产出一个让 plan / review「拿着真实材料而非训练印象」下判断的 `explore.md`。它可单独跑、可串在 plan 前、可借 enloom 做 auto-research。

explore 不解决"这事值不值得做"——那是 review 的事。explore 只回答一件事：**当下手里有多少真实材料，材料覆盖到什么程度**。它只产出"材料 + 语义线索 + 信息充分度判断"，不下任何结论。

---

## 0. 调查优先（贯穿全阶段的前置纪律）

在剖析任何诉求之前，先做一件事：**读真实材料，不要从训练数据印象下判断**。

- 如果诉求指向一个已有代码库 / 文档 / 配置，先用 Read / Grep 看真实的代码和输入，再开始任何判断。
- 不要凭"这类需求通常是 X"就给结论。调查优先于方案——没有看过真实输入就下的判断，一律视为假设而非事实。
- 信息不足时，直接标注"可能"或"不足以判断"，不要编造。编造会污染下游 plan / review。

这条纪律是 explore 阶段存在的全部理由。v0.1 里它只是 [plan-method.md](plan-method.md) §0 的一行；explore 把它升级为一段结构化、可复用的前置流程。但底色没变：每一步的结论，都应该是"我读了什么 → 因此我看到什么"，而不是"我凭印象认为什么"。

---

## 1. 拓扑定位

explore 是 clear-mind 三阶段里的**可选前置**：

```
                         (可选)
clear-mind:  explore  ──→  plan    →  review
             (phase -2)   (phase -1)  (phase 0)
                │
                └─ 可单独跑 / 可串在 plan 前 / 可只跑 explore 不跑后面
```

- **跑 explore 时**：explore 产 `explore.md`，plan 优先读它作为前置材料。
- **不跑 explore 时**：clear-mind 回退到 v0.1 的两阶段 `plan → review`，由 [plan-method.md](plan-method.md) §0 的「调查优先」内联做最小调查。explore 是增强，不是必需。

> v0.1 兼容：plan→review 两阶段始终能独立跑。explore 不存在时，一切照旧；explore 存在时，plan 只是多了一份可选的真实材料可读。

explore 内部拆成三个阶段，每段独立落盘、边界清晰、可独立验证（镜像 auto-research DAG 的"每段一文件、文件路径交接"模式）：

```
explore 内部（三阶段）：
  prepare     →  归一化诉求 + 预定义信源优先级 + 动态生成搜索策略 + 检测读 wiki   →  explore-prep.md
  gather      →  双模式收集 4 信源维度（enloom 并行 / 内联降级）                    →  gather-summary.md
  synthesize  →  结合知识库 orient + 语义线索累积 + 信息充分度判断                  →  explore.md ★
```

三段的产物全部落在 `.clear-mind/<created>-<project>/` 下（不在 `.enloom/`，那是 enloom 自己的项目目录，enloom v0.4+ 实际 runs 在 `.enloom/<project>/runs/`）。下游 plan / review 只读最终的 `explore.md`；中间产物 `explore-prep.md` / `gather-summary.md` 供 explore 自己衔接与可追溯。

---

## 2. prepare（第一阶段：预定概念 + 搜索策略 + 检测读 wiki）

prepare 的任务：把原始诉求归一化，预定信源优先级，并**从诉求本身动态生成**搜索策略（不是硬编码一组固定查询），同时检测项目内有没有可读的现有 wiki。产出 `explore-prep.md`。

prepare 做四件事：

1. **归一化原始诉求** —— 把用户口头表述压成一句稳定的"要调查的核心问题"，作为后续 gather 的锚点。
2. **预定信源优先级** —— 按 [source-priority.md](source-priority.md) 定下 4 类信源（本地一手 / 现有 wiki / Web / LLM 内置）的收集顺序与验证要求。优先级细节不在本文展开。
3. **动态生成搜索策略** —— 从诉求文本提取高频术语（频率阈值取前若干作领域关键词）→ 提炼核心概念 → 生成 3-5 条领域相关策略 → 附加 3 条跨领域通用策略（如"X 的官方文档 / 规格"、"X 的失败案例"、"X 与 Y 的对比"）。完整生成规则见 [search-strategy.md](search-strategy.md)，本文不重复。
4. **检测并可选读现有 wiki** —— 检测项目内有无 wiki（如 llm-wiki 产物）。**有则把 wiki index 加入信源清单、gather 时可选读作上下文；无则跳过。** explore 只读现有 wiki，不创建、不初始化、不维护任何 wiki。

`explore-prep.md` 应包含：归一化诉求 + 信源优先级 + 搜索策略清单 + wiki 检测结果（有 / 无）。这一段的产物是 gather 的输入。

---

## 3. gather（第二阶段：双模式收集 4 信源）

gather 的任务：按 prepare 定下的优先级，把 4 类信源维度各收集一遍，汇总成一份 `gather-summary.md`。gather 有两种执行模式，**两模式产同一份 `gather-summary.md`**——下游 synthesize 不关心是谁收集的。

### 4 信源维度

每个维度各收集，每个维度只提取三类东西（可量化的事实 / 边界条件 / 内部矛盾，细则见 [source-priority.md](source-priority.md)）：

| 维度 | 收集方式 | 优先级 |
|---|---|---|
| **本地一手** | Read / Grep 实读诉求指向的代码库 / 文档 / 配置 | 最高 |
| **现有 wiki / 知识库** | 读项目内已有的 wiki 编译页（**仅当 prepare 检测到存在**） | 次高 |
| **外部网络（Web）** | WebSearch / WebFetch，配独立交叉验证；单一未验证来源不作事实依据 | 中 |
| **LLM 内置领域知识** | 仅作背景常识补充，**不作判断依据** | 最低 |

> Web 与 LLM 内置两条是 clear-mind「调查优先」纪律的红线：Web 需交叉验证（营销材料 / 厂商白皮书 / 二手转述列为禁用来源），LLM 内置绝不能替代一手材料。信息不足标"可能 / 不足以判断"，不编造。

### 模式选择规则（先看这个）

gather 走哪个模式，由**用户显式要求**决定，不靠环境检测：

- **用户显式要求 enloom dispatch** → **模式 A**。
- **其他所有情况** → **模式 B**（默认）。

> 为什么不检测 `.enloom/` 存在性：那是隐性依赖 + 误判风险——别的项目残留的 `.enloom/` 目录不等于当前可调用 enloom。模式选择应是公开声明，不是暗地检测。

两模式只影响"谁来收集"，不影响产出形态。

### 模式 A：enloom 模式（真 auto-research）

- **触发**：用户显式要求 enloom dispatch（不是靠检测 `.enloom/` 存在）。
- **机制**：`explore-prep.md` 作为 enloom 的 phase plan 输入。enloom 按 Ownership Table 派并行 worker，每个 worker 收集一个信源维度：
  - **worker-local**：Read / Grep 实读代码 / 文档 / 配置。
  - **worker-wiki**：读现有 wiki 页面（prepare 已检测存在才派）。
  - **worker-web**：WebSearch / WebFetch，配独立验证。
  - **worker-llm**：LLM 内置领域知识（仅补充，不作判断依据）。
- 各 worker 写自己的 `output.md` + `report.md`，落在 `.enloom/<project>/runs/`（那是 enloom 的项目 runs 目录）；最终汇总成 `gather-summary.md`，落 `.clear-mind/`。
- 借 pi-sdk auto-research DAG 的「cheap-gather / quality-analyze」精神：**收集阶段用快 / 便宜的并行**，把质量模型的预算留给下游 plan / review 的分析。

> explore 不侵入 enloom 内部，只读它的产物文件、只产自己的 `.clear-mind/` 文件。enloom 的 runs 留在 `.enloom/<project>/runs/`，explore 把汇总引用 / copy 到 `.clear-mind/`。

### 模式 B：内联模式（降级但可用）

- **触发**：无 enloom——独立跑 clear-mind，或任务简单不需要派 worker。
- **机制**：当前 agent 顺序内联执行 4 信源收集（不派 worker），直接产 `gather-summary.md`。
- 保持 explore 可独立运行，不硬依赖 enloom。

`gather-summary.md` 应包含：4 维度各自的关键发现 + 来源标注 + 提取出的三类东西（事实 / 边界 / 内部矛盾）+ 仍不确定的关键点。这一段的产物是 synthesize 的输入。

---

## 4. synthesize（第三阶段：orient + 语义线索 + 信息充分度）

synthesize 是 explore 的收口：结合知识库做一次 orient，把 gather 各维度的关键发现位置累积成语义线索，并给出**信息充分度判断**，一次性产出完整的 `explore.md`。

### 4.1 信息充分度判断（clear-mind 版 orient）

借 aolun-ground 模块 B 的「orient」精神——在动手分析前先判断"当下处在什么状态"。但 clear-mind 版**不做战略阶段判断**（探索期 / 扩张期 / 存量期那套），只做一件更朴素的事：**评估手里真实材料的覆盖程度**。

三态判断：

| 信息状态 | 特征 | explore 的建议（给 plan / review 参考，非结论） |
|---|---|---|
| **充分** | 一手材料覆盖主要概念，事实可量化，无关键缺口 | explore.md 标"充分"，可顺接进 plan。 |
| **部分** | 覆盖主干但有关键缺口 | explore.md 标"部分"并列出缺口，建议 plan 阶段标注假设，或先补一段调查。 |
| **不足** | 一手材料几乎缺失，主要靠 LLM 印象 / Web | explore.md 标"不足"，强烈建议先补一手调查再 plan；若仍要推进，plan 须明确标注"基于弱证据"。 |

> 边界提醒：这只是**材料充分度**，不是方案裁决。explore 标"不足"不等于"这事别做"——值不值得做是 review 的事。explore 只如实说"现在手里材料够不够、缺口在哪"，把判断权交给下游。

### 4.2 语义线索累积

synthesize 把 gather 各维度的**关键发现位置索引**累积到 `explore.md` 的「语义线索」段，供 plan / review 按需取用：

- **核心声称所在位置**：某个关键事实出自哪个文件 / 哪一行（或哪个 Web 来源）。
- **疑似概念混淆处**：多个来源对同一概念说法不一致、或术语被混用的地方。
- **关键论证起点**：后续 plan / review 若要展开推理，应该从这里读起的位置。

语义线索的价值是：plan / review 不必重读全部原始材料，按线索直奔关键处即可。

### 4.3 一次性产出

synthesize **一次性产出完整 `explore.md`**，不中途提问（继承「看全才有想法」的节奏，见 [whole-picture-first.md](whole-picture-first.md)）。gather 阶段（无论 A / B 模式）收集完之后一次汇总，synthesize 一次成文，输出后停。

### 4.4 长度建议（上下文预算自律）

explore.md 建议控制在 **3000-6000 字**。这不是硬上限——explore 是材料预处理，不是完整报告；但它本质是给 plan / review「拿着真实材料下判断」做底座，材料本身要够厚，因此预算比 plan / review 略宽。这是一个**写作自律声明**，提醒 explore 只产出"材料 + 语义线索 + 信息充分度判断"，不要越界展开成方案结论（那是 plan / review 的事）。若实际产出超过此区间，在 `explore.md` 开头加一行 **Reading Budget**（声明预估阅读时间 + 超长理由），让下游 plan / review 先知道这份前置材料的注意力成本——这对标 enloom Review Budget 的精神：**先声明成本，再产出**。

---

## 5. 输出契约（explore.md 应包含什么）

一次性输出，落 `.clear-mind/<created>-<project>/explore.md`，结构见 [templates/explore.md](templates/explore.md)。应包含：

1. **归一化诉求** —— prepare 产出的那句"要调查的核心问题"。
2. **收集摘要** —— 4 信源维度各收集到什么，附来源标注。
3. **关键发现** —— 三类东西（可量化事实 / 边界条件 / 内部矛盾）的提取结果。
4. **语义线索** —— 核心声称位置 / 疑似混淆处 / 论证起点的索引。
5. **信息充分度判断** —— 充分 / 部分 / 不足，部分与不足须列出缺口。
6. **不确定项标注** —— 凡信息不足以判断的，单列标"可能 / 待确认 / 不足以判断"，把判断权交回下游。

输出后停。不中途问用户，不闲聊，不解释流程。explore 不给任何方案结论——读完 `explore.md`，用户决定是否进 plan，plan 决定是否进 review。

> **出口闸门（C1 落盘纪律）**：synthesize 完成后，确认 `explore.md` 已落在 `.clear-mind/<created>-<project>/explore.md`（文件存在性自检，一行：`[gate] explore.md exists? → yes`）。缺→补落盘，不能停在上下文里。若 prepare / gather 有中间产物（`explore-prep.md` / `gather-summary.md`），同为可选检查项。这是 explore 阶段唯一的机械闸门——轻量，但堵住"跑完 explore 一次磁盘不碰"的失败模式。

---

## 附：方法论的来路（蒸馏出处与 clear-mind 版改造）

本文件的方法论骨架蒸馏自三处，已去重去冗、统一为 clear-mind 的冷静语气：

- **三阶段 + 每段独立落盘 + 文件路径交接 + 分阶段用不同模型预算** ← pi-sdk-pipelines 的 auto-research DAG（stage 00 准备 → 01-07 分析，每段一文件、路径交接、扫描层用便宜模型并行而分析层用质量模型）。explore 的 prepare → gather → synthesize 镜像这个 DAG，gather 借「cheap-gather」精神、把质量预算留给 plan / review。
- **模块 A 感性认识建立（信源优先级 + 三类提取）** ← aolun-ground 的模块 A：识别核心问题 → 定 3-5 个一手来源 → 提取可量化事实 / 边界条件 / 内部矛盾。explore 的 prepare / gather 取其骨架，信源优先级与三类提取细则落到 [source-priority.md](source-priority.md)。
- **模块 B orient 精神 + 语义线索累积** ← aolun-ground 的模块 B（动手前先判断所处阶段）+ aolun-fileflow 的语义线索位置索引。explore 的 synthesize 取其"先 orient"的精神，语义线索段取位置索引的做法。

**clear-mind 版的改造点（与 aolun-ground 的区别，须记）**：

- aolun-ground 模块 B 做「持久战三阶段」战略判断（探索期 / 扩张期 / 存量期）→ clear-mind 版**改成「信息充分度判断」**（充分 / 部分 / 不足）。explore 不判断战略阶段，只评估材料覆盖程度。
- aolun-ground 的攻击语气（"用印象攻击目标""证据是幻觉结论是废话"）→ clear-mind 版**改为冷静 tone**。同样的纪律（别凭印象下判断），用平实语言说。
- aolun-ground 自答「不熟时先跑 ground 吗？是」、把 ground 当强制入口 → clear-mind 版 **explore 是可选前置，不强制**。不跑 explore 时回退 plan→review 两阶段（v0.1 兼容）。
- aolun-ground 生态会初始化 / 维护知识库 → clear-mind 版 explore **只检测并可选读现有 wiki，绝不创建 wiki**（见非目标）。
