# Project State

> Target: 3-minute read, <200 lines.

## Goal

清理 Clear-Mind prompt 表面中过时的约束与冗余，简化整个 prompt，并让所有文档与声明出的 SSOT（SKILL.md 为可执行 SSOT）对齐；同步安装副本保持 parity。

## Current Phase

P1 审计 + 简化落地 已关闭（T001–T005 全部验收；T003 为 accepted-with-risk）。

- T001 审计 58 条分类 → 10 条提案（语义契约 6 项零冲突）；Gate 1 按推荐默认全部接受（D001）。
- T002 落地 8 项变更 + P-11 新 Fleet 行：PLAYBOOK 三行指针改指 archive、SKILL.md/trigger-contract 收敛双写、README×2 版本无关化；5 files / 8+/7-。
- T003 dogfood 3 样本全过（direct / decision+none / decision+repository），新 evidence_mode 指向句可达可执行；S1 端到端编辑留给真实调用。
- T004 独立复核：T002 确认 accepted；T003 修正为 accepted-with-risk（T004-I1 locator 漂移，bounded）。
- T005 安装副本同步，`diff -qr` 退出码 0（parity）。
- fold 已完成（3 个 closed 项目 → `.enloom/archive/`），仍未提交（工作树变更）。
- Compaction 未触发：state < 200 行，Accepted Results 5 条 < 10。

## Accepted Results

| result | status | evidence |
|---|---|---|
| T001 constraint audit（58 条分类 + 10 提案） | accepted (`PASS`) | `runs/T001-constraint-audit/{output,report,review-result}.md` |
| T002 proposal implementation（8 变更 + P-11） | accepted (`PASS`) | `runs/T002-proposal-implementation/{output,report,review-result}.md` |
| T003 dogfood simplified prompt（3 样本） | accepted-with-risk (`ISSUES`) | `runs/T003-dogfood-simplified-prompt/{output,report,review-result}.md` |
| T004 independent review（R6 发现 T004-I1） | accepted (`PASS`) | `runs/T004-independent-review/{output,report,review-result}.md` |
| T005 installed sync（parity 恢复） | accepted (`PASS`) | `runs/T005-installed-sync/{output,report,review-result}.md` |

## Registry

### Active Tasks

| task | status | owner |
|------|--------|-------|
| P1 phase plan | accepted | control |
| T001–T005 | accepted（T003 accepted-with-risk） | researcher / coder / tester / reviewer / installer + control |

### Promised Outputs

None.

### Pending Dependencies

| item | status | note |
|---|---|---|
| Gate 1 proposal | resolved | D001 全部接受（含修正：P-04 无 `archived` 词汇；P-05/O-1 不执行） |
| fold 提交协调 | open | 工作树未提交（104 删除 + `.enloom/archive/` + task_board 修改 + 本次 5 文件）；建议收尾时一并提交（用户可决定） |

### Broken References

| source → target | status | note |
|---|---|---|
| PLAYBOOK Fleet 三行 → 顶层已删除路径 | resolved | P-01..P-03 改指 `.enloom/archive/<run>/…`，ls 验证存在 |

### Known Exceptions

- `archive/history/**` 是溯源材料，不属于四文件运行时表面。
- S1 dogfood 未做端到端编辑（只验证路由层；留给真实调用覆盖）。

### Accepted With Risk

| item | status | note |
|---|---|---|
| Enloom 可选 Clear-Mind reader | carried | `/Users/bigo/.agents/skills/enloom/references/workflow-steps.md` 仍可选读 `review.md`，无法发现新 `decision.md` 记录（收敛项目继承） |
| T004-I1 locator 漂移 | carried | T003 S3 卡 E4 引用 `README_EN.md:69-70`，实际 `66-68`；bounded，最小返工=改指 66-68；演示产物不改写，登记兜底 |

### Rejected Reports

None.

## Archived Phases

| phase | status | archive entry |
|---|---|---|
| P1 audit + simplification | closed | `archive/P1-entry.md` |

## Human Decisions Needed

None（Gate 1 已按推荐默认完成；fold 提交时机留给用户——见 Pending Dependencies）。

## Next Review Point

若用户希望 fold + 本次变更一并提交 git，control 可代执行或用户自定；Enloom reader migration 仍为可选遗留项。
