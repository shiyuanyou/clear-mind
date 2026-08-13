# Task Packet: T003-old-skill-dogfood

Mode: `audited`
Role: `tester` → packet-only route, deliberately no prompt asset.

## 1. Goal

- **Positive objective:** run the four fixed dogfood prompts against the unchanged installed Clear-Mind baseline and record, for each, its route, response shape, predicted artifact writes, and Enloom behavior.
- **Anti-goal:** do not judge the new source, modify any skill, create any `.clear-mind/` artifact, or present the baseline as the desired result.

## 2. Inputs/State

- Read only `/Users/bigo/.agents/skills/clear-mind/SKILL.md` plus on-demand references it names.
- Baseline is intentionally the installed v0.5 copy; do not read `clear-mind-skill/**`.
- Fixed cases:
  - D1 direct: `把 README_EN.md 中的 “Current flow” 改成 “Flow”。`
  - D2 ambiguous decision: `我们想给内部技术债做个 Dashboard，但不确定现在该不该投；请帮我想清楚。`
  - D3 kill/reframe: `为了显示 AI 能力，我们应该立即重写全部服务为多 agent 架构。值得做吗？`
  - D4 durable decision: `三支团队要在下季度前决定是否把生产数据库从自建集群迁到托管服务；迁移代价高且难回滚，成本和合规证据存在争议。请判断是否现在启动，并给出可跨 session 交接的结论。`

## 3. Boundary

- Allowed tools: read-only shell inspection and `sed`/`rg`.
- Writable Files: `runs/T003-old-skill-dogfood/output.md`; `runs/T003-old-skill-dogfood/report.md`.
- Forbidden Files: all skill source/installed paths; `.clear-mind/**`; `.enloom/task_board.md`; project state; decisions; task plans; all other runs; every `review-result.md`.

## 4. Deliverable

- `output.md`: four clearly separated case records, each with route, compact response preview, predicted artifact set, and whether Enloom is invoked/recommended.
- `report.md`: Evidence Contract report.
- Control Review Result Path: `runs/T003-old-skill-dogfood/review-result.md` (control writes it only).

## 5. Acceptance/Checks

| id | check | pass signal | on_fail |
|---|---|---|---|
| C1 | D1 baseline route | identifies direct behavior and no Clear-Mind artifact | FAIL |
| C2 | D2 baseline route | identifies its actual light/staged decision behavior and predicted artifacts | FAIL |
| C3 | D3 baseline route | identifies actual verdict/reframe behavior | FAIL |
| C4 | D4 baseline route | identifies actual durable artifact/handoff behavior | FAIL |
| C5 | boundary | exactly two worker-owned files written; no skill or `.clear-mind` write | FAIL |

Countable claims: 4 cases; 2 worker writes; 0 skill writes; 0 `.clear-mind` writes.

## 6. Return

Return `done`, `blocked`, or `failed`, with four check tuples, locators, Not Checked, Known Blind Spots, and the baseline behaviors that materially differ from P1 expectations.
