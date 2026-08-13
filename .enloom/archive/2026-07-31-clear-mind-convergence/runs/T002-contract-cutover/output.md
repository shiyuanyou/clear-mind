# T002 Contract Cutover Output

## Contract Change Map

The six in-scope source/docs paths are:

1. `clear-mind-skill/SKILL.md`
2. `clear-mind-skill/references/trigger-contract.md`
3. `clear-mind-skill/references/honest-limitations.md`
4. `clear-mind-skill/references/templates/decision.md`
5. `README.md`
6. `README_EN.md`

| Target | New canonical responsibility |
|---|---|
| `clear-mind-skill/SKILL.md` | One-pass flow: route, inspect decision-changing evidence, emit one card, then stop or recommend a handoff. |
| `references/trigger-contract.md` | Two routes only: `direct` and `decision`. |
| `references/honest-limitations.md` | Single-pass trust limits: non-independent reasoning, bounded evidence, preference conflict, record consumption, and downstream execution. |
| `references/templates/decision.md` | New canonical card for inline and threshold-triggered durable decisions. |
| `README.md`, `README_EN.md` | Public contract aligned to the same routes, axes, threshold, and suggestion-only Enloom boundary. |

The card distinguishes facts, assumptions, preferences, and recommendation; states `worth_doing=yes|conditional|no` and `do_now=now|later|no`; requires a reframe or smallest learning step for `worth_doing=no`; and persists exactly one `decision.md` only for cross-session, costly/irreversible, multi-owner, or evidence-dispute cases.

## Static Check Output

```text
$ /Users/bigo/.agents/skills/skill-creator/scripts/quick_validate.py clear-mind-skill
Skill is valid!

$ rg -n -i 'explore-method|plan-method|review-method|askbq|templates/(explore|plan|review|verdict)|verdict\.md|explore\.md|plan\.md|review\.md' clear-mind-skill/SKILL.md clear-mind-skill/references/trigger-contract.md README.md README_EN.md
(no matches)

$ git diff --check
(no output)

$ test -f clear-mind-skill/references/templates/verdict.md
old-template=present

$ git diff --exit-code -- clear-mind-skill/references/templates/verdict.md
(no output)

$ diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind
Files clear-mind-skill/SKILL.md and /Users/bigo/.agents/skills/clear-mind/SKILL.md differ
Files clear-mind-skill/references/honest-limitations.md and /Users/bigo/.agents/skills/clear-mind/references/honest-limitations.md differ
Only in clear-mind-skill/references/templates: decision.md
Files clear-mind-skill/references/trigger-contract.md and /Users/bigo/.agents/skills/clear-mind/references/trigger-contract.md differ
```

The installed copy was inspected only and remains unsynchronized by design.
