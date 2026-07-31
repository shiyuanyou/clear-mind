# T012 Installed Baseline

## Verdict

`PASS` — the source-to-installed delta is fully resolved: copy four authoritative source files and remove sixteen installed-only legacy files. No unexpected installed file exists.

## Exact Copy Set

| path | pre-sync state | evidence locator |
|---|---|---|
| `SKILL.md` | exists in both trees but differs | `cmp` exit `1`; source SHA-256 `bd21bb8f...3709b`, installed `396fa56c...fe59e` |
| `references/trigger-contract.md` | exists in both trees but differs | `cmp` exit `1`; source SHA-256 `cd0a4f96...2359`, installed `d61abdce...381e` |
| `references/honest-limitations.md` | exists in both trees but differs | `cmp` exit `1`; source SHA-256 `3dc5feef...8dc0`, installed `5603ff17...1d35` |
| `references/templates/decision.md` | source-only addition | source `test -f` exit `0`; installed `test -f` exit `1`; `diff -qr` reports `Only in clear-mind-skill/references/templates: decision.md` |

## Exact Removal Set

The following sixteen paths are installed-only legacy runtime files. `diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind` reported each as `Only in /Users/bigo/.agents/skills/clear-mind`.

1. `references/analogy-framework.md`
2. `references/askbq-framework.md`
3. `references/expansion-framework.md`
4. `references/explore-method.md`
5. `references/feasibility-framework.md`
6. `references/glossary.md`
7. `references/plan-method.md`
8. `references/review-method.md`
9. `references/search-strategy.md`
10. `references/source-priority.md`
11. `references/templates/explore.md`
12. `references/templates/plan.md`
13. `references/templates/project-entry.md`
14. `references/templates/review.md`
15. `references/templates/verdict.md`
16. `references/whole-picture-first.md`

## Retained Installed Set After Sync

The installed runtime must contain exactly these four paths, byte-identical to `clear-mind-skill/`:

1. `SKILL.md`
2. `references/trigger-contract.md`
3. `references/honest-limitations.md`
4. `references/templates/decision.md`

## Unexpected Installed Files

None. The installed file listing contains the three shared paths plus exactly the sixteen removal paths above (nineteen files total). It contains no non-listed file.

## Evidence Record

- Source tree listing: `clear-mind-skill/` has exactly the four retained paths above.
- Installed tree listing: `/Users/bigo/.agents/skills/clear-mind/` has nineteen paths: three shared paths and the exact sixteen legacy paths.
- Content comparison: all three shared paths differ before P3, so all three are copy/overwrite targets rather than no-op retains.
