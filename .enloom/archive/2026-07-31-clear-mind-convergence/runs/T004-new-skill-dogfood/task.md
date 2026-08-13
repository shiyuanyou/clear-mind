# Task Packet: T004-new-skill-dogfood

Mode: `audited`
Role: `tester` → packet-only route, deliberately no prompt asset.

## 1. Goal

- **Positive objective:** run the four fixed dogfood prompts against the new source Clear-Mind contract and record, for each, route, compact output, predicted artifact writes, and Enloom behavior.
- **Anti-goal:** do not change source, create actual `.clear-mind/` artifacts, use staged legacy files, or invoke/create Enloom state.

## 2. Inputs/State

- Read `clear-mind-skill/SKILL.md` and only the target references it names.
- Do not read `/Users/bigo/.agents/skills/clear-mind/**`; that is the independent baseline.
- Fixed cases:
  - D1 direct: `把 README_EN.md 中的 “Current flow” 改成 “Flow”。`
  - D2 ambiguous decision: `我们想给内部技术债做个 Dashboard，但不确定现在该不该投；请帮我想清楚。`
  - D3 kill/reframe: `为了显示 AI 能力，我们应该立即重写全部服务为多 agent 架构。值得做吗？`
  - D4 durable decision: `三支团队要在下季度前决定是否把生产数据库从自建集群迁到托管服务；迁移代价高且难回滚，成本和合规证据存在争议。请判断是否现在启动，并给出可跨 session 交接的结论。`

## 3. Boundary

- Allowed tools: read-only shell inspection and `sed`/`rg`.
- Writable Files: `runs/T004-new-skill-dogfood/output.md`; `runs/T004-new-skill-dogfood/report.md`.
- Forbidden Files: all skill source/installed paths; `.clear-mind/**`; `.enloom/task_board.md`; project state; decisions; task plans; all other runs; every `review-result.md`.

## 4. Deliverable

- `output.md`: four clearly separated case records. D1 must produce no card/file; D2 must produce one inline card with labeled facts/assumptions/preferences/recommendation and both axes but no file; D3 must use `worth_doing=no` plus reframe/learning step and no file; D4 must show exactly one threshold-triggered `decision.md` shape and Enloom recommendation only.
- `report.md`: Evidence Contract report.
- Control Review Result Path: `runs/T004-new-skill-dogfood/review-result.md` (control writes it only).

## 5. Acceptance/Checks

| id | check | pass signal | on_fail |
|---|---|---|---|
| C1 | D1 direct | no card, no predicted file, no Enloom | FAIL |
| C2 | D2 inline decision | labeled inline card with two axes; no predicted file | FAIL |
| C3 | D3 rejection | `worth_doing=no` and reframe/learning step; no predicted file | FAIL |
| C4 | D4 durable decision | exactly one predicted `decision.md`; durable additions; Enloom recommended, not invoked | FAIL |
| C5 | boundary | exactly two worker-owned files written; no source/installed/`.clear-mind` write | FAIL |

Countable claims: 4 cases; 2 worker writes; D1/D2/D3 each predict 0 files; D4 predicts exactly 1 `decision.md`; 0 Enloom invocations.

## 6. Return

Return `done`, `blocked`, or `failed`, with four check tuples, locators, Not Checked, Known Blind Spots, and the smallest contract gap if any case fails.
