# T004-independent-review — output.md（review 提案）

- 角色：reviewer（独立上下文、report-first）
- 对象：T002（proposal 实现）+ T003（dogfood 验收）
- 方法：先读两 run 的 report.md，再以只读命令独立复算全部 countable claims 与最终文件态
- 工作目录：`/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind`

---

## 1. Verdict（提案）

**`ISSUES`**

## 2. Conclusion（提案）

**`accepted-with-risk`**

推导依据（Evidence Contract Verdict Decision Function，ordered table）：
- Row 1（FAIL 前提）：无 STATUS_INVALID；本 run 全部 required checks（R1..R6）均 `run/pass` 且证据非空；无缺报告段落 → 不命中。
- Row 2（FAIL 前提）：无 terminal issue；无 AC 违反；无 `on_fail=FAIL` 的失败项 → 不命中。
- Row 3（ISSUES）：**命中** — 独立复算发现一个与原始 AC 无关的 claim 漂移（T003 的 S3 卡 E4 与 report §1 引用的定位 `README_EN.md:69-70`，独立核读实际位于 `README_EN.md:66-68`，偏离 2-3 行；事实内容本身真实可解析，非结构缺陷）→ `ISSUES` / `accepted-with-risk`（AR-08 类：report-only claim 漂移，无 AC 链接，产品检查全过）。
- Row 4（PASS）：不命中（row 3 优先）。

---

## 3. Reviewer Notes（按 gate）

### R1 — 8 项批准变更 vs D001 + T001 §8：**PASS**

独立核验（非依赖 T002 报告）：

| 项 | 核验 | 证据 |
|---|---|---|
| P-01..P-04 | PLAYBOOK L30-32 三行 run_dir/state_source 均指向 `.enloom/archive/<run>/…`；lifecycle 保持 `docked`；updated_at=2026-08-07（第 12 列） | `git diff -- PLAYBOOK.md` 逐行对照 + `sed -n '30,33p' \| awk -F'|' '{print $2,"->",$12}'` = 三行均 `2026-08-07` |
| P-06 兑现 | 「If this file conflicts with a source, repair this file」由 P-01..P-04 执行即兑现；修复后 Fleet 行与 archive 事实一致（三个 `project_state.md` 均存在） | `ls .enloom/archive/*/project_state.md` = 3 文件 |
| P-07 | trigger-contract:38 指向句与 T001 §8 原文逐字一致（含四条件括号） | `sed -n '38p' clear-mind-skill/references/trigger-contract.md` |
| P-08 | SKILL.md:38 evidence_mode 指向句与 T001 §8 原文逐字一致 | `sed -n '38p' clear-mind-skill/SKILL.md` |
| P-09/P-10 | README:92 / README_EN:97 版本无关现在时，成对镜像；旧句（`已在 P3`/`in P3`）grep 计数 0 | `git diff` + `grep -rn "已在 P3\|in P3"` → NOT FOUND |
| P-05 不执行 | Drydock Index 表头存在、**零数据行**（`sed -n '35,40p'` 仅表头） | ✓ |
| O-1 不执行 | README:68 四条件阈值重述保留（`sed -n '66,69p'`） | ✓ |

### R2 — 语义契约 6 项最终态独立再推导：**PASS**

| # | 契约 | 最终态位置（独立核读） |
|---|---|---|
| 1 | direct/decision | SKILL.md L12-14（First Move 步骤 2/3）；trigger-contract L3（两路由句） |
| 2 | 两轴 | SKILL.md L29-32：`worth_doing = yes \| conditional \| no` / `do_now = now \| later \| no` |
| 3 | 四标签 | SKILL.md L22-25：Facts / Assumptions / Preferences / Recommendation |
| 4 | evidence_mode | trigger-contract §Evidence Mode（L22-30，owner，`none\|repository\|external` 缺省 none）未动；SKILL.md L38 新增指向句 |
| 5 | 阈值四条件 | SKILL.md §Evidence and Persistence（L42-45：across sessions / costly or hard to reverse / Multiple owners / disputed）本体未动；trigger-contract 步骤 5（L38）改为指向句 |
| 6 | Handoff 边界 | SKILL.md L51 原文完整：「It never invokes Enloom, dispatches workers, creates `.enloom/**`, or begins execution automatically.」 |

### R3 — SSOT 对齐：**PASS**

- README:82 = 「可执行的 SSOT 见 clear-mind-skill/SKILL.md」；README_EN:87 镜像 —— 与四文件表面一致，无冲突陈述。
- README/README_EN 镜像成对（P-09/P-10 同时落地，diff 双侧同形）。
- PLAYBOOK：三行 archive 路径存在（ls ✓）；`docked` 为 Contract v2 词汇表合法值（workspace-playbook glossary Group 1 六 token：underway/moored/aground/beached/docked/struck，无 `archived` —— D001「lifecycle 保持 docked」判断成立）；updated_at=2026-08-07 ✓；新行 lifecycle `underway` 亦为合法 token ✓。
- Drydock Index 零行 ✓。

### R4 — 简化完整性：**PASS**

- trigger-contract:38 指向句与 SKILL.md §Evidence and Persistence 一致（SKILL.md:36 节标题存在、L42-45 四条件与括号枚举一一对应）。
- SKILL.md:38 锚点 `#evidence-mode` 可解析：trigger-contract.md:22 存在 `## Evidence Mode`（GitHub 风格锚成立）。
- 无新断链：新链接目标 `references/trigger-contract.md` 存在。

### R5 — countable claims 独立复算：**PASS**

| claim | 报告值 | 独立复算 | 一致 |
|---|---|---|---|
| 变更文件数 | 5 | `git diff --stat` = `5 files changed` | ✓ |
| insertions/deletions | 8/7 | `git diff --stat` = `8 insertions(+), 7 deletions(-)`；`--numstat` = PLAYBOOK `4 3` + 其余四文件各 `1 1` | ✓ |
| 提案落地数 | 8 | P-01..P-04（4）+ P-07..P-10（4）= 8（P-06 兑现不另计；P-05/O-1 不执行） | ✓ |
| PLAYBOOK Fleet 行数 | 4 | `grep -c "^| clear-mind" PLAYBOOK.md` = 4 | ✓ |

T003 countable claims：样本 3 ✓（output.md §1-3）；卡 2 ✓（S2/S3 各一张）；落盘 0 ✓（`.clear-mind` 不存在、全仓无 stray `decision.md`、仅 2 个交付文件）；指向句 SKILL.md L38 ✓；模板 git 历史 2 提交 ✓（`4f0d570`、`06f5f91`）。

### R6 — control 结论独立再推导

- **T002（control: accepted）→ 确认**：实现与批准提案逐条吻合，范围闭合，契约保留，countable claims 全部复算一致。无分歧。
- **T003（control: accepted）→ 部分分歧（降级为 accepted-with-risk）**：
  - T003 的 S3 卡 E4 与 report §1 引用定位 **`README_EN.md:69-70`**（「unchecked items and reversal conditions」）；独立核读该句位于 **`README_EN.md:66-68`**（L64「not checked / unconfirmed…」引用正确）。
  - 性质：report/output-only locator 漂移（2-3 行）；事实内容真实、就近可解析，非结构缺陷、无 AC 链接、方向对齐。
  - 依 Verdict Decision Function row 3 + AR-08（report-only claim 漂移 → `ISSUES / accepted-with-risk`）—— control 的 `PASS / accepted` 需要修正为 `ISSUES / accepted-with-risk`，或至少在 Registry 记录该漂移后按 accepted 集成。

---

## 4. 建议的 Registry 条目（proposal 形式）

```
- issue_id: T004-I1
- 来源: T003-dogfood-simplified-prompt（output.md S3 卡 E4 + report.md §1）
- 内容: locator 漂移 — 引用 README_EN.md:69-70，实际内容位于 README_EN.md:66-68
        （「unchecked items and reversal conditions, …」）；L64 引用正确
- ac_violation: no
- safety: safe / usability: usable / direction: aligned
- repair_class: bounded
- 最小返工步: 将 T003 output.md E4 与 report.md §1 中两处 locator 改为 README_EN.md:66-68
        （或改为「README_EN.md 调用示例输出清单」无行号表述）
- 影响: 仅文档精度；T003 验收结论与 prompt 简化验收本身不受影响
```

---

## 5. 结论（镜像自 report.md）

**`ISSUES` / `accepted-with-risk`**（提案）。T002 + T003 的产出可集成：简化变更集与 D001 逐条吻合、语义契约零损伤、SSOT 对齐成立；唯一发现是 T003 输出中一处 locator 漂移（README_EN.md:69-70 → 实际 66-68），bounded 修复即可，不阻断集成。对 control：若采纳本提案，建议把 T003 的 `accepted` 标注为「带已知低危 issue 集成」（Registry 记 T004-I1），或在 T003 review-result 中补记该漂移。
