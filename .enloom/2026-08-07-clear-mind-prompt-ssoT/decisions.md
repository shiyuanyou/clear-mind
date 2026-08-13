# Decisions

## D001 — Gate 1 接受审计提案（10 条，含修正）

- Date: 2026-08-07
- Status: active
- Decision: 接受 T001 审计的全部提案，按修正版执行：
  - P-01..P-03（PLAYBOOK 三行 run_dir/state_source 改指 archive 路径）、P-04（lifecycle 保持 `docked`，updated_at → 2026-08-07）、P-06（执行即兑现自修复条款）。
  - P-07（trigger-contract:38 阈值重述 → 指向 SKILL.md §Evidence and Persistence）、P-08（SKILL.md:38 旧证据深度句 → evidence_mode 指向句）、P-09/P-10（README/README_EN「P3」→ 版本无关表述，成对落地）。
  - P-05 不执行：Drydock Index 需要前台用户请求 + 不可变快照；三行保持 `docked` 即闭环。
  - O-1 不执行：README 阈值重述保留（用户层自足设计）。
- Why: 用户未回复 Gate 1 问题，按推荐默认（全部接受、不建 drydock）继续；P-09/P-10 由「日期化」修正为「版本无关现在时」，因为 T005 同步后日期表述会立即过时——版本无关表述才是持久对齐。
- Evidence: `runs/T001-constraint-audit/review-result.md`；词汇表核验（Contract v2 lifecycle 无 `archived`，docked=closed；drydock 需前台请求）。
