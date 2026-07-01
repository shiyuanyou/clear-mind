# Template: explore.md (explore 阶段输出)

> explore 阶段的输出模板。填实后落 `.clear-mind/<created>-<project>/explore.md`。
> 一次性输出全部内容,**不中途提问**;信息不足处标"可能" / "不足以判断"。
> 方法见 [../explore-method.md](../explore-method.md);信源纪律见 [../source-priority.md](../source-priority.md);搜索策略见 [../search-strategy.md](../search-strategy.md)。
> 节奏见 [../whole-picture-first.md](../whole-picture-first.md)。

---

# Explore · <项目名>

```yaml
created: <YYYY-MM-DD>
project: <项目名>
stage: explore
status: draft  # draft | finalized
input: <原始诉求 / 用户原话>
```

> **Reading Budget**: ~<N> min read(建议 3000-6000 字)。超建议长度时声明实际阅读成本;这是写作者自律声明,非硬上限。

## Uncertain Items Summary

> 全文 uncertain 标注(可能 / 不足以判断 / 单一未验证来源)的快速导航,与 §4 信息充分度判断对齐。先看这段判断材料可靠性,再决定是否深入。≤5 行。

- <单一来源、未交叉验证的事实> → §<章节号>
- <信源内部矛盾处> → §<章节号>
- <LLM 内置知识,无外部佐证> → §<章节号>

## 0. 原始诉求(用户原话)

> <逐字引用用户的原始表述,不加工>

## 1. prepare 摘要

> 本段是 prepare 阶段的产出归档位(中间产物见 `explore-prep.md`),模板只占位,不在此做方法本身。

- **归一化诉求**:<把原始诉求改写成可检索的标准陈述>
- **信源优先级**:本地一手 > 现有 wiki > Web > LLM 内置(详见 [../source-priority.md](../source-priority.md))。
- **搜索策略**(动态生成):<3-5 条领域相关策略 + 3 条通用策略,生成规则见 [../search-strategy.md](../search-strategy.md)>
- **wiki 检测结果**:☐ 已检测到项目内 wiki → <路径/页名> / ☐ 未检测到 wiki,跳过。

## 2. gather 汇总(4 信源维度)

> 本段是 gather 阶段的产出归档位(中间产物见 `gather-summary.md`)。按 4 类信源分别填;**每个信源只提取三类东西:可量化事实 / 边界条件 / 内部矛盾**(借 aolun-ground Step A3)。

### 2.1 本地一手(最高优先级:诉求指向的代码库/文档/配置实读)

- **可量化事实**:<数字/规模/具体条件>
- **边界条件**:<该描述在什么情况下成立>
- **内部矛盾**:<来源本身前后不一之处>

### 2.2 现有 wiki / 知识库(项目内 llm-wiki 编译页,若有)

- **可量化事实**:<…>
- **边界条件**:<…>
- **内部矛盾**:<…>

> 若 §1 wiki 检测为"未检测到",此段填"无,跳过"。

### 2.3 外部网络(Web:WebSearch/WebFetch,需独立交叉验证)

- **可量化事实**:<…>
- **边界条件**:<…>
- **内部矛盾**:<…>

> 禁用:营销材料 / 厂商白皮书 / 二手转述作事实依据。单一未验证来源不作事实。

### 2.4 LLM 内置领域知识(仅补充,不作判断依据)

- **可量化事实**:<…>
- **边界条件**:<…>
- **内部矛盾**:<…>

> 此维度只提供背景常识;clear-mind「调查优先」明确反「用训练印象解剖」,不得单独据此处下结论。

## 3. 语义线索(关键发现位置索引)

> 累积各维度的关键发现位置,供下游 plan/review **按需读这些线索,不必重读全部原始材料**(借 aolun-fileflow)。

- **核心声称所在位置**:<文件/行 或 来源链接 + 一句话摘要>
- **疑似概念混淆处**:<位置 + 哪两个概念可能被混用>
- **关键论证起点**:<位置 + 论证从哪个假设/事实出发>

## 4. 信息充分度判断

> ⚠️ 这是**材料充分度判断,不是方案裁决**(裁决是 review 的事)。本段只回答"手里的真实材料够不够 plan/review 下判断",不给 WORTH-IT/KILL。

据 gather 的 4 维覆盖,勾选一个:

- ☐ **充分** —— 一手材料覆盖主要概念,事实可量化,无关键缺口。建议:直接进 plan。
- ☐ **部分** —— 覆盖主干但有关键缺口。建议:plan 阶段标注假设或先补调查。
  - **关键缺口**:<列出>
- ☐ **不足** —— 一手材料几乎缺失,主要靠 LLM 印象/Web。建议:强烈建议先补一手调查再 plan;或 plan 明确标注「基于弱证据」。

> 注:explore 不做裁决(那是 review 的事),explore 只产"材料 + 线索 + 充分度判断"。

## 5. 给 plan/review 的交接

> explore.md 是 plan/review 的**可选输入**,**不强制**下游读。

- **若 explore.md 存在**:plan 先读它(见 plan-method §0「若 explore.md 存在先读它」),拿着真实材料而非训练印象下判断。
- **若 explore.md 不存在**:plan 内联做最小调查(v0.1 兼容,plan→review 两阶段仍可独立跑)。
- **下游如何用**:plan/review 按需读 §3 语义线索 + §4 充分度标记,无需重读全部原始材料。
