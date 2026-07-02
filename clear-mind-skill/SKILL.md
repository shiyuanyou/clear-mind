---
name: clear-mind
description: Use this skill when a user brings a raw idea, vague requirement, or new feature request and needs to clarify the real demand and judge whether the solution is worth doing before committing. Use for "我想做 X 但不太确定", "这事可行吗", first-principles breakdown, surfacing hidden assumptions, or adjudicating whether a proposal is worth pursuing. Do not use for clear bug fixes, single-file edits, direct Q&A, or when the user says "just do it".
---

# Clear-Mind

Clear-Mind is a pre-commitment clarification + solution-adjudication skill. It runs **before** you commit to building anything — first *thinking clearly about what is actually being asked*, then *adjudicating whether the proposed solution is worth doing at all*. It is an **optional phase -1** that sits before execution-orchestration skills like Enloom: Enloom decides *how to execute complex work well*; Clear-Mind decides *whether the work is worth doing and in which direction*.

The skill does not provide a scheduler, CLI, or resident agent. It gives the agent a two-stage discipline (`plan → review`) and a file protocol. It is **not a hard gate** — either skill can run independently.

## First Move

1. Run the [trigger check](references/trigger-contract.md) before producing any output.
2. If the result is `direct`, finish the user task normally and exit Clear-Mind.
3. If the result is `light` (only one trigger, ambiguous), ask the one clarifying question — *「你要的是怎么成事，还是先想清楚要不要做、做哪个？」* — lightweight, no files.
4. If the result is `clear-mind`, first assess **information sufficiency**: read key files, judge whether the core facts are already clear. If the answer is transparent (full pipeline would produce no meaningful cognitive increment), downgrade to a **condensed verdict** (3-8 lines, one-line rationale, written to `.clear-mind/<proj>/verdict.md`) — skip explore/plan/review. Otherwise, enter the stage flow: **(optional)** `explore` → Stage 1 `plan` (诉求 + 第一性原理 + askBQ) → Stage 2 `review` (可行性 + 他山之石 + 拓展 → 三态裁决).
   - **explore is an optional pre-phase** — run it when the [explore triggers](references/trigger-contract.md#explore-触发条件可选前置阶段) hit (unfamiliar domain / request points at a real codebase / information is obviously thin). It pre-processes multi-source material into `explore.md` so plan judges from real material, not training impressions. Skip it and plan falls back to an inline minimal investigation (v0.1 compatible). See [references/explore-method.md](references/explore-method.md).

## The Stages

```
                              (可选)
clear-mind:   explore   ──→   plan     →   review
             (phase -2)      (phase -1)    (phase 0 裁决)
                 │
                 └─ 可单独跑 / 可串 plan 前 / 可只跑 explore 不跑后面

explore 内部(三阶段,镜像 auto-research DAG):
  prepare     →  归一化诉求 + 预定义信源优先级 + 搜索策略生成 + 检测读 wiki   →  explore-prep.md
  gather      →  借 enloom dispatch 并行收集 4 信源(或内联降级)              →  gather-summary.md
  synthesize  →  结合知识库 orient + 语义线索累积 + 信息充分度判断           →  explore.md ★

Stage 1 · plan    →  诉求 + 第一性原理 + askBQ     →  .clear-mind/<proj>/plan.md
Stage 2 · review  →  可行性 + 他山之石 + 拓展       →  .clear-mind/<proj>/review.md
                                                       (三态裁决: WORTH-IT / CONDITIONAL / KILL-OR-REFRAME)
```

| Stage | What it does | Lens ownership |
|---|---|---|
| **explore** *(optional)* | Pre-process multi-source material (local primary / wiki / Web / LLM-builtin) into `explore.md` so downstream judges from real material. Does **not** adjudicate — only material + clues + sufficiency (充分/部分/不足) | 调查优先 / 信源优先级 / 信息充分度 |
| **plan** | Clarify demand + tear apart assumptions + ask the right questions | 诉求 / 第一性原理 / askBQ(A-F) |
| **review** | Stress-test plan's conclusions: does it hold at the boundaries, are the analogies real, what's the primary contradiction | 可行性 / 他山之石 / 拓展 → 三态裁决（二次验证） |

- **explore** is optional: when it runs, plan reads `explore.md` first; when skipped, plan does an inline minimal investigation (v0.1 compatible). It never gives a verdict — that's review's job.
- **plan** outputs askBQ **A-F all six modules** in one pass (decision #6's A/B/E-only split was overturned by v0.5-askbq-merge review — C/D/F were moved back from review to plan).
- **review** does **second-pass validation / stress test** on plan's conclusions — it does not give the first verdict (plan already did). It probes boundary conditions, hunts false analogies, identifies the load-bearing contradiction. The three-state verdict remains review's exit, but it is now a stress-tested verdict, not an independent first judgment.
- All stages land in `.clear-mind/<created>-<project>/` (one directory per project, mirroring the file-as-interface convention).

Read [references/explore-method.md](references/explore-method.md), [references/plan-method.md](references/plan-method.md), and [references/review-method.md](references/review-method.md) for the full method. Read [references/whole-picture-first.md](references/whole-picture-first.md) for the rhythm stance.

## Rhythm · 看全才有想法

Clear-Mind adopts **one-shot output** rhythm, deliberately diverging from the "one question at a time" style: it outputs a complete analysis in one pass, lands it to a file, then stops. The user supplements details, picks a branch, or drills in *after* the complete picture exists — because *you can only have ideas once you've seen the whole picture*. This is the explicit stance recorded in [references/whole-picture-first.md](references/whole-picture-first.md).

- plan: one-shot output of complete A-F (all six askBQ modules), no mid-stream questioning, lands `plan.md`.
- review: one-shot output of complete analysis + verdict, lands `review.md`.
- When information is insufficient, **mark it** ("可能" / "不足以判断") in the output — do not pause with a question.

## Three-State Verdict

Stage 2's exit verdict (borrowing the three-state *spirit* of Enloom's Evidence Contract, but semantically distinct — it adjudicates a *proposal*, not a worker):

- **WORTH-IT** — worth doing; point out the core reason (the primary contradiction is resolvable) and give a handoff direction.
- **CONDITIONAL** — valuable but requires conditions X/Y/Z to be worth it; list each condition + the path once satisfied. This is the load-bearing middle state.
- **KILL-OR-REFRAME** — not worth doing as-is, **but** must give a reframing direction (破中有立). A KILL without a reframing direction does not stand — pure negation is forbidden.

The verdict revolves around the **primary contradiction** (主要矛盾), not an average score of nitpicks. See [references/review-method.md §5](references/review-method.md).

## Handoff

`review.md`'s Handoff section points onward based on the verdict:
- **WORTH-IT / CONDITIONAL** → suggest entering an execution-orchestration skill (e.g., Enloom's lifecycle).
- **KILL-OR-REFRAME** → wrap up in conversation, or reframe and return to Stage 1.

Clear-Mind does **not** know whether the downstream skill will be called — it only produces files + a handoff suggestion. It does not intrude into the downstream skill's internals.

## Philosophy

Clear-Mind borrows methodology + philosophical underpinning from aolun (调查优先 / 抓主要矛盾 / 实践→认识→再实践 / 破中有立), and **drops its aggressive tone** — calm adjudication only. See [references/plan-method.md](references/plan-method.md), [references/review-method.md](references/review-method.md), [references/expansion-framework.md](references/expansion-framework.md).

## References

Read these on demand — do not load them all into context at once:

**Trigger & method:**
- [references/trigger-contract.md](references/trigger-contract.md) — when to run / not run / ambiguous.
- [references/explore-method.md](references/explore-method.md) — optional pre-phase (prepare/gather/synthesize) + dual-mode dispatch + sufficiency judgment.
- [references/source-priority.md](references/source-priority.md) — clear-mind's source-priority discipline (4 tiers + 3 extraction types + banned list).
- [references/search-strategy.md](references/search-strategy.md) — prepare's dynamic search-strategy generation.
- [references/plan-method.md](references/plan-method.md) — Stage 1 method (诉求 + 第一性原理).
- [references/review-method.md](references/review-method.md) — Stage 2 method + three-state verdict.
- [references/askbq-framework.md](references/askbq-framework.md) — askBQ engine (plan outputs A-F).
- [references/whole-picture-first.md](references/whole-picture-first.md) — rhythm stance doc.

**Stage 2 frameworks:**
- [references/feasibility-framework.md](references/feasibility-framework.md) — 4-dim engineering scan + boundary stress test.
- [references/analogy-framework.md](references/analogy-framework.md) — 3-condition other-mountains gate + failure attribution.
- [references/expansion-framework.md](references/expansion-framework.md) — MEP + 破中有立's "立" direction.

**Vocabulary & templates:**
- [references/glossary.md](references/glossary.md) — fixed terminology.
- [references/honest-limitations.md](references/honest-limitations.md) — clear-mind's honest blind spots (role isolation / one-shot output / downstream-read). Read this before trusting any verdict.
- [references/templates/explore.md](references/templates/explore.md) — explore output template (3 sections + clues + sufficiency).
- [references/templates/plan.md](references/templates/plan.md) — Stage 1 output template.
- [references/templates/review.md](references/templates/review.md) — Stage 2 output template (incl. Handoff section).
- [references/templates/verdict.md](references/templates/verdict.md) — condensed verdict template (adaptive short-circuit, information-sufficient).
- [references/templates/project-entry.md](references/templates/project-entry.md) — optional lightweight entry table.
- [references/examples/clear-mind-self-dogfood.md](references/examples/clear-mind-self-dogfood.md) — worked example (clear-mind applied to itself, two rounds, three lessons).

## File Protocol

Clear-Mind writes its working files under a hidden `.clear-mind/` directory, organized as a project-level namespace (one directory per project), mirroring the file-as-interface convention:

```text
.clear-mind/
  <created>-<project>/          # a project directory; timestamp = creation date; name dedupes
    explore.md                  # explore output (optional pre-phase; material + clues + sufficiency)
    plan.md                     # Stage 1 output
    review.md                   # Stage 2 output (ends in three-state verdict + Handoff)
```

- Three skills (Clear-Mind / downstream / each independent) own separate hidden dirs and communicate via files.
- Clear-Mind does **not** intrude into the downstream skill's internals. The downstream skill's Orient reads `.clear-mind/<project>/` as *optional context* if it exists.
- Matches the incubator principle: projects independent, file-system-is-interface.

For first use, create `.clear-mind/<today>-<shortName>/` and write `plan.md` (Stage 1) / `review.md` (Stage 2).

## Landing Discipline

Templates and stages define *what* artifacts exist; Landing Discipline defines *when they must exist on disk*. It exists because an agent can otherwise "run" both stages without touching disk once — every analysis lives only in context and vanishes at session end. This mirrors the failure mode Enloom's own Landing Contract was built to close. Clear-Mind uses a **lightweight 4-gate version**, not Enloom's full 7-stage mechanism.

| Stage | Entry gate | Exit gate |
|-------|-----------|-----------|
| **explore** *(optional)* | none (or user-explicit trigger) | `explore.md` exists |
| **plan** | if `explore.md` exists → **must read it first** (entry hard condition) | `plan.md` exists |
| **review** | `plan.md` exists (skip if running review standalone) | `review.md` exists + verdict is one of WORTH-IT / CONDITIONAL / KILL-OR-REFRAME + **if KILL-OR-REFRAME, reframing section non-empty (≥1 sentence)** |

Execution rules (lightweight, not a full Health Check):
- **Agent self-check**: at each stage's entry, confirm the prior stage's exit artifact file exists. Missing → fall back.
- **Lightweight self-check line**: between stages, add one line (e.g. `[gate] plan.md exists? → yes`). This does **not** introduce a full Health Check section (that is Enloom's heavy mechanism; Clear-Mind does not need it).

See [references/plan-method.md §0](references/plan-method.md) (entry gate), [references/review-method.md §4.3](references/review-method.md) (KILL exit gate), [references/explore-method.md §5](references/explore-method.md) (explore exit gate) for the per-stage detail. For clear-mind's honest blind spots around these file gates, see [references/honest-limitations.md](references/honest-limitations.md).

## Can chain or stop

- Run explore → plan → review on one project (material pre-processing + full clarification + adjudication).
- Run plan → review (skip explore — plan does an inline minimal investigation; v0.1 compatible).
- Stop after plan (only needed demand clarification).
- Run explore alone (just produce material + sufficiency, no plan/review).
- Run review only on an existing proposal (skip plan).
- **Condensed verdict**: when information is already sufficient, skip all stages and write a 3-8 line verdict to `verdict.md` (see [trigger-contract.md](references/trigger-contract.md) "自适应短路").
