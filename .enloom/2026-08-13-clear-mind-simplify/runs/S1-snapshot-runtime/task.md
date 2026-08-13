# S1 · 冻结当前运行时快照

## 正目标

把**当前活**的四文件运行时（`clear-mind-skill/SKILL.md` + `references/trigger-contract.md` + `references/templates/decision.md` + `references/honest-limitations.md`）冻成一份只读快照，作为清零前的证据。快照后活文件仍保持原样，供 S2 从零写而不是就地改。

## 负目标 / 边界

- 不改活 skill、README、已有 `archive/history/` 正文、PLAYBOOK。
- 不把工作树里未提交的旧 `.enloom` fold / prompt-ssoT 卷进快照。
- 不重写 version-diary，不借机搬迁整个 `archive/history/`。
- 不安装副本。不开始写新 SKILL.md。

## 前置依赖

- 人已确认本计划和 S1 快照落点。
- **落点（已拍板）**：`archive/history/clear-mind-skill-pre-rewrite/`。不要自造 `design/_archive/`。

## 人已拍板的交接

- 四文件复制进上述目录，保持相对结构（`SKILL.md` + `references/`），内容与当时活文件一致。
- 快照目录可放一句只读说明；不要改 `archive/history/README.md` 或其它旧文。
- 用复制，不要 `git mv` 活文件——活 `clear-mind-skill/` 本步必须保持原样。

## 什么算够好

- 四份活运行时文件完整进入快照，内容与当时活文件一致。
- 快照路径写进本步 `report.md`，并标明只读。
- 活 `clear-mind-skill/` 未被本步修改。

## 尚不知道什么

- 人最终是否把快照再迁到 `design/_archive/`（仓库形态未知，不是本步的事）。
