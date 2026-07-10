# T002 Target IA Proposal — Clear-Mind Documentation Focus

## Status

Proposal only. No source docs, process artifacts, installed skill copy, or state files were modified.

## 0. Grounding Summary

This proposal uses the accepted T001 findings, with the T001 review caveat that broad grep bucket counts were accepted-with-risk and must not be used as exact gates. The concrete accepted findings used here are:

- High-priority current-reference drift: `clear-mind-skill/references/whole-picture-first.md:11,49` still says A/B/E while current mainline is A-F.
- `README.md` is current-mainline but overloaded with v0.5 diary / MEP / TODO / version history.
- Missing or out-of-scope process references exist at `README.md:17`, `clear-mind-skill/references/askbq-framework.md:163`, and `design/2026-07-01-clear-mind-v0.5-subagent-design.md:7,13,316-319`.
- `design/**`, `.clear-mind/**`, old `.enloom/**`, and `clear-mind-skill/references/examples/clear-mind-self-dogfood.md` are historical/process material or archive candidates, not default current-read path.
- Installed copy currently matches source; future source edits should intentionally drift until sync is separately approved.

## 1. Proposed Information Architecture Principle

| Layer | Meaning | Default reader? | Policy |
|---|---|---:|---|
| **Current SSOT** | Current operational rules for an agent running Clear-Mind now | Yes | Must contain only current rules: A-F plan, review as second-pass stress test, explore optional, condensed verdict, file protocol. |
| **Current reference** | Method/framework/template docs loaded on demand by `SKILL.md` | Yes, selective | Keep path-valid and current; remove or caveat migration narrative that reads like active instruction. |
| **Human overview** | Project landing page for humans | Yes | Slim status + how it works + package links + history pointer. Not a diary. |
| **Historical provenance** | Old specs, dogfood/process runs, prior Enloom runs, version diary | No | Preserve under `archive/history/` with index, snapshot caveats, and known broken-link notes. |
| **Installed copy** | Runtime deployed copy at `/Users/bigo/.agents/skills/clear-mind/` | Context only | Read-only this round. Source cleanup intentionally creates deferred drift until sync decision. |

## 2. Canonical Current-Read Path for Agents

### 2.1 Entry path

| Order | File/class | Intended role | T003 action |
|---:|---|---|---|
| 1 | `clear-mind-skill/SKILL.md` | Canonical agent entry: description trigger, first move, stage flow, current invariants, file protocol, references. | Edit/restructure only; do not add history diary. |
| 2 | `clear-mind-skill/references/trigger-contract.md` | Detailed trigger / direct-light-clear-mind / condensed verdict and explore trigger contract. | Keep current; check links. |
| 3 | `clear-mind-skill/references/explore-method.md` | Optional pre-phase method and information sufficiency. | Keep current; no archive move. |
| 4 | `clear-mind-skill/references/plan-method.md` | Stage 1 current method: investigation first, demand/first-principles, askBQ A-F. | Keep current; check no old A/B/E drift. |
| 5 | `clear-mind-skill/references/review-method.md` | Stage 2 current method: second-pass validation / stress test, three-state verdict. | Keep current. |
| 6 | `clear-mind-skill/references/askbq-framework.md` | askBQ engine SSOT: plan outputs A-F; review validates. | Keep current, but move/minimize decision-provenance paragraph or change missing `.clear-mind/...` link into archive-history note. |
| 7 | `clear-mind-skill/references/whole-picture-first.md` | Rhythm stance: one-shot output, no midstream questions. | Rewrite current wording from A/B/E to A-F; if preserving A/B/E provenance, label as historical and move to archive note. |
| 8 | `clear-mind-skill/references/templates/{explore,plan,review,verdict,project-entry}.md` | Output shapes used by stages and condensed verdict. | Keep current; link check. |
| 9 | `clear-mind-skill/references/{source-priority,search-strategy}.md` | Explore supporting discipline. | Keep current on demand. |
| 10 | `clear-mind-skill/references/{feasibility,analogy,expansion}-framework.md` | Review-side stress-test frameworks. | Keep current on demand. |
| 11 | `clear-mind-skill/references/glossary.md` | Terminology SSOT. | Keep current; grep current terms. |
| 12 | `clear-mind-skill/references/honest-limitations.md` | Known limitations of current method. | Keep current; its sub-agent design link may remain if path-valid or point to archive/history after move. |

Count: **12 current-read file/classes** proposed.

### 2.2 Explicitly non-default for agents

| Path | Proposed role | Why |
|---|---|---|
| `clear-mind-skill/references/examples/clear-mind-self-dogfood.md` | Historical worked example, not default method reference | It labels itself v0.4 and contains old A/B/E + independent review wording. Preserve insight, remove from default References list or move under `archive/history/examples/`. |
| `design/**` | Historical design specs | Contains v0.1-v0.5 evolution, including old rules and missing `.clear-mind` links. |
| `.clear-mind/**` | Dogfood/process artifacts | Valuable provenance of self-analysis runs, not runtime instruction. |
| old `.enloom/2026-07-01-clear-mind-fixes/**` | Prior execution/process provenance | Enloom control/run history, not Clear-Mind main docs. |

## 3. Human Overview Path for `README.md`

`README.md` should remain the human landing page, but become a slim overview rather than a version diary.

### Proposed `README.md` contents

1. **One-screen identity**: what Clear-Mind is, optional phase -1 before Enloom, not hard gate.
2. **Current status**: current source package is `clear-mind-skill/`; current method = optional `explore` → `plan(A-F)` → `review(second-pass stress test)` or condensed verdict.
3. **How it works**: short flow diagram and artifact paths under `.clear-mind/<project>/`.
4. **Project layout**:
   - `clear-mind-skill/` = runtime source SSOT.
   - `archive/history/` = design/process provenance.
   - `.clear-mind/` = generated dogfood/process artifacts, if left in place temporarily.
   - `.enloom/` = Enloom orchestration state, not Clear-Mind runtime docs.
5. **History pointer**: one paragraph linking to `archive/history/README.md`.
6. **Installed copy note**: installed sync deferred this round; source may intentionally differ until later approval.

### Proposed moves out of `README.md`

| Current README section/class | Proposed destination | Rationale |
|---|---|---|
| v0.5 SSOT diary and MEP checklist (`README.md:17-41`) | `archive/history/README.md` plus optional `archive/history/version-diary.md` | Useful provenance but noisy main path; includes missing/out-of-scope `.clear-mind` references. |
| Historical versions and design spec list (`README.md:44-55`) | `archive/history/README.md` index | Preserve traceability without making old specs current. |
| Long design rationale / TODO framing | `archive/history/version-diary.md` or archive index notes | Keeps current overview focused. |
| Direct missing/out-of-scope process links (`README.md:17`) | Archive index with caveat, not main README | Mainline should not point readers to absent paths as operational evidence. |

## 4. Target `archive/history/` Structure and Index Strategy

Archive shape is already accepted as `archive/history/`. History is preserved, not deleted.

### Minimal target tree

```text
archive/
  history/
    README.md                         # index: what is preserved, snapshot caveats, current SSOT pointer
    version-diary.md                  # moved/summarized README v0.5 diary + MEP/TODO/version history, if not kept in index
    design/
      2026-06-30-clear-mind-v0.1-design.md
      2026-06-30-clear-mind-v0.2-explore-design.md
      2026-07-01-clear-mind-v0.3-optimization-design.md
      2026-07-01-clear-mind-v0.5-subagent-design.md
    dogfood/
      2026-07-01-clear-mind-self/
        explore.md
        plan.md
        plan-v2.md
        research.md
        review.md
        review-v2.md
    examples/
      clear-mind-self-dogfood.md
    enloom-runs/
      2026-07-01-clear-mind-fixes/
        ... prior project_state/tasks/runs/archive snapshot ...
```

### Archive index requirements

`archive/history/README.md` should include:

- **Current SSOT pointer**: "For current operation, read `../../clear-mind-skill/SKILL.md` first; archived docs are not current instruction."
- **Snapshot caveat**: archived files may contain old rules (`A/B/E`, independent review) and may link to paths absent in this checkout.
- **Map by class**:
  - design specs: why preserved, date/version, known current mismatch.
  - dogfood/process artifacts: what run produced them and what insight remains useful.
  - old Enloom project: prior implementation provenance, not active registry.
  - example dogfood: historical v0.4 example; method insight valid, concrete stage shape superseded by current templates.
- **Broken/missing reference ledger**: list known missing/out-of-scope references instead of pretending links are valid.

Count: **5 archive/history classes** proposed: `design/**`, `.clear-mind/**`, old `.enloom/2026-07-01-clear-mind-fixes/**`, `references/examples/clear-mind-self-dogfood.md`, README diary/version material.

## 5. Handling Specific Path Classes

| Path/class | Proposed T003 handling | Current vs history distinction |
|---|---|---|
| `README.md` | Edit in place to slim overview; move or summarize diary into archive/history. | Human overview, not method SSOT. |
| `clear-mind-skill/SKILL.md` | Edit in place to restructure and reduce migration narrative. | Agent current SSOT. |
| `clear-mind-skill/references/whole-picture-first.md` | Edit in place: A/B/E → A-F current rhythm; old wording only if explicitly historical. | Current reference; must not teach old rule. |
| `clear-mind-skill/references/askbq-framework.md` | Keep as current; minimize/move decision #6 provenance and fix or caveat missing `.clear-mind/...` trace. | Current method with historical note currently too path-specific. |
| Other current references/templates | Leave in place; only edit if link or wording drift found by T003/T004. | Current on-demand references. |
| `clear-mind-skill/references/examples/clear-mind-self-dogfood.md` | Prefer move to `archive/history/examples/`; if left, remove from default `SKILL.md` References and strengthen caveat. | Historical example, not default current read. |
| `design/**` | Move to `archive/history/design/`; do not rewrite content except possibly path-adjusting links if chosen. | Historical design provenance. |
| `.clear-mind/**` | Move to `archive/history/dogfood/` or leave with README/index marking as generated process artifacts. Preferred: move if T003 approves source tree cleanup. | Historical dogfood/process material. |
| old `.enloom/2026-07-01-clear-mind-fixes/**` | Move/copy under `archive/history/enloom-runs/2026-07-01-clear-mind-fixes/` only if control approves moving old Enloom namespace; otherwise index in place as old process state. | Historical execution provenance, not runtime docs. |
| active `.enloom/2026-07-10-clear-mind-doc-focus/**` | Leave untouched except control-owned updates. | Active Enloom state. |
| `/Users/bigo/.agents/skills/clear-mind/**` | Leave untouched; sync deferred. | Installed copy, read-only context. |

## 6. Proposed `clear-mind-skill` Text Hierarchy

`clear-mind-skill/SKILL.md` should be structured for immediate agent execution, with migration narrative minimized.

### Proposed hierarchy

1. **Frontmatter**: concise trigger description only.
2. **What Clear-Mind is**: optional pre-commitment clarification/adjudication; not hard gate; file protocol exists.
3. **First Move**:
   - trigger check → direct/light/clear-mind;
   - condensed verdict short-circuit;
   - optional explore trigger;
   - then plan/review.
4. **Current stage flow**:
   - explore optional: material + sufficiency, no verdict;
   - plan: demand + first principles + askBQ A-F;
   - review: second-pass validation/stress test, three-state verdict.
5. **Current invariants**:
   - one-shot output / whole-picture-first;
   - plan outputs A-F all modules;
   - review is not independent first judgment;
   - information gaps are marked, not used to pause;
   - KILL must include reframing;
   - Clear-Mind does not invoke downstream orchestration.
6. **File protocol + landing discipline**:
   - `.clear-mind/<created>-<project>/` artifacts;
   - artifact existence gates;
   - downstream reads as optional context.
7. **Reference map**:
   - current trigger/method/framework/templates;
   - limitations;
   - historical examples only under a clearly labeled archive/history pointer.
8. **History pointer**:
   - one sentence: design and dogfood provenance live under `archive/history/` and are not current instruction.

### Migration narrative policy

- In current files, keep only the minimal "why current rule is safe" text needed for users/agents.
- Move version diaries, decision #6 story, v0.4/v0.5 implementation logs, and old design spec references to `archive/history/`.
- If a historical note remains in a current reference, it must be prefaced with "Historical note; not current instruction" and must not include missing local links as if required.

## 7. Minimal Final File Tree

```text
README.md                              # slim human overview
clear-mind-skill/
  SKILL.md                             # current agent SSOT
  references/
    trigger-contract.md                # current
    explore-method.md                  # current
    plan-method.md                     # current
    review-method.md                   # current
    askbq-framework.md                 # current, minimal provenance
    whole-picture-first.md             # current, A-F wording fixed
    source-priority.md                 # current
    search-strategy.md                 # current
    feasibility-framework.md           # current
    analogy-framework.md               # current
    expansion-framework.md             # current
    glossary.md                        # current
    honest-limitations.md              # current
    templates/
      explore.md
      plan.md
      review.md
      verdict.md
      project-entry.md
archive/
  history/
    README.md                          # archive index + caveats
    version-diary.md                   # optional; may be merged into README.md if short
    design/...
    dogfood/...
    examples/...
    enloom-runs/...                    # old closed project only, not active .enloom
.enloom/
  2026-07-10-clear-mind-doc-focus/...  # active Enloom state; control-owned
```

## 8. Concrete T003 Write Boundary

### Edit in place

1. `README.md` — slim to human overview and history pointer.
2. `clear-mind-skill/SKILL.md` — restructure hierarchy for current execution.
3. `clear-mind-skill/references/whole-picture-first.md` — fix A/B/E drift to A-F.
4. `clear-mind-skill/references/askbq-framework.md` — minimize/move provenance and address missing `.clear-mind/...` link.
5. `clear-mind-skill/references/honest-limitations.md` — only if design link path changes after moving `design/**`.

### Create

6. `archive/history/README.md` — archive index, current SSOT pointer, snapshot caveats, known missing-link ledger.
7. `archive/history/version-diary.md` — optional; create only if README history material is too long for the archive index.
8. Archive subdirectories as needed: `archive/history/design/`, `archive/history/dogfood/`, `archive/history/examples/`, `archive/history/enloom-runs/`.

### Move / archive

9. `design/**` → `archive/history/design/`.
10. `.clear-mind/2026-07-01-clear-mind-self/**` → `archive/history/dogfood/2026-07-01-clear-mind-self/`, if approved.
11. `clear-mind-skill/references/examples/clear-mind-self-dogfood.md` → `archive/history/examples/clear-mind-self-dogfood.md`, or leave in place but remove from default `SKILL.md` references and mark stronger caveat.
12. `.enloom/2026-07-01-clear-mind-fixes/**` → `archive/history/enloom-runs/2026-07-01-clear-mind-fixes/`, only if control approves moving old Enloom project artifacts; otherwise leave and index as old process state.

### Explicitly leave untouched

13. Active Enloom state: `.enloom/2026-07-10-clear-mind-doc-focus/**` except control-owned updates.
14. `.enloom/task_board.md` and current `project_state.md`.
15. `/Users/bigo/.agents/skills/clear-mind/**` installed copy.
16. Current references/templates not named for drift unless T003 uncovers local link breakage.
17. Source docs during T002/T004 review passes.

Count: **17 concrete boundary items** proposed.

## 9. Proposed T004 Verification Gates

T004 should be read-only and command-backed. Proposed gates:

1. **File tree gate**: `find README.md clear-mind-skill archive/history .clear-mind design .enloom -maxdepth 4 ...` proves intended moved/remaining paths.
2. **Current-mainline old-rule grep**: in `README.md clear-mind-skill/SKILL.md clear-mind-skill/references` excluding archive/example paths, zero unqualified `A/B/E`, `plan 只用 A/B/E`, `review 独立编写`, `independent-review`, `独立.*review`.
3. **Known drift fix gate**: `rg -n 'A/B/E' clear-mind-skill/references/whole-picture-first.md` should be zero or only explicitly historical/caveated if policy permits.
4. **Current-rule positive grep**: `A-F`, `二次验证|应力测试`, `condensed verdict|浓缩裁决`, `explore.*optional|可选前置` appear in expected current docs.
5. **README focus gate**: `README.md` no longer contains long `MEP 0/1/2`, `剩余待办`, or full version diary; contains `archive/history/README.md` pointer.
6. **Archive caveat gate**: `archive/history/README.md` contains current SSOT pointer and snapshot caveat warning old rules may appear in archive.
7. **Markdown relative-link existence gate**: parse links in `README.md` and `clear-mind-skill/**/*.md`; verify local relative targets exist after moves. Historical archive links may be listed as known exceptions only if index says snapshot caveat.
8. **Missing `.clear-mind` reference gate**: grep `.clear-mind/2026-` in current docs; no missing local process refs remain in mainline/current references except archive caveats.
9. **Installed-copy drift note**: run `diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind || true`; report expected drift if source changed, and state sync remains deferred.
10. **Source-doc status gate**: `git status --short README.md clear-mind-skill archive/history design .clear-mind` to list exactly intended T003 changes for review.
11. **No active-Enloom-move gate**: prove `.enloom/2026-07-10-clear-mind-doc-focus/**` was not modified by T003 except control-approved state artifacts.
12. **Archive old-rule exception list**: any remaining old-rule grep hits must be in `archive/history/**` or strongly caveated historical examples.

Count: **12 T004 gates** proposed.

## 10. Registry Updates / Forward Dependencies

If T003 implements this proposal, add these pending/promised entries to the Enloom registry (control-owned; do not edit from worker):

| Type | Identifier | Consumer | Verify at | Note |
|---|---|---|---|---|
| promised output | `archive/history/README.md` | README and archive links | T004 | Must exist before main README points to it. |
| promised output | `archive/history/` class map | T004 link/file-tree gates | T004 | Index must explain design/dogfood/old Enloom provenance. |
| pending dependency | installed skill sync | future task, not T003/T004 | after source cleanup | Source edits intentionally drift from installed copy until approved. |
| pending decision | move old `.enloom/2026-07-01-clear-mind-fixes/**` or index in place | T003 control/writer | before moving | Moving Enloom artifacts may need stricter control approval than moving docs. |
| pending decision | move `.clear-mind/**` vs leave and index | T003 control/writer | before moving | Both preserve history; move gives cleaner root, leave avoids path churn. |

## 11. Unresolved Decisions and Risks

| Severity | Risk / decision | Impact | Proposed mitigation |
|---|---|---|---|
| medium | Whether T003 may move old `.enloom/2026-07-01-clear-mind-fixes/**` into `archive/history/enloom-runs/` | Enloom state ownership may be stricter than docs ownership. | Control decision before move; otherwise index in place. |
| medium | Whether T003 may move `.clear-mind/**` dogfood artifacts | Moving generated process artifacts changes historical paths referenced by older docs. | Prefer archive index with snapshot caveat; run T004 link check. |
| medium | Relative links after moving `design/**` and example file | Current references may point to moved design specs. | T004 link gate; update only current links, archive can carry caveats. |
| medium | Installed copy drift after source cleanup | Runtime installed skill may remain old while source is cleaned. | Keep explicit deferred sync note; do not write installed copy in this round. |
| low | Historical old-rule grep hits remain noisy | Grep gates may fail if archive not excluded/caveated. | T004 separates current-mainline from archive/history. |
| low | `archive/history/version-diary.md` may be overkill | Extra file could add maintenance surface. | Create only if archive index becomes too long. |

Count: **6 unresolved risks/decisions** named.

## 12. Proposal Summary

T003 should make the current path narrow and boring:

- Agents read `clear-mind-skill/SKILL.md` first, then selected current references/templates.
- Humans read a slim `README.md`, not a diary.
- All version/design/dogfood/process provenance remains traceable under `archive/history/` with caveats.
- Current docs must not teach old A/B/E or independent-review rules.
- T004 must prove the split with grep, file tree, relative link, and installed drift evidence.
