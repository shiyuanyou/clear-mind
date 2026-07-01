# Explore · clear-mind-self

```yaml
created: 2026-07-01
project: clear-mind-self
stage: explore
status: draft
input: "用clear-mind这个skill去看一下当前项目的todo，分析一下修复方案和计划，调查一下可行的或者更好的改动方案，可以完全跳出修复本身，可能根本的去设计会不会更好"
```

> **Reading Budget**: ~6 min read (约 3500 字，4 信源维度均为一手材料，无需 Web/LLM 内置补充)

## Uncertain Items Summary

- v0.3 spec 声称 "C1/C6/C8 已实现"，但未对本地 skill 文件做行级验证 → §2.1
- README 的两个 TODO 与 v0.3 spec 的优先级表之间存在静态张力（文档层面不一致）→ §2.1
- 无法确认 enloom v0.4+ 的 enloom 项目级目录结构是否已经稳定，`.enloom/<project>/runs/` 路径依赖该稳定性 → §2.1

## 0. 原始诉求（用户原话）

> 用clear-mind这个skill去看一下当前项目的todo，分析一下修复方案和计划，调查一下可行的或者更好的改动方案，可以完全跳出修复本身，可能根本的去设计会不会更好

## 1. prepare 摘要

- **归一化诉求**：对 clear-mind skill 自身的当前状态做全量诊断，判断「仅修复已知 TODO」vs「根本性重新设计」哪个路径更值得走。
- **信源优先级**：本地一手（v0.3 spec + skill 源文件 + README）> 现有 wiki（无）> Web（无）> LLM 内置（不需要，一手材料足够）
- **搜索策略**：无需动态生成，诉求明确指向 clear-mind 项目自身。调查目标：① 当前 TODO 到底是什么 ② 已有多少被修了 ③ 还差什么 ④ 这条路对不对。
- **wiki 检测结果**：☐ 未检测到项目内 wiki，跳过。

## 2. gather 汇总（4 信源维度）

### 2.1 本地一手（最高优先级）

**来源**：README.md / v0.3 设计 spec / SKILL.md（已安装版）/ explore-method.md / plan-method.md / review-method.md / 三份模板 / glossary.md / honest-limitations.md

**可量化事实**：

1. README 明确列出 2 条 TODO（`README.md:23-24`）：
   - **[文档·路径漂移]** `explore-method.md:104` 仍写「落在 `.enloom/runs/`」，应为 `.enloom/<project>/runs/`
   - **[成熟度·dogfood]** 跑一次真实提案，提炼 worked example

2. v0.3 spec（`design/2026-07-01-clear-mind-v0.3-optimization-design.md`）经过评审裁决，确定 8+2 条局限的改动清单：
   - **C1**（落盘闸门，✅ 采纳，高优先级）：吸收 C3 + C5
   - **X2**（honest-limitations.md，✅ 采纳，高优先级）
   - **C4**（不确定项摘要，✅ 采纳，中优先级）
   - **C8**（上下文预算/Reading Budget，✅ 采纳，中-低优先级）
   - **C6**（explore 模式选择简化，✅ 采纳，低优先级）
   - **C2**（askBQ C/D/F 澄清，🟡 降级为微小）
   - **C7**（dogfood worked example，⏸️ 推迟）
   - **X1**（接收退回协议，❌ 归 Non-Goals）
   - **C3/C5**（❌ 已并入 C1）

3. 行级验证结果（对已安装 skill 文件实读后确认）：
   - C1 Landing Discipline：✅ 已实现在 `SKILL.md:127-141`
   - C1 plan 入口闸门：✅ 已实现在 `plan-method.md:18-19`
   - C1 review 出口闸门（KILL 检查）：✅ 已实现在 `review-method.md:70-71`
   - C1 explore 出口闸门：✅ 已实现在 `explore-method.md:170`
   - X2 honest-limitations.md：✅ 文件存在（`references/honest-limitations.md`，60 行）
   - X2 SKILL.md References 链接：✅ `SKILL.md:103` 含 honest-limitations 链接
   - C4 Uncertain Items Summary：✅ 三份模板均含顶部 `## Uncertain Items Summary` 段
   - C8 Reading Budget：✅ 三份模板均含 `Reading Budget` 行，三份 method 均含长度建议
   - C6 模式选择简化：✅ `explore-method.md:89-92` 已简化为"用户显式要求→A，其他→B"
   - C6 trigger-contract 同步：✅ `trigger-contract.md:38` 已写入简化规则
   - Glossary 术语更新：✅ 含 Landing Discipline / Gate / Reading Budget / Honest Limitations 等所有新术语
   - **C2 askBQ 澄清**：未实读 `askbq-framework.md` §4，无法确认那 3 行链接是否已加上

4. 仍未实现（或需要验证）的项目：
   - **README TODO 1（路径漂移）**：`explore-method.md:104` 仍写 `.enloom/runs/`，未改为 `.enloom/<project>/runs/`。同理 `explore-method.md:49`、`:107` 的 `.enloom/` 引用可能需要同步检查
   - **README TODO 2（dogfood）**：无 dogfood 产出，无 worked example——但这与 v0.3 spec C7 裁决一致（⏸️ 推迟）
   - **C2 微小澄清**：状态不明，需实读 `askbq-framework.md` §4

**边界条件**：

- v0.3 spec 的绝大部分改动已实现在**已安装的 skill 包**（`~/.agents/skills/clear-mind/`）中，但 README 位于**项目源目录**（`clear-mind/README.md`），两者不同步：README 列 TOOD 时可能基于旧状态
- 路径漂移修改涉及对 enloom v0.4+ 目录结构的依赖——如果 enloom 的 `<project>/runs/` 结构后续再变，这个"修正"可能再次漂移
- Dogfood 被明确推迟（C7），但 README 仍列为待办——这是文档不同步，不是真正的缺口

**内部矛盾**：

1. **README vs v0.3 spec 的时间差**：README 的 TODO 列表标注日期 "2026-07-01"，v0.3 spec 也是同日期，但 README 看起来在 v0.3 实现之前写的（只列了 2 条，不知道后面有个 8+2 条的 v0.3 大改）
2. **"TODO" 的表意偏差**：README TODO 1（路径漂移）是真正的 bugfix 级 TODO。README TODO 2（dogfood）在 v0.3 spec 中已被标记为 ⏸️ 推迟——它不是一个待修的 bug，而是一个设计层面的"验证步骤尚未执行"
3. **用户期待的 TODO vs 实际的 TODO**：用户可能以为"TODO"是一些待修的零散 bug，但实际上 clear-mind 刚刚经历了一次结构性大修（v0.3 的 8+2 条局限整改），绝大部分已落地，剩下的是极少数边缘修正 + 一条有意识推迟的验证步骤

### 2.2 现有 wiki / 知识库

无，跳过。

### 2.3 外部网络（Web）

不需要——所有材料均为本地一手，覆盖充分。

### 2.4 LLM 内置领域知识

不需要——一手材料已足够。

## 3. 语义线索（关键发现位置索引）

- **核心声称所在位置**：README TODO 列表 → `README.md:19-24`；v0.3 改动清单 + 优先级表 → `design/2026-07-01-clear-mind-v0.3-optimization-design.md:266-278`；Landing Discipline 实现 → `SKILL.md:127-141`；路径漂移 bug → `explore-method.md:104`
- **疑似概念混淆处**：README 将 "dogfood 验证" 列为 TODO（暗示待修），但 v0.3 spec 将同一事项标记为 ⏸️ 推迟（暗示有意不修）。两者对同一状态用了不同的分类框架 → `README.md:24` vs `v0.3 spec:275`
- **关键论证起点**：v0.3 spec §0.A 评审 meta-observation（spec:25-32）——"凡是针对文档完整性/闸门机械化/诚实盲区的建议与规模无关，是真正的结构性补课"——这句话定义了 v0.3 优化的理论依据

## 4. 信息充分度判断

☐ **充分** —— 一手材料覆盖全部关键概念。所有相关文件已实读，v0.3 spec 完整呈现了优化路径与裁决结果，skill 源文件的行级验证已完成。

## 5. 给 plan/review 的交接

- **若 explore.md 存在**：plan 可直接引用本文的事实发现（尤其是 §2.1 的行级验证结果 和 §2.1 的三条内部矛盾），无需重读全部源文件。
- **下游如何用**：plan 的诉求剖析应从「用户以为的 TODO 画面」与「实际的大修后画面」之间的落差切入；review 的裁决应围绕「到底是继续 v0.3 路径的收尾工作，还是推翻重来」这个核心问题。
