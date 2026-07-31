# Clear-Mind

> An optional decision-compressor skill: before committing to execution, decide whether work is worth doing and whether to act now.

Clear-Mind turns a raw idea or vague request into one inspectable decision card. It is not a default long-form requirements-analysis pipeline. It can run before an execution workflow such as Enloom, but is not a hard gate and never starts execution automatically.

## Current flow

```text
direct   -> complete the already-decided task normally
decision -> inspect only decision-changing evidence -> one decision card -> stop or recommend next work
```

- **direct**: clear implementation, bug fix, small edit, factual question, or an explicit “just do it.” No decision card or file.
- **decision**: the user has not yet decided whether to proceed, which direction to choose, or whether to invest now. Produce one concise card, not a default multi-stage analysis.

Every non-direct card names the positive target, negative target, facts, assumptions, preferences, key conflict, realistic options and tradeoffs, and recommendation. It also states two separate outcomes: `worth_doing=yes|conditional|no` and `do_now=now|later|no`.

`worth_doing=no` requires a better problem frame or smallest learning step. `do_now=later` requires an observable revisit condition.

## Copyable prompts

A `decision` can explicitly select its evidence depth: `evidence_mode=none|repository|external`. The default is `none`. All three modes serve one decision card; none restores a multi-stage exploration workflow.

### Organize directly (`none`)

```text
Use Clear-Mind to organize the following material:

<material>

evidence_mode=none. Do not search external information or inspect the repository;
use only the material supplied. Separate facts, assumptions, preferences, and
recommendations, then give the shortest executable next step.
```

### Explore the current repository (`repository`)

```text
Use Clear-Mind to explore the current repository and decide:

<question to decide>

evidence_mode=repository. Read only the code, documentation, configuration, and
history directly relevant to this decision. Do not modify files or search the web.

Output: current facts and key conflicts (with paths/locators), unconfirmed
assumptions, realistic options and costs, a recommendation, worth_doing / do_now,
and the smallest safe change scope if we continue.
```

### Complex decision with bounded external search (`external`)

```text
Use Clear-Mind to decide whether the following is worth doing and whether to start now:

<topic>

This is a complex task. evidence_mode=external. Use only currently available
external MCPs or authoritative sources to check unknown facts that could change the
recommendation; prioritize cost, capability limits, compliance, time-sensitive facts,
or the current competitive landscape. Limit the search to 1-3 targeted questions.
If a source is unavailable, missing, or conflicts with another source, label it
not checked / unconfirmed instead of presenting it as fact.

Output: positive and negative targets, verified facts (with sources), unchecked
items and reversal conditions, realistic options and tradeoffs, worth_doing / do_now,
and the smallest next step.
```

## Artifacts

The default is one inline card in the conversation. Write one durable record only when at least one threshold applies: the decision must survive across sessions; it is costly or hard to reverse; multiple owners need a shared boundary; or material facts are disputed and need an auditable trail.

```text
.clear-mind/
  <created>-<project>/
    decision.md
```

The same [`decision.md`](clear-mind-skill/references/templates/decision.md) template serves inline and durable records; it records evidence mode and unchecked material, while a durable record additionally contains sources, open assumptions, a revisit condition, and handoff status.

## Boundary

Clear-Mind owns the “whether and when” decision only. For accepted work that is long-running, multi-stage, cross-session, multi-owner, or needs independent execution evidence, it may recommend Enloom. It does not invoke Enloom, create `.enloom/**`, or dispatch work.

For the executable source of truth, see [clear-mind-skill/SKILL.md](clear-mind-skill/SKILL.md).

## Project layout

| Path | Role |
|---|---|
| [`clear-mind-skill/`](clear-mind-skill/) | Current runtime source and agent-facing SSOT |
| [`archive/history/`](archive/history/README.md) | Historical design, examples, and provenance; not current instruction |
| [`.enloom/`](.enloom/) | Orchestration state for this project, not Clear-Mind runtime documentation |

The installed copy is at `/Users/bigo/.agents/skills/clear-mind/` and was synchronized with `clear-mind-skill/` in P3; `diff -qr` verifies parity. Future source changes still require an explicit installed-copy sync.
