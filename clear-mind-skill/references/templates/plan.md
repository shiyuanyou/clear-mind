# Template: plan.md (Stage 1 output)

> Stage 1 plan 的输出模板。填实后落 `.clear-mind/<created>-<project>/plan.md`。
> 一次性输出全部内容,**不中途提问**;信息不足处标"可能" / "不足以判断"。
> 方法见 [../plan-method.md](../plan-method.md),askBQ 细则见 [../askbq-framework.md](../askbq-framework.md)。

---

# Plan · <项目名>

```yaml
created: <YYYY-MM-DD>
project: <项目名>
stage: plan
status: draft  # draft | confirmed
```

## 0. 原始诉求(用户原话)

> <逐字引用用户的原始表述,不加工>

## 1. 诉求剖析(askBQ 模块 A)

**表层意图**:用户字面上要的东西。
**深层目标**:表层之下真正想达成的。
**期望结果类型**:勾选一个 —— 事实陈述 ☐ / 逻辑推演 ☐ / 实操方案 ☐ / 方向验证 ☐

> 若深层目标与表层意图不一致,在此指出张力。

## 2. 第一性原理(主要矛盾)

苏格拉底式解构后,压缩到不可还原的根本问题:

- **PRIMARY CONSTRAINT**:<主要矛盾>。不解决它,方案完全没意义。
- **SECONDARY CONSTRAINTS**:(1-3 项,不阻断主要矛盾)
- **MINIMAL MVP**:只解主要矛盾的最小行为/特性集。
- **REMOVABLE**:第一轮可推迟/删除的。

> 轻量定义核查(借 aolun dissect-concept):核心概念是否定义自洽?有无概念借用/镀金陷阱?

## 3. 优化问题(askBQ 模块 B)

三版问法,从浅到深:

- **B.1 聚焦表层版**:把表层意图问得更准的问题。
- **B.2 直击核心版**:直指主要矛盾的问题。
- **B.3 升维破局版**:换维度、换框架,可能打开新方向的问题。

## 4. 缺失信息与隐含假设(askBQ 模块 E)

- **隐含前提**:方案/诉求默认成立但未验证的前提。
- **前提成立条件**:每个前提在什么条件下才真成立。
- **可验证性**:哪些前提可被验证、怎么验。
- **可能错误的预设**:哪些预设可能是错的。
- **缺失信息**:做判断还缺的关键信息(标注"不足以判断"处)。

## 5. Summary Confirmation Gate(确认门)

> 以下是理解摘要。请在确认后进入 Stage 2 review(或补充/纠正)。

- **我理解的问题**:<一句话>
- **主要矛盾**:<一句话>
- **MINIMAL MVP 边界**:<一句话>
- **待确认 / 待补充**:<列出>

> 注:plan 采用一次性输出节奏(看全才有想法),此门**非阻塞**——plan.md 已落盘,用户可在确认后或带保留意见进入 review。详见 [../whole-picture-first.md](../whole-picture-first.md)。
