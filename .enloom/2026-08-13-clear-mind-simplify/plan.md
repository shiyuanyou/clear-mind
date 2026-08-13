# Plan · Clear-Mind 清零重写

> 骨架，不是剧本。新事实可以改路线。未知保持未知。

## 总目标

参照 enloom v1.0「仿佛从没设计过」的清零重写，把 Clear-Mind 收成一份真正能用的决策压缩 skill。

Clear-Mind 是**可选**的决策压缩：投入执行前判断值不值得做、现在要不要做。它不是默认需求分析管线，也不启动执行。简化后应像现在的 enloom：一份活 skill、只锁住容易丢的东西、普通细节交给模型判断、顶层文档讲痛点 / 思想 / 目标。

这次**不是** 2026-08-07 prompt-ssoT 那种增量削冗余（那是 enloom v0.6.1 风格）。当前运行时只有 4 个文件、行数不多；要收的是拆文件、双写、固定表单、三种 `evidence_mode` 命名——即 enloom v0 那种 ceremony，不是字数。

## 不变量 vs ceremony

只锁容易丢的决策压缩信息。表单、命名协议、拆文件不是脊柱。

| 项 | 判断 |
|---|---|
| `direct` / `decision` 两路 | **半锁。** 不变量：用户已经决定要做时，不产决策卡、不写 Clear-Mind 文件。**未知（须人拍板）**：skill 体内是否保留 `direct`「照常把任务做完」通路，还是像 enloom 一样只在 `description` 说「别用这 skill」。后者更像 enloom；前者与「不启动执行」有张力。 |
| `worth_doing` + `do_now` 双轴 | **不变量。** 这是产品本身。两轴独立；`worth_doing=no` 要有更好问题框定或最小学习步骤；`do_now=later` 要有可观察的再评估条件。精确枚举词（yes\|conditional\|no 等）是否必须原样保留：次要，可随重写调整，但双轴语义不能丢。 |
| 事实 / 假设 / 偏好 / 建议 标签分离 | **不变量。** 没有标签分离，卡就只是一段建议，无法检查。 |
| 三种命名 `evidence_mode` | **ceremony。** 不变量是：只查会改变建议的证据；默认用眼前材料；未查 / 冲突不当事实；不要把普通不确定做成调研项目。`none\|repository\|external` 作为用户协议、以及 README 里三套可复制 prompt，按 enloom 类比应收掉。用户仍可临时说「看仓库」或「查外部」——那是模型判断，不是命名生命周期。 |
| YAML + 表格的固定 decision 模板 | **表单是 ceremony，信息清单是不变量。** 正/负目标、标签、双轴、关键冲突与现实选项、建议、必要时的下一步 / 再框定——这些要在。YAML 头、选项表、空节仍写，按 enloom 人话汇报：清单，空项省略。 |
| 独立 `honest-limitations.md` | **拆文件是 ceremony。** 若干诚实限制可能仍值得留在 SKILL 里短写（卡 ≠ 独立复核；证据以查到的为界；不验证下游执行）。写多少、是否单独成节：**未知**，不预测句子。 |
| 持久化四条件 + `.clear-mind/<created>-<project>/decision.md` | **半锁。** 不变量：默认对话内联；只在决策需要跨会话存活时才落盘；一决策一记录，不搞项目。四条具名阈值、精确路径、持久版额外栏目是否保持：**未知。** 本次未核实是否还有消费者读这条路径；现 enloom v1.1 活 SKILL 已不提 clear-mind / `review.md`。 |
| 与 Enloom 的边界 | **不变量。** 可建议，不调用，不建 `.enloom/**`，不派任务。 |
| README 三段可复制 prompt | **ceremony。** 随 `evidence_mode` 命名一起收。重写后的 README 讲痛点 / 思想 / 目标，不靠三套配方当运行时。重写后是否还留任何可复制提示：**未知**。 |
| 双语 README | **未知（须人拍板）。** enloom 自己的 `README_EN` 仍是债。本次默认同步、推迟或删除都不写成事实。 |
| 仓库是否补 AGENTS / PROGRESS / CHANGELOG / `design/_archive` | **未知（须人拍板）。** 这是开发仓库形态，不是 skill 运行时。现成 `archive/history/` 已承担溯源。对齐 enloom 形态有好处，但不是清零重写的充分条件；不选边。 |
| `description` 作为触发门 | **不变量方向。** 现 description 已是「何时用 / 何时不用」。重写时应保持触发门，不要写成说明书。最终措辞不预测。 |
| SKILL.md 语言（中 / 英） | **未知（须人拍板）。** 现活 skill 是英文；enloom v1 活 skill 是中文。 |

**禁止把「四文件粘成一份」当成这次的完成。** 那是合并，不是清零。enloom v1.0 没有把 `workflow-steps` + `evidence-contract` 拼起来，而是围绕脊柱从零写。

## 路线

全部串行。当前能识别的步骤没有可安全并行的写冲突对。

```text
人确认本计划（脊柱 + 阻塞未知）
    → S1 冻结当前四文件运行时快照
    → S2 从零写一份活 SKILL.md，活包不再带 references/
    → 人看新 skill（自然阶段边界）
    → S3 顶层 README 改成痛点 / 思想 / 目标
    → 人看文档（自然阶段边界）
    → S4 用真实决策压缩场景 dogfood
    → 人看 dogfood，决定是否安装、是否补仓库形态
```

未识别、不强行占位的步骤（人拍板后按新事实补 `task.md`）：

- 安装副本（`~/.agents/skills/clear-mind/` 目前不存在；enloom v1.0 也是 dogfood 后再装）
- 补 AGENTS / PROGRESS / CHANGELOG / 把旧 skill 迁到 `design/_archive`
- 改父仓库 `NewIdeas/README.md`
- 提交或处理工作树里未提交的旧 `.enloom` fold / prompt-ssoT（默认不混进本次）

## 每步为什么存在

| 步骤 | 为什么 |
|---|---|
| **S1 快照** | 清零要有「当时的活表面」证据，且避免 S2 在旧四文件上就地改。enloom v1.0 把整份旧 skill 归档为只读快照。没有快照，重写容易滑成合并缩写，历史也被改写。 |
| **S2 重写活 skill** | 总目标的主动作。一份 SKILL.md，只锁脊柱，普通细节留给模型。删掉活 `references/` 是同一动作的一部分，不另拆——否则两个 agent 抢 `clear-mind-skill/`。 |
| **S3 对齐顶层文档** | 总目标要求顶层文档讲痛点 / 思想 / 目标，而不是复述契约和三套 prompt。必须等 S2 落地后再写，否则 README 会描述一份还不存在的 skill。 |
| **S4 dogfood** | 静态写得像 enloom 不等于压下去会照做。prompt-ssoT 的 dogfood 只探了路由层；这次要探决策压缩本身。本步只报告，不顺手改 skill。 |

## 并行写路径

主窗口单写：`plan.md` / `state.md` / `debt.md`。子 agent 只写自己的 `runs/<step>/report.md`，串行交接写进下一步 `task.md`。

| 步骤 | 可写 | 不可写 |
|---|---|---|
| S1 | 快照目标目录（人确认的归档路径）；本步 `report.md` | `clear-mind-skill/` 活文件、README、已有 `archive/history/` 正文、其它 `.enloom` 项目 |
| S2 | `clear-mind-skill/`（新 `SKILL.md`；活 `references/` 退出运行时） | README、快照正文、`archive/history/` 旧文、安装副本 |
| S3 | `README.md`；**仅当人已拍板** 才动 `README_EN.md` 或新建 AGENTS/PROGRESS/CHANGELOG | `clear-mind-skill/`、快照、安装副本 |
| S4 | 本步 `report.md`；如需证据可写本次 dogfood 产物（对话内联为主） | skill 源、README、安装副本。发现缺陷记债，不在本步修补 |

同一步内不要再派内部小项目。

## 拆分理由

- **S1 与 S2 拆开**：快照是机械冻结；重写是设计判断。混在一步里，执行者容易对着旧文件改。仍属同一批次，因为快照单独交付几乎不服务总目标。
- **S2 不吞 README**：skill 与仓库文档是两个自然阶段、两套「够好」标准，写路径也不同。enloom v1.0 在同一版叙述里连带改了顶层文档，但那是人已经看见脊柱之后；这里显式插一个检查点。
- **S2 吞掉「删除 references/」**：同一包、同一目标（一份活 skill），拆开会变成碎片。
- **S3 不吞仓库形态**：AGENTS / PROGRESS / CHANGELOG / `design/_archive` 仍是未知。未知步骤不占位。
- **S4 独立**：验证不是实现。不在 dogfood 里改 skill。不另拆「设计样本 / 跑样本」。
- **不拆** description、标签措辞、持久化路径等微小项——那是 S2 边界内的普通细节。
- **不设固定评估步**：按需，不是流水线。

## 依赖 / 并行边界

- 本计划必须等人确认后才派 S1。阻塞项见下方「须人拍板」。
- S1 → S2：S2 把快照当旧世界只读参照，对活包从零写。
- S2 → 人看 skill → S3：README 描述已存在的 skill。
- S3 → 人看文档 → S4：dogfood 读活 SKILL；不依赖 README 三段旧 prompt。
- 无并行步。后插入步骤时：快照目录、`clear-mind-skill/`、顶层文档、dogfood 报告四处不要交叉写。
- 工作树里未提交的旧 `.enloom` fold / prompt-ssoT：**默认只读、不纳入本路线任何一步的产出或提交。**

## 已知未知

### 须人拍板（挡住第一批，或挡住后续某步）

1. **本计划的脊柱表是否接受**——尤其：`evidence_mode` 命名可收；固定 YAML/表可收；禁止四文件合并当完成。
2. **`direct` 执行通路**：只留「已决定 → 不产卡」（enloom 风格触发门），还是 skill 内继续「direct → 把用户的任务做完」。
3. **SKILL.md 用中文还是英文。**
4. **S1 快照落点**：继续用现成 `archive/history/` 下新目录，还是等人决定仓库形态后再放到 `design/_archive/`。第一批若要开工，必须给一个落点。
5. **双语 README**（挡 S3）：同步、推迟，还是删除 `README_EN.md`。
6. **是否对齐 enloom 仓库形态**（不挡 S1–S4）：AGENTS / PROGRESS / CHANGELOG / `design/_archive`。不选则本路线不做。
7. **dogfood 之后是否安装**（不挡 S1–S4）。

### 已知但不必现在选边

- 持久化精确路径与四条件枚举：S2 可在「默认内联、必要时一记录」之内判断；若写成与现路径不兼容，记债而不是假装有消费者审计。
- 诚实限制留几句：S2 边界内，不要恢复独立文件。
- README 重写后是否还留任何可复制提示：S3 边界内；默认按 enloom README 风格（痛点 / 思想 / 目标 + 指向 SKILL），不恢复三套 `evidence_mode` 配方。
- `.clear-mind/**` 的外部消费者：本次未扫其它仓库。当作未知耦合，不伪造「没有消费者」。
- 2026-08-07 留下的「enloom 仍读 `review.md`」：以当前 enloom v1.1 活 SKILL 看，像是已被 enloom 自己的清零清掉。未对所有副本做消费者审计；不当成活约束。

## 建议的第一个执行批次

等人确认脊柱和阻塞未知之后：

1. **S1** 冻结当前四文件运行时快照（不改活文件）。
2. **S2** 从零写 `clear-mind-skill/SKILL.md`，活包去掉 `references/`。

不要把 S3 / S4 塞进第一批。S2 结束后是关键节点：人先读新 skill，再决定文档和 dogfood。

建议人在开第一批时一并拍板的最小集：脊柱表、`direct` 通路、SKILL 语言、S1 落点。其余（双语、仓库形态、安装）可留到后面的检查点。

S1 落点若必须给一个建议（不是事实）：在尚未决定 `design/_archive` 之前，用 `archive/history/` 下新的只读快照目录，避免为了归档先改仓库形态。

## 边界（整条路线）

- 不把增量削冗余当成完成。
- 不预测 SKILL.md 最终全文。
- 不改父仓库；那是债。
- 不把未提交的旧 `.enloom` 变更混进本次重写。
- `PLAYBOOK.md` 是 workspace-playbook 索引，不是 Clear-Mind 运行时；本规划不改它。
- 已安装副本目前不存在；第一批不安装。
