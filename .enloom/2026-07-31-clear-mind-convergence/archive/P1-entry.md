# Archive Entry: P1

Date: 2026-07-31
Review Result: accepted

## Completed

Cut over the source Clear-Mind contract to a single decision card and dogfooded its direct, inline-decision, rejection/reframe, and durable-decision boundaries.

## Outputs

- Source contract: `clear-mind-skill/SKILL.md`, `references/trigger-contract.md`, `references/honest-limitations.md`, and `references/templates/decision.md`.
- Entry docs: `README.md`, `README_EN.md`.
- Evidence runs: T002 cutover, T003 old baseline, T004 new source, and T007 independent review.

## Evidence

T002 static checks passed; T004 predicts D1/D2/D3 with zero Clear-Mind files and D4 with exactly one `decision.md`, with zero Enloom invocations. T007 independently recounted all frozen claims and proposed `PASS`.

## Verification

- checks_run: T002 C1–C5; T003 C1–C5; T004 C1–C5; T007 C1–C5.
- passed: all required checks are `run / pass / present`.
- failed: none.
- not_run: none.

## Decisions Updated

D004 accepts the P1 source contract; no P2/P3 cleanup or source-to-installed sync is authorized.

## Project State Updated

P1 is closed and the next decision gates are recorded. Compaction did not trigger.

## Registry Updates

Old-artifact consumers remain a Pending Dependency. Installed-copy synchronization remains intentionally deferred. No Broken References, Accepted With Risk, or Rejected Reports were added.

## Open Risks Carried Forward

Dogfood is rule-derived, so it proves the documented contract and predicted shape, not live artifact landing, downstream consumption, or installed-copy adoption.

## Raw Material Handling

Full worker evidence remains in `runs/T002-contract-cutover/`, `runs/T003-old-skill-dogfood/`, `runs/T004-new-skill-dogfood/`, and `runs/T007-p1-independent-review/`; it was not copied into project state.

## Next Step

Decide old-artifact compatibility before P2 cleanup; separately authorize source-to-installed synchronization before P3.
