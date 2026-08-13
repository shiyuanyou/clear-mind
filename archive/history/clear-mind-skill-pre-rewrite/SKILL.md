---
name: clear-mind
description: Use this skill when a user brings a raw idea, vague requirement, or proposed feature and needs a concise decision about whether it is worth doing and whether to act now. Do not use it for direct implementation requests, clear bug fixes, single-file edits, factual Q&A, or when the user says to proceed directly.
---

# Clear-Mind

Clear-Mind is a decision compressor used before commitment. It decides whether and when to act; it is not a default requirements-analysis pipeline or an execution workflow.

## First Move

1. Run the [trigger check](references/trigger-contract.md).
2. `direct` → complete the requested task normally. Do not produce a decision card or write a Clear-Mind file.
3. `decision` → inspect only evidence that could change the recommendation or whose failure cost is material, then emit one concise decision card using the [canonical template](references/templates/decision.md).

Answer in one pass. Include only facts, assumptions, preferences, conflicts, options, and tradeoffs that affect the choice. Mark unknowns as unknown; do not manufacture evidence or turn ordinary uncertainty into a research project.

## Decision Contract

Every non-direct decision card must distinguish these labels:

- **Facts** — observed claims with a source or locator when available.
- **Assumptions** — unverified beliefs, including what would reverse them.
- **Preferences** — stakeholder value choices; never present them as facts.
- **Recommendation** — the synthesized judgment, traceable to the preceding labels.

State both axes explicitly:

```text
worth_doing = yes | conditional | no
do_now = now | later | no
```

`worth_doing=no` must include either a better problem frame or the smallest learning step that could reopen the decision. `do_now=later` must include an observable revisit condition. A negative or deferred decision ends with that reframe, evidence request, or learning step; it does not become an execution plan.

## Evidence and Persistence

Default output is an inline card in the conversation. Evidence depth is selected via `evidence_mode` (`none` default | `repository` | `external`) — see [trigger-contract.md §Evidence Mode](references/trigger-contract.md#evidence-mode).

Persist exactly one `decision.md` at `.clear-mind/<created>-<project>/decision.md` only when at least one condition holds:

1. The decision must survive across sessions.
2. It is materially costly or hard to reverse.
3. Multiple owners need a durable shared boundary.
4. Material facts are disputed or need an auditable evidence trail.

Otherwise, do not create a file. The durable record uses the same card plus source locators, open assumptions, a revisit condition, and its handoff status.

## Handoff Boundary

Clear-Mind owns only the decision and its optional record. For accepted work that is long-running, multi-stage, cross-session, multi-owner, or needs independently evidenced execution, it may recommend Enloom. It never invokes Enloom, dispatches workers, creates `.enloom/**`, or begins execution automatically.

## Live Reference Map

- [trigger-contract.md](references/trigger-contract.md) — the `direct` / `decision` routing contract.
- [decision.md](references/templates/decision.md) — one card for inline and durable decisions.
- [honest-limitations.md](references/honest-limitations.md) — trust calibration for the single-pass model.

## History

Historical material lives in [archive/history](../archive/history/README.md). It is provenance, not current instruction.
