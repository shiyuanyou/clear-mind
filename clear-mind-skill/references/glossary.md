# Glossary

固定术语表,防止长期讨论中的概念漂移。所有 reference 和模板使用同一组词。

## 核心术语

| 术语 | 含义 |
|------|------|
| **Stage 1 · plan** | 诉求剖析 + 第一性原理 + askBQ(A-F)。澄清"真正在要什么、主要矛盾是什么、问对的问题"，输出完整 A-F 结论。落 `plan.md`。 |
| **Stage 2 · review** | 可行性 + 他山之石 + 拓展 → 三态裁决。对 plan 的 A-F 结论做二次验证/应力测试。落 `review.md`。 |
| **诉求** | 用户表面意图之下的深层目标。Stage 1 解剖对象(表层意图 / 深层目标 / 期望结果类型)。 |
| **第一性原理** | 撕掉假设、设计模式、借用想法,找不可还原的根本问题与 **PRIMARY CONSTRAINT**(主要矛盾)。 |
| **askBQ** | "ask better questions" 引擎。6 模块(A-F),plan 阶段输出**全部 A-F**(v0.5 推翻决策 #6 的 A/B/E-only 拆分)。 |
| **explore** | plan/review 之前的**可选前置阶段**(phase -2)。预处理预定概念 + 结合已有知识库 + 自动收集多源信息,产出 `explore.md` 供 plan 拿着真实材料下判断。**不做裁决**,只产材料 + 线索 + 充分度判断。可单独跑、可串在 plan 前、可借 enloom 做 auto-research。 |
| **三态裁决** | Stage 2 的出口:**WORTH-IT / CONDITIONAL / KILL-OR-REFRAME**。借鉴执行编排 Evidence Contract 的三态精神,但语义不同(裁决方案,不裁决 worker)。 |
| **Handoff** | review.md 末尾段,据三态裁决给后续去向建议(不强制)。 |

## Stage 1 内部术语(plan)

| 术语 | 含义 |
|------|------|
| **PRIMARY CONSTRAINT** | 第一性原理压缩出的主要矛盾。"不解决 X,产品/方案就完全没意义 → X 是主要约束"。 |
| **SECONDARY CONSTRAINTS** | 次要约束(1-3 项),不阻断主要矛盾。 |
| **MINIMAL MVP** | 只解主要矛盾的最小行为/特性集。 |
| **REMOVABLE** | 第一轮可推迟/删除的。 |
| **Summary Confirmation Gate** | 出 plan.md 前的确认门:给理解摘要,请用户确认/纠正(非阻塞式落盘,但标注"待确认")。 |
| **askBQ 模块 A** | 意图与目标剖析(表层/深层/期望结果类型)。 |
| **askBQ 模块 B** | 优化问题三版(聚焦表层版 / 直击核心版 / 升维破局版)。 |
| **askBQ 模块 C** | 领域拓展问题(把问题迁移到相邻领域寻找跨界视角)。 |
| **askBQ 模块 D** | 领域类似问题与可能结论(别人/别处是否已解决同类问题)。 |
| **askBQ 模块 E** | 问题缺少的信息与隐含假设(隐含前提 / 成立条件 / 可验证性 / 错误预设 / 缺失信息)。 |
| **askBQ 模块 F** | 简单结论(有限度)+ 问题评分(收束 A-E 信号为有限结论,对问题清晰度评分)。 |

## Stage 2 内部术语(review)

| 术语 | 含义 |
|------|------|
| **4 维工程框架** | 可行性扫描四维:性能与容量 / 可靠性与失效模式 / 可维护性与技术债 / 实施复杂度与风险。 |
| **边界应力测试** | 对关键约束问"满足 80%? 50%? 完全不满足?",区分优雅降级 vs 灾难性失效。 |
| **3 条件结构相似性闸门** | 他山之石的硬闸:①本质约束相同 ②机制可映射 ③约束可对齐。三者全满足才算真类比。 |
| **MEP** | Minimal Effective Practice(最小有效实践)。小 / 真 / 有反馈三原则。先做能产生真实认知的最小实践单元。 |
| **破中有立** | KILL-OR-REFRAME 的硬要求:每条"不该这么做"必须附带"可以改成怎么做"的 reframing 方向。纯否定不成立。 |
| **主要矛盾** | 矛盾论:现状 A 与目标 B 之间占支配地位的张力。三态裁决围绕它做判断,不平均打分。 |

## explore 内部术语(可选前置阶段)

| 术语 | 含义 |
|------|------|
| **prepare** | explore 第一阶段。归一化诉求 + 预定信源优先级 + 从诉求动态生成搜索策略 + 检测读 wiki(只读不创建)。落 `explore-prep.md`。搜索策略细则见 [search-strategy.md](search-strategy.md)。 |
| **gather** | explore 第二阶段。双模式收集 4 信源维度(本地一手 / 现有 wiki / Web / LLM 内置),每维度提取三类东西。落 `gather-summary.md`。模式 A(enloom 并行 worker)/ 模式 B(内联降级)产同一份。 |
| **synthesize** | explore 第三阶段。结合知识库 orient + 累积语义线索 + 信息充分度判断,一次性产出 `explore.md`。 |
| **信源优先级** | gather 的收集纪律(高→低):本地一手 > 现有 wiki > Web(配交叉验证)> LLM 内置(仅补充,不作判断依据)。细则见 [source-priority.md](source-priority.md)。 |
| **三类提取** | 每个信源只提取三类:可量化事实 / 边界条件 / 内部矛盾(借 aolun-ground Step A3)。 |
| **语义线索** | explore.md 里累积的「关键发现位置索引」:核心声称所在文件/行、疑似概念混淆处、关键论证起点。供 plan/review 按需读,不必重读全部原始材料。 |
| **信息充分度** | synthesize 的 orient 产物(充分/部分/不足),**不是方案裁决**。评估的是手里真实材料够不够,不评估这事值不值得做。 |

## 节奏术语

| 术语 | 含义 |
|------|------|
| **一次性输出 / one-shot** | plan/review 在同一回合产出完整分析并落盘,不中途提问。看全才有想法。 |
| **看全才有想法** | Clear-Mind 的节奏立场,明确反对"一次一问"(superpowers brainstorming 风格)。 |

## 落盘 / 预算 / 诚实盲区术语

| 术语 | 含义 |
|------|------|
| **Landing Discipline / 落盘纪律** | 定义产物**何时必须存在于磁盘**,而非只定义产物存在。clear-mind 的轻量版只 4 个闸门(explore 出口 / plan 出口 / plan 入口读 explore / review 出口),对标 enloom Landing Contract 但不引入完整 Health Check。见 SKILL.md Landing Discipline 段。 |
| **Gate / 闸门** | 阶段入口 / 出口的机械检查(文件存在性、verdict 三态之一、reframing 非空)。轻量自检:agent 每阶段入口检查前段出口产物是否存在,缺→回退。不是 enloom 那种全 7 Stage 的重型机制。 |
| **Reading Budget / 阅读预算** | plan/review/explore 产出超建议字数时,在开头声明的预估阅读成本行。写作自律声明(对标 enloom Review Budget),非硬上限。建议范围:plan 2000-4000 / review 2000-5000 / explore 3000-6000 字。 |
| **Uncertain Items Summary / 不确定项摘要** | plan/review/explore 模板顶部的导航段(≤5 行),列出全文 uncertain 标注并指向具体章节。让用户/下游先判断这份产出的可靠性,再决定是否深入。 |
| **Honest Limitations / 诚实盲区** | clear-mind 在单 agent 环境下"自身机制无法保证"的可靠性属性声明。三项:角色隔离靠声明(非执行隔离)/ 一次性输出无修正循环 / 不验证下游是否读了产出。见 [honest-limitations.md](honest-limitations.md)。读任何一份裁决前先读它——它告诉你哪些维度是"自律维持"的,而非"系统保证"的。 |

## 不要混用的词

- 不要把「Stage 1 / Stage 2」叫「plan 阶段 / review 阶段」以外的东西 —— 内部统称两阶段。
- 不要把「三态裁决」(WORTH-IT/CONDITIONAL/KILL-OR-REFRAME)与执行编排的 verdict(PASS/ISSUES/FAIL)混用 —— 前者裁决方案,后者裁决 worker。
- 不要把「askBQ」叫「提问引擎」—— 它是剖析 + 优化问题的引擎,plan 输出全部 A-F 六模块。
- 不要把「他山之石」叫「类比」—— 必须过 3 条件闸门才算,否则是假类比。
- 不要把「KILL」单独用 —— clear-mind 只有 **KILL-OR-REFRAME**,没有纯 KILL(破中有立)。
- 不要把「信息充分度」(充分/部分/不足)与「三态裁决」(WORTH-IT/CONDITIONAL/KILL-OR-REFRAME)混用 —— 前者是 explore 对**材料覆盖程度**的评估,后者是 review 对**方案值不值得做**的裁决。explore 不做裁决。
