# Review · 优化方案裁决

```yaml
created: 2026-07-01
project: clear-mind-self
stage: review (v2，基于 plan-v2.md)
status: draft
input: plan-v2.md（方案 A/B/C/D）+ research.md（5 外部来源）
```

> **Reading Budget**: ~3 min read（约 1500 字，方案 A/B 裁决干净，无需展开完整三框架）

## Uncertain Items Summary

- 方案 C 的"假设确认门不阻塞 review"折中方案未经验证 → §3（MEP）
- 用户实际使用中"信息充分"vs"信息不足"的比例未知 → §1（可行性，影响方案 A 的触发频率）

## 0. 被裁决的方案

> 四项优化：A（自适应短路）+ B（askBQ 方向推演）+ C（假设确认门）+ D（逐段验证，已不推荐）

## 1. 可行性

| 维度 | A · 短路 | B · 推演 | C · 确认门 |
|------|---------|---------|-----------|
| 性能与容量 | N/A（纯逻辑改动） | N/A | N/A |
| 失效模式 | 误判"充分"→ 丢失深度分析机会 | 推演方向没选对 → 100-200 字浪费 | 用户忽略确认门 → 无影响（门不阻塞） |
| 可维护性 | trigger-contract 3 态→4 态，清晰 | 模板加一段，方法加一句 | 边界改动，可能模糊决策 #7 |
| 实施复杂度 | 低（trigger-contract + SKILL.md + 1 新模板） | 低（2 模板 + 2 method） | 中（需调整哲学立场文档） |

**最致命的弱点**：方案 A 的"信息充分度"判断标准需要 agent 自己决定——而 agent 的判断可能因上下文饱和而出错。这是无法消除的弱点，但可以接受——因为误判的代价只是"多跑了一个完整的 clear-mind 流程"（不是改错东西）。

## 2. 他山之石

调研覆盖的 3 个外部明确信号：

| 来源 | 信号 | 对裁决的影响 |
|------|------|-------------|
| Superpowers brainstorming | "一次一问" ≠ 碎片提问；它是假设选项 + 逐段验证 | 支持方案 C（确认门升级为假设选项格式）的方向正确 |
| Superpowers #1642 | Adaptive questioning 被维护者接受：简单任务应降级 | 支持方案 A（自适应短路）——这不是 clear-mind 独有的需求 |
| Clarify skill | 5-8 问题硬上限 + 假设驱动提问 | 支持方案 C 的格式参考（A/B/C 选项），也支持方案 A（信息够就停） |
| Anthropic best practices | SKILL.md < 500 行；plan-validate-execute | 约束性：改动后仍需在安全线内 |

**历史失败归因**：Superpowers 被 #1642 指出"一次一问对简单任务过度设计"——这正是 clear-mind 当前"信息够还跑全流程"的问题镜像。修复思路一致：在入口处做复杂度/充分度判断，够就降级。

## 3. 拓展（主要矛盾）

**主要矛盾**：clear-mind 的价值在"信息不足时需要结构化裁决"——但如果它在"信息充分时也强制执行等量的结构化输出"，它就从工具变成了负担。

四种方案中，**A 直接解决这个矛盾**（不跑自己），**B 增强"信息不足"时的输出价值**（跑得更深入），**C 改善确认体验**（跑完后更高效地收敛）。D 在另一个维度（交互节奏）上进攻，但代价是推翻决策 #7。

### MEP

**本轮立即做（A + B，合计 < 1 小时）**：

A 的落地路径：
1. `trigger-contract.md`：`clear-mind` 分支加 split（信息充分→condensed verdict）
2. `SKILL.md`：First Move 段补 condensed 说明
3. 新增 `templates/verdict.md`（condensed 输出模板，~15 行）

B 的落地路径：
4. `templates/plan.md`：§3 askBQ B 后加 `### 方向推演` 段（~5 行模板）
5. `plan-method.md`：§3 衔接段补"方向推演"说明（~3 行）
6. `askbq-framework.md`：模块 B 尾部补调用说明（~3 行）

**推迟到狗粮后（C）**：
- 等跑一次完整 explore→plan→review 狗粮，观察 Summary Confirmation Gate 在实战中的效果
- 如果用户确实出现了"翻全文找不确定项"的痛苦 → 落地 C
- 如果用户自然阅读中已经确认了关键项 → C 可能是过度工程

## 4. 三态裁决

- ☐ **KILL-OR-REFRAME** —— 不适用
- ☑ **CONDITIONAL** —— 方案 A + B 本质正确且低成本，但需要满足：

  **硬条件 H1（本轮即可满足）**：
  - 确认改动后的 SKILL.md 仍在 500 行以内（Anthropic 约束）
  - trigger-contract `clear-mind` 分支的 split 逻辑不与现有 `light` 分支冲突

  **软条件 S1**：
  - 方案 C 等待狗粮验证——不阻塞 A+B 的落地，但应在狗粮后重新裁决

- ☐ **WORTH-IT** —— 方案 A+B 实质上是 WORTH-IT 级别（低成本、零风险、直接命中两个用户验证过的痛点），但 CONDITIONAL 更准确：因为方案 C 的正确性依赖狗粮，而方案 C 是否纳入会影响 skill 的最终形态

## 5. Handoff

**立即执行（A + B）**：6 处文件编辑 + 1 个新模板文件。改动清单见 §3 MEP，具体如下：

| # | 文件 | 改动 |
|---|------|------|
| 1 | `trigger-contract.md` | `clear-mind` 分支加 split → condensed verdict |
| 2 | `SKILL.md` | First Move 段补 condensed 说明 |
| 3 | 新增 `templates/verdict.md` | condensed 输出模板 |
| 4 | `templates/plan.md` | §3 后加 `### 方向推演` |
| 5 | `plan-method.md` | §3 补方向推演说明 |
| 6 | `askbq-framework.md` | 模块 B 尾部补调用说明 |

**同时修（README 遗留 TODO）**：
| # | 文件 | 改动 |
|---|------|------|
| 7 | `explore-method.md:104` | `.enloom/runs/` → `.enloom/<project>/runs/` |
| 8 | `README.md` | 同步 TODO 列表到 v0.3 实现后状态 |

**狗粮后裁定**：方案 C + 是否需要修订决策 #7。

> 建议用 enloom 跑这 8 项改动（既是 dogfood clear-mind，也是 dogfood enloom 在文档类任务上的可用性——双向收益）。或者直接在当前 session 手改——改动量极小。
