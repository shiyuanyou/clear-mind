# Trigger Contract

Clear-Mind 的触发面是它最重要的入口。这份契约定义「何时运行、何时不运行、何时暧昧」。

## Use Clear-Mind when(命中 ≥2)

- 用户带来原始想法或模糊诉求("我想做 X，但不太确定")。
- 是新功能 / 新项目(范围未定),区别于维护 / bug fix。
- 诉求背后的 why 不清楚("他为什么想要这个")。
- 想法有多个可能方向,不清楚哪个才是真正的问题。
- 属于"一句话讲不清楚"的那种事。

## Do NOT use Clear-Mind when

- 用户已有明确需求和目标。
- 单文件编辑、bug fix、重命名、明显小改动。
- 纯事实型问答。
- 用户说"直接做" / "别讨论了，开干"。

## Ambiguous case(只命中 1 个 trigger)

不立刻进入两阶段流程。问一个问题:

> 「你要的是怎么成事，还是先想清楚要不要做、做哪个？」

- 若回答是后者 → 进入 `clear-mind` 两阶段。
- 若回答是前者 → 走 `light` 模式(只给 3–5 行判断,不落文件),或直接交执行编排。
- 轻模式不创建 `.clear-mind/` 文件。

## explore 触发条件(可选前置阶段)

explore 是 plan/review 之前的**可选前置阶段**(phase -2),把 plan-method §0 那条「调查优先」一行纪律升级成独立、结构化、可复用的多源信息预处理。是否跑 explore 不影响 plan→review 的可用性(不跑时 plan 内联做最小调查,v0.1 兼容)。触发 explore 的判断点(命中其一即值得跑,不必凑齐):

- **不熟悉的领域** —— 诉求涉及的领域/技术栈不在当前已知范围内,凭训练印象下判断风险高。
- **诉求指向一个已有代码库/文档/配置** —— 有真实一手材料可读,explore 的 gather 阶段能实读(Read/Grep)而非凭印象。
- **信息明显不足** —— 现有材料几乎缺失,主要得靠 LLM 印象或零散 Web 搜索补,需要先做一轮结构化收集再进 plan。

> explore 不做裁决,只产「材料 + 语义线索 + 信息充分度判断」(充分/部分/不足),不给 WORTH-IT/KILL。详见 [explore-method.md](explore-method.md)。explore 的 gather 有两种模式(模式 A 借 enloom dispatch 并行收集 / 模式 B 内联降级),**默认模式 B**;仅当**用户显式要求 enloom dispatch** 时切到模式 A——不靠检测 `.enloom/` 存在性来判定(那是隐性依赖 + 误判风险:别的项目残留的 `.enloom/` 不等于当前可调用)。两模式产同一份 `explore.md`。

## 与 First Move 的关系

`triage`(澄清层)是 Clear-Mind 的入口判断,对应 SKILL.md 的 First Move。本契约是 `triage` 的判断依据:

- `direct` → 不进入任何阶段,直接做完退出。
- `light` → 不落文件,给短判断 / 问一个问题。
- `clear-mind` → 进入阶段流;explore 是 plan 前的**可选前置**(命中上节触发点则先跑 explore 产 `explore.md`,否则跳过)→ Stage 1 plan → Stage 2 review。

### clear-mind 分支内的自适应短路

进入 `clear-mind` 后、跑 explore/plan 之前，先做一次**轻量信息充分度判断**（不落中间文件）：

- 读诉求指向的关键文件（如果存在），判断核心事实是否已明确。
- **如果信息充分** —— 诉求的答案已经透明，跑全流程不会产生有意义的认知增量 → 降级为 **condensed verdict**：直接输出 3-8 行裁决 + 一句话理由，落 `.clear-mind/<proj>/verdict.md`。不跑 explore/plan/review。
- **如果信息部分或不足** —— 正常进入阶段流（explore → plan → review）。

判断标准：**全量输出的认知增量 > 输出自身的成本**。若答案已可在一屏内说清，就不该展开成三份文件。

> short-circuit 不是否定 clear-mind 的价值，而是承认它只在信息不足时增值。「不跑自己，也是一种有效裁决。」

## 与执行编排(enloom 等)的边界

Clear-Mind 是**可选前置阶段(phase -1)**,不是硬闸门:

- 执行编排的 triage 在判定为新想法时**建议**先跑 Clear-Mind,但不强制。
- Clear-Mind 的 review.md 三态裁决给出 handoff 建议(WORTH-IT / CONDITIONAL → 建议进执行;KILL-OR-REFRAME → 收尾或重构),但不调用执行编排。
- 任一 skill 可独立运行。文件即接口(`.clear-mind/` ↔ `.enloom/`),互不侵入内部。
