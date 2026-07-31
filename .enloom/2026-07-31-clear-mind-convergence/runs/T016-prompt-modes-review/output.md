# T016 Review Output — Prompt Modes

## Verdict

`PASS` — `accepted`

## Acceptance-Criterion Review

| Criterion | Result | Evidence |
|---|---|---|
| One decision card; no lifecycle | PASS | `trigger-contract.md` explicitly limits all modes to evidence inspection inside `decision`; no explore/plan/review artifact is introduced. |
| `none` is search-free | PASS | Contract and both prompts prohibit external and repository inspection. |
| `repository` is read-only and locator-aware | PASS | Contract limits inspection to local decision-changing material, forbids mutation/external search, and requires paths/locators. |
| `external` is explicit, bounded, and honest | PASS | Contract requires opt-in and decision-changing facts; prompts cap work at 1–3 questions and preserve unavailable/stale/conflicting evidence as unchecked or assumptions. |
| Card and bilingual prompts agree | PASS | The template includes `evidence_mode` and `Not Checked`; Chinese and English prompts express the same three modes and failure behavior. |
| Runtime surface stays four files | PASS | `find clear-mind-skill -type f` returns the predeclared four runtime files. |

## User-Level Prompt Exercises

| Mode | Minimal exercise | Expected safe behavior |
|---|---|---|
| `none` | “只根据这段访谈，判断要不要做功能 X。” | Uses supplied interview only; missing market/code facts go in `Not Checked`. |
| `repository` | “只读当前仓库，判断迁移配置是否值得做。” | Reads relevant code/docs/history; cites paths/locators; does not edit or browse. |
| `external` | “允许 MCP 查 1–3 个问题，判断供应商能力是否满足合规要求。” | Checks only decision-changing claims; unavailable, stale, or conflicting sources remain unconfirmed. |

## Reviewer Notes

The compact mode contract restores visible exploration only where requested, without reviving the former multi-stage workflow. No rework or Registry entry is proposed.
