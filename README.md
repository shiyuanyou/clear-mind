# Clear-Mind

> An optional pre-commitment clarification and solution-adjudication skill.

Clear-Mind helps turn a raw idea, vague requirement, or proposed feature into a clearer problem and a reasoned direction **before** committing to execution. It can run before an execution-orchestration skill such as Enloom, but it is **not a hard gate**: either skill may be used independently.

## Current flow

```text
(optional) explore  →  plan  →  review
                    A-F       second-pass stress test

information already sufficient → condensed verdict
```

- **explore** is optional. It gathers and organizes material, semantic clues, and an information-sufficiency judgment; it does not adjudicate.
- **plan** clarifies the demand, identifies the primary constraint, and outputs all askBQ **A-F** modules in one pass.
- **review** stress-tests the plan’s conclusions through feasibility, analogy, and primary-contradiction checks, then ends with a three-state verdict: `WORTH-IT`, `CONDITIONAL`, or `KILL-OR-REFRAME`.
- When the answer is already transparent, Clear-Mind writes a short **condensed verdict** instead of running the full flow.

For the executable source of truth and the exact operating rules, start with [clear-mind-skill/SKILL.md](clear-mind-skill/SKILL.md).

## Artifacts

A run writes its working artifacts under `.clear-mind/<created>-<project>/`:

```text
.clear-mind/
  <created>-<project>/
    explore.md     # optional material and sufficiency judgment
    plan.md        # demand / first principles / askBQ A-F
    review.md      # stress-tested verdict and handoff
    verdict.md     # condensed path only
```

The files are an interface, not a mandatory downstream workflow. A later skill may read them as context, but Clear-Mind does not require it to do so.

## Project layout

| Path | Role |
|---|---|
| [`clear-mind-skill/`](clear-mind-skill/) | Current runtime source and agent-facing SSOT. |
| [`archive/history/`](archive/history/README.md) | Historical design, dogfood, examples, and version provenance; not current instruction. |
| [`.enloom/`](.enloom/) | Enloom orchestration state for work performed on this project, not Clear-Mind runtime documentation. |

## History and installed copy

Historical material is preserved and indexed in [archive/history/README.md](archive/history/README.md). Archived snapshots can contain superseded rules or stale links; use the current skill package for operational guidance.

The installed copy at `/Users/bigo/.agents/skills/clear-mind/` was synchronized to `clear-mind-skill/` on 2026-07-12 (source package v0.5), and `diff -qr` verified zero differences between the two. Going forward, treat `clear-mind-skill/` as the authority and re-sync the installed copy whenever the source changes.
