# S1 Report · 冻结当前运行时快照

## 做了什么

用 `cp`（不是 `git mv`）把当时活的四文件运行时复制进已拍板落点，保持相对结构，并在快照目录放了一句只读说明。活 `clear-mind-skill/` 本步一字未改。未动 `archive/history/README.md`、其它旧文、README、PLAYBOOK。未把工作树里未提交的旧 `.enloom` fold / prompt-ssoT 卷进快照。

这让 S2 有一份只读的「当时活表面」，可以从零写，而不是对着旧四文件就地改。

## 产出在哪里

只读快照（相对仓库根）：

```
archive/history/clear-mind-skill-pre-rewrite/
  README.md                                          # 一句只读说明
  SKILL.md
  references/trigger-contract.md
  references/honest-limitations.md
  references/templates/decision.md
```

`README.md` 正文：`只读快照：2026-08-13 清零重写前的四文件活运行时。不是当前指令。`

未写入：新 SKILL、活 `references/` 删除、顶层 README、`archive/history/` 既有正文、安装副本、共享 `plan.md` / `state.md` / `debt.md`。

## 验证

四文件与当时活文件字节一致；`diff -q` 四对均无输出。SHA-256：

| 文件 | SHA-256 |
|---|---|
| `SKILL.md` | `d68ea2f2e48fa64b35437059cb563aa84591d16e719d0e9e56e994af30b8ee1d` |
| `references/trigger-contract.md` | `2db2ffd52a9a5d51335b118b22f50f7bde0b3d4a1ff7a5dad4ea2994def5b9b1` |
| `references/honest-limitations.md` | `3dc5feef3e62ea804de2405e0a501e49fa73216da0ece3dcc586c81916a88dc0` |
| `references/templates/decision.md` | `24584c0328e41ce98a402ffebbb237f7db3ef973d124a5164da0f1f85df82e80` |

行数：61 / 44 / 23 / 61（活与快照相同，合计 189）。

活 `clear-mind-skill/` 相对本步开始时无改动。本步开始前该目录已有两处相对 HEAD 的未提交改动（各 1 行），本步结束后仍是这两处、内容未变：

- `clear-mind-skill/SKILL.md`：Evidence 段改为指向 `evidence_mode` + `trigger-contract.md`
- `clear-mind-skill/references/trigger-contract.md`：Route 步骤 5 改为指向 SKILL.md 持久化阈值

这两行是 prompt-ssoT（T002）留在工作树里的活文件改动，不是 `.enloom` 项目目录。快照冻的是**当时磁盘上的活运行时**（含这两行），不是 HEAD。快照目录内无 `.enloom`、无 prompt-ssoT 卷、无其它 `.clear-mind` 产物。

`git status --short -- archive/history/README.md archive/history/version-diary.md` 为空。新增仅为 `?? archive/history/clear-mind-skill-pre-rewrite/`。

## 新债 / 路线变化

无路线变化。S1 → S2 仍成立：S2 把本快照当旧世界只读参照，对活包从零写。

建议主窗口记入 `debt.md`（本步不写共享状态）：

| 提议 id | 债 | 备注 |
|---|---|---|
| D7 | 快照 = 工作树活文件，≠ HEAD | 含 prompt-ssoT 两处未提交一行改动。这是「当时活表面」，不是缺陷。将来提交旧 `.enloom` / prompt-ssoT 时不要回头改这份快照。 |
| D8 | `archive/history/README.md` 的 Contents 表尚未列入本快照目录 | 本步按边界未改该 README。是否补一行交给后续文档步或人拍板仓库形态时一并处理。 |

既有 D2（未提交的旧 `.enloom` fold / prompt-ssoT）仍然成立，且与 D7 相关：活 skill 那两行也还没提交。S2 会从零覆盖活 `SKILL.md` 并让活 `references/` 退出运行时，所以这两行不会挡住重写。

## 需要主窗口决定什么

**不挡 S2。** 人已拍板的落点已落地。

可选、非阻塞：

1. 是否接受「快照冻工作树而非 HEAD」（建议接受：任务要求冻当时活文件）。
2. 是否在后续某步给 `archive/history/README.md` 补一行索引（建议推迟到仓库形态检查点，避免本批改旧文）。

建议主窗口更新 `state.md`：S1 完成；快照只读路径为 `archive/history/clear-mind-skill-pre-rewrite/`；可派 S2。
