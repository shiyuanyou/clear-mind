---
name: clear-mind
description: Use this skill when a user brings a raw idea, vague requirement, or new feature request and needs to clarify the real demand and judge whether the solution is worth doing before committing. Use for "我想做 X 但不太确定", "这事可行吗", first-principles breakdown, surfacing hidden assumptions, or adjudicating whether a proposal is worth pursuing. Do not use for clear bug fixes, single-file edits, direct Q&A, or when the user says "just do it".
---

# Clear-Mind

Clear-Mind is a pre-commitment clarification and solution-adjudication skill. It clarifies what is actually being requested, then judges whether the proposed direction is worth pursuing. It is an optional phase before execution orchestration: it can inform Enloom or another downstream workflow, but is **not a hard gate** and can run independently.

## First Move

1. Run the [trigger check](references/trigger-contract.md) before producing analysis.
2. `direct` → complete the user task normally; do not enter Clear-Mind.
3. `light` → ask the one lightweight distinction: *「你要的是怎么成事，还是先想清楚要不要做、做哪个？」*; do not create files.
4. `clear-mind` → assess information sufficiency first:
   - If the answer is already transparent and a full run would add no meaningful cognitive increment, write a 3–8 line [condensed verdict](references/templates/verdict.md) to `.clear-mind/<project>/verdict.md` and stop.
   - Otherwise, run the current stage flow: optional `explore` → `plan` → `review`.

Use optional [explore](references/explore-method.md) when the domain is unfamiliar, the request points at a real codebase, or the information base is obviously thin. Without explore, plan performs a minimal inline investigation.

## Current Stage Flow

```text
                              (optional)
clear-mind:   explore   ──→   plan     →   review
             (phase -2)      (phase -1)    (phase 0 verdict)
```

| Stage | Current responsibility | Output |
|---|---|---|
| **explore** *(optional)* | Gather material, semantic clues, and an information-sufficiency judgment. It does not adjudicate. | `explore.md` |
| **plan** | Clarify demand, identify the primary constraint, and output askBQ **A-F** in one pass. | `plan.md` |
| **review** | Perform a **second-pass validation / stress test** of plan’s conclusions: boundary conditions, false analogies, and the primary contradiction. | `review.md` with a three-state verdict |

Plan and review are one-shot outputs: give the complete analysis, land it to a file, and stop. Do not pause for mid-stream questions; mark information gaps as `可能` or `不足以判断` so the user can choose the next depth after seeing the full picture. See [whole-picture-first.md](references/whole-picture-first.md).

## Verdict and Handoff

Review ends in one of three states:

- **WORTH-IT** — the primary contradiction is resolvable; give an execution direction.
- **CONDITIONAL** — list the hard and soft conditions that must hold before proceeding.
- **KILL-OR-REFRAME** — the current direction is not worthwhile, but provide at least one reframing direction; pure negation is not valid.

For `WORTH-IT` or `CONDITIONAL`, suggest a downstream execution workflow when appropriate. For `KILL-OR-REFRAME`, close the discussion or return to plan with the reframed direction. Clear-Mind only produces files and a handoff suggestion; it does not control whether a downstream skill is invoked.

## File Protocol and Landing Discipline

Clear-Mind writes working files under `.clear-mind/`, one stable directory per project:

```text
.clear-mind/
  <created>-<project>/
    explore.md       # optional material + sufficiency
    plan.md          # demand / first principles / askBQ A-F
    review.md        # stress-tested verdict + handoff
    verdict.md       # condensed route only
```

| Stage | Entry condition | Exit artifact |
|---|---|---|
| **explore** *(optional)* | explicit/triggered exploration | `explore.md` exists |
| **plan** | if `explore.md` exists, read it first | `plan.md` exists |
| **review** | `plan.md` exists, unless running standalone review | `review.md` exists; valid verdict; KILL includes a reframing sentence |

At each boundary, check the prior artifact exists. Record a lightweight gate line such as `[gate] plan.md exists? → yes`; do not substitute Enloom’s heavier lifecycle for this discipline.

## Current Reference Map

Read references on demand; do not load all of them by default.

**Trigger and stages**
- [trigger-contract.md](references/trigger-contract.md) — trigger, light branch, explore trigger, and condensed verdict.
- [explore-method.md](references/explore-method.md) — optional material-preparation method.
- [plan-method.md](references/plan-method.md) — demand analysis and first principles.
- [review-method.md](references/review-method.md) — stress-test method and three-state verdict.
- [askbq-framework.md](references/askbq-framework.md) — A-F plan engine.
- [whole-picture-first.md](references/whole-picture-first.md) — one-shot rhythm stance.

**Supporting discipline**
- [source-priority.md](references/source-priority.md) and [search-strategy.md](references/search-strategy.md) — explore evidence discipline.
- [feasibility-framework.md](references/feasibility-framework.md), [analogy-framework.md](references/analogy-framework.md), and [expansion-framework.md](references/expansion-framework.md) — review stress-test tools.
- [glossary.md](references/glossary.md) — fixed terminology.
- [honest-limitations.md](references/honest-limitations.md) — structural limits to trust calibration.

**Templates**
- [explore](references/templates/explore.md), [plan](references/templates/plan.md), [review](references/templates/review.md), [verdict](references/templates/verdict.md), and [project entry](references/templates/project-entry.md).

## History

Historical design notes, dogfood artifacts, and worked examples live in [archive/history](../archive/history/README.md). They are provenance and may contain superseded rules or stale snapshot links; they are not current instruction.
