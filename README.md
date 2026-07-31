# Clear-Mind

> 一个可选的决策压缩 skill：在投入执行前，判断值不值得做、现在要不要做。

Clear-Mind 把原始想法或模糊诉求压缩成一个可检查的决策卡，而不是默认展开成长篇需求分析。它可以在 Enloom 等执行编排之前使用，但不是硬性门槛，也不会自动启动任何执行流程。

## 当前流程

```text
direct   → 正常完成用户已决定的任务
decision → 只查会改变建议的证据 → 一张决策卡 → 停止或建议后续
```

- **direct**：明确实现、bug 修复、小改动、事实问答，或用户说“直接做”。不产生决策卡或文件。
- **decision**：用户尚未决定是否要做、做哪个方向或现在是否投入。输出一张简洁卡片，而非默认多阶段分析。

每张非 direct 卡片都明确：正向目标、负向目标、事实、假设、偏好、关键冲突、现实选项与取舍，以及建议。它还必须给出两条独立结论：`worth_doing=yes|conditional|no` 和 `do_now=now|later|no`。

`worth_doing=no` 必须附带更好的问题框定或最小学习步骤；`do_now=later` 必须有可观察的重新评估条件。

## 使用提示词

`decision` 可以显式指定证据深度：`evidence_mode=none|repository|external`。不指定时为 `none`；三种模式都只服务同一张决策卡，不会恢复多阶段探索流程。

### 直接整理（`none`）

```text
用 Clear-Mind 直接整理清楚以下材料：

<材料>

evidence_mode=none。不要搜索外部信息，也不要检查仓库；仅基于给定材料。
区分事实、假设、偏好和建议，并给出最短可执行下一步。
```

### 探索当前仓库（`repository`）

```text
用 Clear-Mind 探索当前仓库，判断：

<要判断的问题>

evidence_mode=repository。先只读检查与此决定直接相关的代码、文档、配置和历史记录；
不要修改文件，不要搜索外部网络。

输出：当前事实与关键冲突（附路径/定位）、未确认假设、可选路径及代价、
推荐方案、worth_doing / do_now，以及继续时的最小安全改动范围。
```

### 复杂决策与有界外部搜索（`external`）

```text
用 Clear-Mind 判断以下事项是否值得做、现在是否开始：

<事项>

这是复杂任务。evidence_mode=external。请只用当前可用的外部 MCP 或权威来源，
搜索会改变建议的未知事实；优先核实成本、能力边界、合规、时效性或竞品现状。
搜索限于 1–3 个针对性问题；来源不可用、未查到或互相冲突时，明确写为未查/未确认，
不要把它写成事实。

输出：正/反目标、已核实事实（附来源）、未核实项与会推翻结论的条件、
现实选项及取舍、worth_doing / do_now，以及最小下一步。
```

## 产物

默认只在对话中输出一张内联决策卡。只有以下任一条件成立时，才写一个持久记录：跨 session 需要保留、决策代价高或难回滚、多 owner 需要共享边界、或关键事实存在争议并需要审计证据。

```text
.clear-mind/
  <created>-<project>/
    decision.md
```

同一个 [`decision.md`](clear-mind-skill/references/templates/decision.md) 模板同时服务内联和持久记录；它记录证据模式与未查材料，持久版本额外记录来源、开放假设、重新评估条件与交接状态。

## 边界

Clear-Mind 只负责“是否做、何时做”的判断。对于已接受且长期、多阶段、跨 session、多 owner 或需独立执行证据的工作，它可以建议使用 Enloom；不会调用 Enloom、创建 `.enloom/**` 或派发任务。

可执行的 SSOT 见 [clear-mind-skill/SKILL.md](clear-mind-skill/SKILL.md)。

## 项目布局

| 路径 | 用途 |
|---|---|
| [`clear-mind-skill/`](clear-mind-skill/) | 当前运行时源码与面向 agent 的 SSOT |
| [`archive/history/`](archive/history/README.md) | 历史设计、示例和版本溯源；非当前指令 |
| [`.enloom/`](.enloom/) | 本项目的编排状态，不是 Clear-Mind 运行时文档 |

已安装副本位于 `/Users/bigo/.agents/skills/clear-mind/`，已在 P3 与 `clear-mind-skill/` 同步；`diff -qr` 验证两者一致。后续源包变更仍需显式同步安装副本。
