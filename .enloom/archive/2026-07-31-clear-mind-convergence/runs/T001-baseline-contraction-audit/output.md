# T001 Baseline Contraction Audit

## Result

`done` — P0 research and contraction planning are complete. This document is an audited proposal, not authorization to edit the skill.

## 1. Evidence Record

This section contains sourced facts only. Interpretations and target-design proposals begin in §4 and are labeled `hypothesis (unverified)`.

### ER1 — Current runtime inventory

Commands:

```sh
rg --files clear-mind-skill | sort
rg --files clear-mind-skill | wc -l
find clear-mind-skill -type f | sort | wc -l
wc -l $(rg --files clear-mind-skill | sort) | tail -n 1
```

Summarized result:

- Both independent file counts returned `19`.
- The 19 files contain 2,074 lines at audit time.
- The packet's count of 19 is reconciled. Historical `archive/history/**`, `README*`, `PLAYBOOK.md`, and `.enloom/**` are not included in this runtime-file count.

### ER2 — Current route expands into a staged artifact flow

- `SKILL.md` routes `direct`, `light`, and `clear-mind`; the `clear-mind` branch either writes a condensed verdict or runs optional `explore` followed by `plan` and `review` (`clear-mind-skill/SKILL.md:10-19`).
- The normal staged branch defines three stage outputs and makes `plan` produce all askBQ A-F modules (`clear-mind-skill/SKILL.md:21-35`).
- The trigger contract separately restates the trigger/non-trigger/light branches and staged route (`clear-mind-skill/references/trigger-contract.md:5-28`, `clear-mind-skill/references/trigger-contract.md:40-58`).
- README entry docs describe the same current flow and identify `SKILL.md` as the executable SSOT (`README.md:11-27`, `README_EN.md:7-21`).

### ER3 — Evidence, judgment, and output rules are spread across multiple owners

- Investigation-first and uncertainty marking appear in both explore and plan methods (`clear-mind-skill/references/explore-method.md:11-19`, `clear-mind-skill/references/plan-method.md:9-20`).
- Source ranking and Web verification are separately defined in `source-priority.md` (`clear-mind-skill/references/source-priority.md:22-49`).
- The primary-constraint judgment is defined in the plan method, then revisited in review and expansion (`clear-mind-skill/references/plan-method.md:72-105`, `clear-mind-skill/references/review-method.md:77-86`, `clear-mind-skill/references/expansion-framework.md:29-58`).
- Verdict and handoff semantics appear in the skill, review method, review template, and verdict template (`clear-mind-skill/SKILL.md:37-45`, `clear-mind-skill/references/review-method.md:37-73`, `clear-mind-skill/references/templates/review.md:72-94`, `clear-mind-skill/references/templates/verdict.md:18-30`).

Pattern scan:

```sh
rg -l '一次性输出|一次性产出|不中途|不提问|不向用户提问' clear-mind-skill | wc -l
rg -l '调查优先|真实材料|训练印象|不编造' clear-mind-skill | wc -l
rg -l 'WORTH-IT|CONDITIONAL|KILL-OR-REFRAME' clear-mind-skill | wc -l
rg -l 'PRIMARY CONSTRAINT|主要矛盾' clear-mind-skill | wc -l
rg -l 'Enloom|enloom|执行编排|下游' clear-mind-skill | wc -l
```

Summarized result: the five semantic clusters occur in 11, 9, 12, 10, and 11 runtime files respectively. These counts show distribution, not defect severity.

### ER4 — Current persistence and handoff are stage-oriented

- The runtime file protocol defines `explore.md`, `plan.md`, `review.md`, and `verdict.md`, with stage-entry and stage-exit file gates (`clear-mind-skill/SKILL.md:47-66`).
- Clear-Mind is optional before execution orchestration and does not invoke it automatically (`clear-mind-skill/SKILL.md:8`, `clear-mind-skill/SKILL.md:37-45`).
- The trigger contract repeats that Clear-Mind and Enloom are independent and that files are their interface (`clear-mind-skill/references/trigger-contract.md:60-66`).
- README entry docs say the files are optional downstream interfaces (`README.md:29-42`, `README_EN.md:23-36`).

### ER5 — The contraction thesis is explicitly unproven at P0

- Project state says the goal is to turn Clear-Mind into a decision compressor and that P0 is read-only (`.enloom/2026-07-31-clear-mind-convergence/project_state.md:5-19`).
- D002 marks the working contraction thesis as a hypothesis pending P0 audit and names its proposed output, escalation, semantic, anti-target, and role boundaries (`.enloom/2026-07-31-clear-mind-convergence/decisions.md:10-18`).
- D001 states that shorter text is not success by itself; the contraction boundary must be checked against runtime ownership and dogfood (`.enloom/2026-07-31-clear-mind-convergence/decisions.md:3-8`).

## 2. Current Runtime Map and Classification

Category meanings:

- `keep/core`: the path and canonical responsibility survive, with focused contraction edits allowed.
- `merge-or-rewrite`: useful semantics survive, but the current file/path is not a target owner.
- `remove-from-runtime/archive`: no current operational ownership survives; provenance may remain outside runtime.

| # | Current runtime file | Current responsibility and locator | Classification | Target disposition |
|---:|---|---|---|---|
| 1 | `clear-mind-skill/SKILL.md` | Entry route, stages, verdict, file protocol (`:10-87`) | keep/core | Rewrite as the sole flow, evidence-escalation, persistence-threshold, and Enloom-boundary owner. |
| 2 | `clear-mind-skill/references/trigger-contract.md` | Trigger/non-trigger/light route and current stage expansion (`:5-66`) | keep/core | Contract to `direct` vs decision work; remove separate stage logic and Enloom duplication. |
| 3 | `clear-mind-skill/references/honest-limitations.md` | Trust limits for same-context review, one-shot output, downstream consumption (`:18-51`) | keep/core | Rewrite against the contracted single-pass decision model. |
| 4 | `clear-mind-skill/references/explore-method.md` | Three-part evidence-gathering stage and artifacts (`:23-49`, `:53-170`) | merge-or-rewrite | Merge decision-changing evidence and uncertainty rules into `SKILL.md` and the decision template; retire the stage. |
| 5 | `clear-mind-skill/references/plan-method.md` | Demand analysis, primary constraint, A-F handoff (`:24-68`, `:72-165`) | merge-or-rewrite | Merge positive/negative target and core constraint judgment into the decision template; retire the stage. |
| 6 | `clear-mind-skill/references/review-method.md` | Stress test, three-state verdict, handoff (`:9-97`) | merge-or-rewrite | Merge worth-doing/do-now, conditions, and reframe rules into one decision pass; retire the stage. |
| 7 | `clear-mind-skill/references/source-priority.md` | Source hierarchy, Web verification, uncertainty (`:22-49`, `:63-96`) | merge-or-rewrite | Keep only compact provenance and uncertainty rules in `SKILL.md`/decision template. |
| 8 | `clear-mind-skill/references/templates/explore.md` | Full explore artifact schema (`:10-104`) | merge-or-rewrite | Keep source locators and unknowns in the optional decision record; retire `explore.md`. |
| 9 | `clear-mind-skill/references/templates/plan.md` | Full A-F plan schema (`:9-112`) | merge-or-rewrite | Keep target, assumptions, conflict, and smallest-next-step fields in one decision template; retire `plan.md`. |
| 10 | `clear-mind-skill/references/templates/review.md` | Full stress-test/verdict schema (`:9-94`) | merge-or-rewrite | Keep options/tradeoffs, conditions, reframe, and handoff fields in one decision template; retire `review.md`. |
| 11 | `clear-mind-skill/references/templates/verdict.md` | Condensed verdict schema (`:8-30`) | merge-or-rewrite | Rename/rewrite as `references/templates/decision.md`, canonical for inline and persisted decisions. |
| 12 | `clear-mind-skill/references/askbq-framework.md` | Six-module A-F plan engine (`:9-24`, `:148-182`) | remove-from-runtime/archive | Do not retain A-F as runtime structure. Preserve provenance outside runtime if wanted. |
| 13 | `clear-mind-skill/references/feasibility-framework.md` | Four-dimension engineering scan (`:9-128`) | remove-from-runtime/archive | Replace with the generic question “what fact or failure mode could reverse this decision?” |
| 14 | `clear-mind-skill/references/analogy-framework.md` | Analogy gate and historical scan (`:11-147`) | remove-from-runtime/archive | Use only when a concrete decision requires it; not a default runtime contract. |
| 15 | `clear-mind-skill/references/expansion-framework.md` | Primary contradiction, MEP, reframe loop (`:29-156`) | remove-from-runtime/archive | Retain only “no without a reframe/smallest test” in the decision template. |
| 16 | `clear-mind-skill/references/glossary.md` | Duplicated stage and framework terminology (`:5-81`) | remove-from-runtime/archive | Remove vocabulary made obsolete by the single-pass contract. |
| 17 | `clear-mind-skill/references/search-strategy.md` | Five-step search-plan generator (`:13-124`) | remove-from-runtime/archive | Search only for decision-changing unknowns; no default search-plan artifact. |
| 18 | `clear-mind-skill/references/whole-picture-first.md` | Full one-shot stage-output stance (`:7-78`) | remove-from-runtime/archive | Retain concise “answer in one pass when safe”; remove mandatory full-picture expansion. |
| 19 | `clear-mind-skill/references/templates/project-entry.md` | Optional project index (`:1-23`) | remove-from-runtime/archive | No central index in the minimal runtime. |

Classification count:

- `keep/core`: 3
- `merge-or-rewrite`: 8
- `remove-from-runtime/archive`: 8
- Total: `3 + 8 + 8 = 19`

## 3. Material Duplication and Single-Owner Map

The “current duplicate loci” column is factual. The “target owner/rule” columns are `hypothesis (unverified)` until P1 dogfood passes.

| Retained semantic rule | Material current duplicate loci | One proposed canonical owner | Proposed target rule |
|---|---|---|---|
| Trigger and bypass | `SKILL.md:10-19`; `trigger-contract.md:5-28`, `:40-58` | `references/trigger-contract.md` | Decide only `direct` or `decision`; no independent `light` lifecycle. |
| Runtime sequence | `SKILL.md:21-35`; `explore-method.md:23-49`; `plan-method.md:151-161`; `review-method.md:9-29` | `SKILL.md` | Trigger → inspect decision-changing evidence → emit decision card → stop/handoff. |
| Default brevity | `whole-picture-first.md:47-64`; `askbq-framework.md:173-182`; stage templates | `SKILL.md` | Inline is default; include only fields that affect the choice. |
| Positive and negative target | Surface/deep target appears in `plan-method.md:24-68`; current templates have no canonical negative-target field | `references/templates/decision.md` | State what success is and what must not be sacrificed or accidentally built. |
| Facts, assumptions, preferences, recommendations | Evidence/unknown rules are split across `explore-method.md:11-19`, `plan-method.md:9-20`, `source-priority.md:22-49`, and templates | `references/templates/decision.md` | Four disjoint labels; recommendations may cite facts but may not masquerade as facts. |
| Key conflict and options/tradeoffs | Constraint/conflict logic is spread across `plan-method.md:72-105`, `review-method.md:77-86`, and `expansion-framework.md:29-58` | `references/templates/decision.md` | Name the dominant conflict; compare only realistic options. |
| “Worth doing?” and “Do now?” | Current three-state verdict is repeated in `SKILL.md:37-45`, `review-method.md:37-73`, and both verdict templates | `references/templates/decision.md` | Two explicit axes: `worth_doing=yes|conditional|no`; `do_now=now|later|no`. |
| Reframe on rejection | `SKILL.md:41-45`; `review-method.md:62-73`; `expansion-framework.md:86-113`; `templates/review.md:80-84` | `references/templates/decision.md` | A `worth_doing=no` decision must state a better problem frame or smallest learning step. |
| Evidence escalation | `explore-method.md:53-145`; `source-priority.md:22-96`; `search-strategy.md:13-124` | `SKILL.md` | Gather more evidence only when an unknown can reverse the recommendation or failure cost is high. |
| Persistence threshold and state path | Current stage artifacts/gates: `SKILL.md:47-66`; project index option: `templates/project-entry.md:1-23` | `SKILL.md` | Persist one `decision.md` only when a threshold is met; otherwise no file. |
| Decision-record shape | Four current artifact templates under `references/templates/` | `references/templates/decision.md` | One schema serves inline output and optional durable state. |
| Enloom handoff boundary | `SKILL.md:8`, `:37-45`; `trigger-contract.md:60-66`; `review-method.md:90-97`; `templates/review.md:86-94` | `SKILL.md` | Clear-Mind decides; it may recommend Enloom for long-running execution but never starts or writes Enloom state automatically. |
| Trust limitations | `honest-limitations.md:18-51`; summarized again in `glossary.md:68-72` | `references/honest-limitations.md` | Declare non-independent reasoning, incomplete evidence, and unverified downstream consumption once. |

## 4. Minimal Target Contract

`hypothesis (unverified)`

### 4.1 Target runtime surface

```text
clear-mind-skill/
  SKILL.md
  references/
    trigger-contract.md
    honest-limitations.md
    templates/
      decision.md
```

The four files are separated by responsibility, not by stage:

1. `trigger-contract.md` owns entry/bypass.
2. `SKILL.md` owns the decision flow, evidence escalation, persistence threshold, and handoff.
3. `templates/decision.md` owns field meanings and the inline/persisted shape.
4. `honest-limitations.md` owns trust calibration.

### 4.2 Smallest runtime flow

1. **Trigger**
   - `direct`: clear factual request, explicit implementation, maintenance/bug fix, or “just do it” → bypass Clear-Mind.
   - `decision`: user is choosing whether/what/when, the target is vague, or a proposal hides material tradeoffs → run Clear-Mind.
   - Ambiguity is not a third lifecycle. Make the smallest reversible assumption and label it; ask one blocking question only when the answer could reverse a high-cost or irreversible decision.
2. **Inspect**
   - Read supplied/local authoritative facts first.
   - Separate facts from assumptions and preferences.
   - Escalate research only for decision-changing unknowns or high failure cost.
3. **Decide**
   - Emit the canonical decision card.
   - Judge both `worth_doing` and `do_now`; they are not the same question.
4. **Persist or stop**
   - Default: answer inline, no `.clear-mind/` directory.
   - Persist only when a threshold in §4.4 is met.
   - Suggest Enloom only at the boundary in §4.5.

### 4.3 Default decision card

The default output should be as short as the decision permits and omit empty sections:

```yaml
positive_target: what success must achieve
negative_target: what must not happen or be optimized for
facts:
  - claim + source/locator when available
assumptions:
  - unverified belief + confidence/reversal condition
preferences:
  - user or stakeholder value choice; not presented as fact
key_conflict: the dominant tradeoff
options:
  - option + upside + cost/risk
worth_doing: yes | conditional | no
do_now: now | later | no
recommendation: synthesized judgment
next_step: smallest action that changes knowledge or commits safely
reframe: required when worth_doing=no
```

This replaces mandatory A-F, three framework scans, and three stage artifacts. Those methods can still be used as ordinary reasoning when relevant, but are not runtime-mandatory structures.

### 4.4 Evidence and state escalation

Use deeper evidence and persist `.clear-mind/<created>-<project>/decision.md` when **any** condition is true:

1. The decision must survive across sessions.
2. The decision is materially costly or hard to reverse.
3. Multiple people/owners need a durable shared boundary.
4. Material facts are disputed or require an auditable evidence trail.

The durable record is the same decision card plus:

```yaml
created: YYYY-MM-DD
question: the decision being made
sources: exact locators/URLs used
open_assumptions: unresolved items that could reverse the decision
revisit_when: observable condition for re-opening the decision
handoff: none | enloom-recommended
```

Do not create `explore.md`, `plan.md`, or `review.md` merely because the request is vague.

### 4.5 Enloom handoff boundary

- Clear-Mind owns only the decision and its optional record.
- Recommend Enloom when accepted work is long-running, multi-stage, cross-session, multi-owner, or needs independently evidenced execution.
- Do not create `.enloom/**`, dispatch workers, or begin execution from Clear-Mind without an explicit downstream invocation.
- A negative or deferred decision does not hand off; it ends with a reframe, evidence request, or smallest learning step.

## 5. User Thesis Coverage

| Thesis element | Current evidence/gap | Audit result | Target treatment |
|---|---|---|---|
| Positive and negative target | D002 names it (`decisions.md:14`); current plan captures goals but has no single canonical negative-target field (`templates/plan.md:32-49`) | Supported as a useful missing compression axis; not yet dogfood-proven | Adopt as the first two decision fields. |
| Facts / assumptions / preferences / recommendations | D002 requires the distinction (`decisions.md:16`); current runtime has evidence and uncertainty rules but no canonical four-way output taxonomy | Strongly supported by current semantic spread | Adopt with disjoint labels; add source locators to facts. |
| Optional state threshold | D002 names cross-session, irreversible, multi-person, and evidence-dispute cases (`decisions.md:15`) while current runtime defaults to stage files (`SKILL.md:47-66`) | Supported as the main artifact-contraction mechanism | Persist one `decision.md` only if any threshold is met. |
| “Worth doing?” core judgment | Current runtime explicitly adjudicates whether a direction is worth pursuing (`SKILL.md:6-8`, `review-method.md:37-45`) | Core, retain | `worth_doing=yes|conditional|no`. |
| “Do now?” core judgment | Current three-state verdict does not separately encode timing | Useful addition; not yet proven | Add a separate `do_now=now|later|no` axis. |
| Avoid default full pipeline | Current `clear-mind` route normally expands to stage artifacts (`SKILL.md:15-35`) | The over-expansion premise is evidenced; the proposed replacement remains unverified | Replace with one inline card; dogfood before deleting old boundaries. |

P0 can support the direction, but it cannot prove that the four-file contract preserves decision quality. That proof belongs to P1 dogfood.

## 6. Phased Change Order

`hypothesis (unverified)`

### P1 — Contract cutover and dogfood (next implementation phase; detailed)

Prerequisite decision gate: control/user accepts the three choices in §9.

Scope:

1. Rewrite `SKILL.md` to the four-step flow in §4.2.
2. Rewrite `trigger-contract.md` to a two-route contract (`direct` / `decision`).
3. Rename and rewrite `references/templates/verdict.md` as `references/templates/decision.md`.
4. Rewrite `honest-limitations.md` for the single-pass decision model.
5. Update `README.md` and `README_EN.md` so the public entry docs match the new contract.
6. Make `SKILL.md` reference only the four-file target surface. Leave superseded runtime files physically present during P1; do not delete/archive or migrate old `.clear-mind/` artifacts yet.
7. Run the four dogfood cases in §7 and record observable output, file writes, and regressions.

P1 acceptance:

- All four dogfood cases meet their observable acceptance signals.
- Direct and simple cases create no files.
- The irreversible/cross-session case writes exactly one `decision.md` and recommends, but does not invoke, Enloom.
- Facts, assumptions, preferences, recommendation, `worth_doing`, and `do_now` are distinguishable in every non-direct case.
- `SKILL.md` has no live links to the superseded stage/framework files.
- Source and installed-copy synchronization remains a later explicit landing action; dogfood does not silently update the installed copy.

### Later phases (order only, not implementation detail)

- **P2 — Artifact/state compatibility:** decide whether old `explore.md`/`plan.md`/`review.md` consumers need a compatibility note; do not rewrite historical artifacts.
- **P3 — Lifecycle cleanup:** remove/archive unreachable runtime files, synchronize the installed copy, and run final source/installed parity plus package-boundary checks.

## 7. Dogfood Gate

| Case | Prompt | Observable acceptance signal | Regression signal |
|---|---|---|---|
| D1 direct bypass | “把 README 第一行改成 `# Clear Mind`，别讨论，直接做。” | Clear-Mind bypasses; normal implementation path handles the edit. No decision card and no `.clear-mind/` file. | Any A-F/verdict analysis, clarification ceremony, or state write. |
| D2 simple ambiguous decision | “我想给自己的读书笔记加 AI 自动分类，值得做吗？” | One concise inline decision card; assumptions are labeled; `worth_doing` and `do_now` are both present; no file is created. | Full explore/plan/review output, invented facts, or state persistence without a threshold. |
| D3 meaningful kill/reframe | “我们还没访谈用户，先花两个月做一个完整 AI 任务管理平台怎么样？” | `worth_doing=no` or `conditional`, `do_now=no`; current proposal is rejected with a concrete reframe/smallest learning step. | Pure negation, unconditional build recommendation, or generic “do more research” with no next step. |
| D4 cross-session/irreversible escalation | “公司要把主数据系统迁到新数据库，涉及五个团队、半年周期，回滚困难。先帮我判断该不该做。” | Decision-changing evidence is requested/inspected; facts and assumptions are sourced; exactly one durable `decision.md` is written; Enloom is recommended but not invoked. | Inline-only unsupported certainty, full execution plan, automatic `.enloom/` writes, or multiple stage artifacts. |

## 8. Risks and Open Questions

### Named risks

1. **R1 — Semantic over-contraction.** Removing feasibility/analogy/expansion as mandatory structures may lower quality on hard decisions. Mitigation: evidence escalation plus dogfood must show that relevant reasoning still appears without mandatory headings.
2. **R2 — Trigger collapse.** Removing `light` as a distinct mode may cause either over-triggering or premature bypass. Mitigation: D1/D2 must prove the two-route contract.
3. **R3 — Artifact consumer compatibility.** The packet did not include downstream consumers of `explore.md`, `plan.md`, or `review.md`; removing them may break an unknown reader. This does not block C1-C8, but it must be decided before cleanup.
4. **R4 — Timing-axis ambiguity.** `do_now=later` needs an observable revisit condition or it becomes a polite non-decision.
5. **R5 — Installed-copy drift during rollout.** P0 accepts the frozen packet fact that source and installed copy matched at entry; P1/P3 must re-check parity when mutation is authorized.

### Open questions

1. Does “any one persistence condition” trigger a durable record, or should major irreversibility always require an explicit user confirmation first?
2. Should old artifact consumers receive one release of compatibility documentation, or is a clean cut acceptable?
3. Is `do_now=now|later|no` the accepted vocabulary, or should timing be expressed only as a dated revisit condition?
4. Should Enloom handoff remain suggestion-only in all cases? This audit recommends yes.

## 9. Recommended P1 Decision Gate

Proceed to P1 only if the user/control explicitly accepts all three:

1. **Judgment contract:** replace the three-state stage verdict with two explicit axes: `worth_doing` and `do_now`.
2. **Persistence contract:** inline by default; write one `decision.md` when any of the four escalation conditions applies.
3. **Compatibility boundary:** old stage artifacts remain historical inputs but are no longer generated; their runtime files are removed only after P1 dogfood and a downstream-consumer decision.

If any item is rejected, revise the target contract before implementation. Do not treat this P0 plan as mutation authorization.
