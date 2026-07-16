# Clear-Mind

> 一个可选的预提交澄清与方案裁决 skill。
>
> An optional pre-commitment clarification and solution-adjudication skill.

Clear-Mind 帮助你在**投入执行之前**，把一个原始想法、模糊需求或 proposal 变成更清晰的问题和经过推理的方向。它可以在 Enloom 等执行编排 skill 之前运行，但**不是硬性门槛**：两个 skill 都可以独立使用。

> Clear-Mind helps turn a raw idea, vague requirement, or proposed feature into a clearer problem and a reasoned direction **before** committing to execution. It can run before an execution-orchestration skill such as Enloom, but it is **not a hard gate**: either skill may be used independently.

## 当前流程

```text
(可选) explore  →  plan  →  review
                   A-F       二次压力测试

信息已足够 → condensed verdict（精简裁决）
```

> Current flow

- **explore** 是可选的。它收集和整理素材、语义线索，并给出信息充分性判断；不做裁决。
- **plan** 澄清诉求、识别首要约束，一次性输出全部 askBQ **A-F** 模块。
- **review** 通过可行性、类比和主要矛盾检查对 plan 的结论进行压力测试，最终给出三态裁决：`WORTH-IT`（值得做）、`CONDITIONAL`（有条件）、`KILL-OR-REFRAME`（终止或重构）。
- 当答案已显而易见时，Clear-Mind 会写一份简短的**精简裁决**，不跑完整流程。

可执行的 SSOT 和精确操作规则见 [clear-mind-skill/SKILL.md](clear-mind-skill/SKILL.md)。

## 产物

每次运行的工作产物放在 `.clear-mind/<created>-<project>/` 下：

```text
.clear-mind/
  <created>-<project>/
    explore.md     # 可选：素材与信息充分性判断
    plan.md        # 诉求 / 第一性原理 / askBQ A-F
    review.md      # 压力测试后的裁决与交接
    verdict.md     # 仅精简路径
```

这些文件是接口，不是强制下游工作流。后续 skill 可以把它们当上下文读，但 Clear-Mind 不要求它必须这样做。

## 项目布局

| 路径 | 用途 |
|---|---|
| [`clear-mind-skill/`](clear-mind-skill/) | 当前运行时源码与面向 agent 的 SSOT |
| [`archive/history/`](archive/history/README.md) | 历史设计、自举记录、示例和版本溯源；非当前指令 |
| [`.enloom/`](.enloom/) | 本项目的 Enloom 编排状态，不是 Clear-Mind 的运行时文档 |

## 历史与已安装副本

历史素材保留并索引在 [archive/history/README.md](archive/history/README.md)。归档快照可能包含已废止的规则或失效链接；操作指引请使用当前 skill 包。

已安装副本位于 `/Users/bigo/.agents/skills/clear-mind/`，于 2026-07-12 与 `clear-mind-skill/` 同步（源包 v0.5），`diff -qr` 验证两者零差异。后续以 `clear-mind-skill/` 为权威源，源有变动时重新同步已安装副本。
