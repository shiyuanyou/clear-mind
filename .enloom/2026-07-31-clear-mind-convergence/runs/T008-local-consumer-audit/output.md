# T008 Local Legacy-Consumer Audit

## Scope and classification

`live` means a current entry route or root documentation directs a user/agent to the target. `historical` means an archive or closed Enloom run records a past design or execution. `stale` means an on-disk legacy source file links to another legacy source file, but the current route no longer reaches either file. Mentions in this task packet and P2 control state are audit inputs, not consumers.

## Live-route result

- `clear-mind-skill/SKILL.md:52-56` names only `trigger-contract.md`, `templates/decision.md`, and `honest-limitations.md` as its live reference map.
- `README.md:38-57` and `README_EN.md:38-57` point to `decision.md` and `SKILL.md`, and label `archive/history/` non-current.
- The direct-link scan of `SKILL.md`, both READMEs, and `PLAYBOOK.md` found no legacy target link. No `.clear-mind/` directory exists in this workspace.

## Inventory

| Legacy target | In-workspace consumers / locators | Classification | Smallest safe action |
|---|---|---|---|
| `explore-method.md` | Stale source links: `plan-method.md:3,13`; `source-priority.md:5`; `search-strategy.md:3`; `templates/explore.md:3`. Historical matches: `archive/history/**`; closed `.enloom/2026-07-01-clear-mind-fixes/**`, `.enloom/2026-07-10-clear-mind-doc-focus/**`, and convergence `T001/**`. | stale | delete source with the other retired sources; preserve records |
| `plan-method.md` | Stale source links: `askbq-framework.md:3`; `explore-method.md:19,36`; `whole-picture-first.md:3`; `source-priority.md:11`; `templates/explore.md:3`; `templates/plan.md`; `glossary.md`. Historical matches: `archive/history/**`; closed 2026-07-01/10 Enloom runs; convergence `T001/**`. | stale | delete source with the other retired sources; preserve records |
| `review-method.md` | Stale source links: `askbq-framework.md:169`; `feasibility-framework.md:3,81`; `analogy-framework.md`; `expansion-framework.md:48`; `templates/review.md`; `glossary.md`. Historical matches: `archive/history/**`; closed 2026-07-01/10 runs; convergence `T001/**`, `T003/**`, `T007/**`. | stale | delete source with the other retired sources; preserve records |
| `askbq-framework.md` | Stale source links: `plan-method.md:3,137,158`; `whole-picture-first.md:3`; `templates/plan.md`; `glossary.md`. Historical matches: `archive/history/**`; closed 2026-07-01/10 runs; convergence `T001/**`. | stale | delete source with the other retired sources; preserve records |
| `source-priority.md` | Stale source links: `explore-method.md:3,60,74,179`; `search-strategy.md:3,105,120`; `templates/explore.md`; `glossary.md`. Historical matches: `archive/history/2026-06-30-clear-mind-v0.2-explore-design.md`; closed 2026-07-10 runs; convergence `T001/**`. | stale | delete source with the other retired sources; preserve records |
| `search-strategy.md` | Stale source links: `explore-method.md:3,61`; `source-priority.md:5`; `templates/explore.md`; `glossary.md`. Historical matches: `archive/history/2026-06-30-clear-mind-v0.2-explore-design.md`; closed 2026-07-10 runs; convergence `T001/**`. | stale | delete source with the other retired sources; preserve records |
| `feasibility-framework.md` | Stale source links: `review-method.md:5`; `askbq-framework.md:169`; `analogy-framework.md`. Historical matches: `archive/history/2026-06-30-clear-mind-v0.1-design.md`, `archive/history/2026-07-01-clear-mind-v0.3-optimization-design.md`; closed 2026-07-10 runs; convergence `T001/**`. | stale | delete source with the other retired sources; preserve records |
| `analogy-framework.md` | Stale source links: `review-method.md:5`; `askbq-framework.md:169`. Historical matches: the same two archive design records; closed 2026-07-10 runs; convergence `T001/**`. | stale | delete source with the other retired sources; preserve records |
| `expansion-framework.md` | Stale source links: `review-method.md:5,68`; `askbq-framework.md:169`; `templates/review.md`. Historical matches: the same two archive design records; closed 2026-07-10 runs; convergence `T001/**`. | stale | delete source with the other retired sources; preserve records |
| `whole-picture-first.md` | Stale source links: `explore-method.md:3,149`; `plan-method.md:3,63,153`; `review-method.md`; `askbq-framework.md:3,175`; `source-priority.md:96`; `templates/explore.md`; `templates/plan.md`. Historical matches: `archive/history/**`; closed 2026-07-10 runs; convergence `T001/**`. | stale | delete source with the other retired sources; preserve records |
| `glossary.md` | No legacy-source inbound link found. Historical matches: `archive/history/2026-06-30-clear-mind-v0.1-design.md`, `archive/history/2026-06-30-clear-mind-v0.2-explore-design.md`, `archive/history/2026-07-01-clear-mind-v0.3-optimization-design.md`, and closed 2026-07-10 run artifacts. | none | delete source; preserve records |
| `templates/explore.md` | Stale source links: `explore-method.md:3,159`; `templates/plan.md`; `glossary.md`. Historical matches: `archive/history/**`; closed 2026-07-10 runs; convergence `T001/**`, `T003/**`. | stale | delete source with the other retired sources; preserve records |
| `templates/plan.md` | Stale source links: `askbq-framework.md:98`; `plan-method.md:147`; `whole-picture-first.md`; `glossary.md`. Historical matches: `archive/history/**`; closed 2026-07-01/10 runs; convergence `T001/**`, `T003/**`. | stale | delete source with the other retired sources; preserve records |
| `templates/review.md` | Stale source links: `review-method.md`; `glossary.md`. Historical matches: `archive/history/**`; closed 2026-07-10 runs; convergence `T001/**`, `T003/**`. | stale | delete source with the other retired sources; preserve records |
| `templates/verdict.md` | No legacy-source inbound link found. Historical matches: closed 2026-07-01 runs; convergence `T001/**`, `T002/**`, `T003/**`, `T007/**`, plus `project_state.md:97` as a P2 gate mention. | none | delete source; preserve records and the P2 gate |
| `templates/project-entry.md` | No legacy-source inbound link found. Historical matches: closed 2026-07-10 audit and convergence `T001/**`. | none | delete source; preserve records |

## Evidence Record

### Facts

- `C2` scan command: `rg -n --hidden --glob '!**/.git/**' -e 'explore-method\\.md|...|whole-picture-first\\.md|glossary\\.md|templates/(explore|plan|review|verdict|project-entry)\\.md' .`; it covered source, root docs, `.enloom`, and `archive/history` within the workspace.
- `find . -type d -name '.clear-mind' -print` returned no directory.
- `find clear-mind-skill/references -maxdepth 2 -type f` confirms all 16 targets still exist alongside the new `templates/decision.md`.
- `git status --short` and `git diff --name-only` show pre-existing P1 changes only; this task wrote no source/config/state file.

### Hypothesis (unverified)

Deleting the 16 targets together is the smallest local cleanup because their only non-historical inbound links are among the same disconnected legacy set. This proposal excludes external consumers and should not be executed until T009 completes.

## Proposed deletion boundary

Delete only the 16 named source files in one bounded P2 change. Do not rewrite or delete `archive/history/**`, closed `.enloom/**`, the current convergence record, or any future `.clear-mind/**` record. The current P2 control mention in `project_state.md:97` remains valid until control closes the phase.
