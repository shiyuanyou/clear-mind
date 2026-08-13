# Decisions

## D001 — P0 is plan-first and source-read-only

- Date: 2026-07-31
- Status: active
- Decision: P0 may write only Enloom control/run artifacts and the workspace Playbook row. It must not edit `clear-mind-skill/**`, `README.md`, `README_EN.md`, or `/Users/bigo/.agents/skills/clear-mind/**`.
- Why: shorter text is not success by itself; the contraction boundary must be checked against real runtime ownership and later dogfood acceptance.

## D002 — Working contraction thesis

- Date: 2026-07-31
- Status: supported by P0 structure audit; behavioral quality remains unverified until dogfood
- Positive target: default output compresses to target (positive and negative), key facts/conflicts, options/tradeoffs, and recommended next step.
- Escalation target: state files and heavier evidence appear only for cross-session work, major irreversible decisions, multi-person collaboration, or evidence disputes.
- Semantic boundary: clearly distinguish facts, assumptions, preferences, and recommendations.
- Anti-target: do not default every vague idea into explore + A–F analysis + independent review + a full artifact set.
- Role boundary: Clear-Mind decides whether/what to do; Enloom controls long-running execution.

## D003 — P0 contraction plan accepted

- Date: 2026-07-31
- Status: accepted for planning only
- Decision: accept T001 as the baseline for the next user decision. Its four-file target, single decision-card shape, and P1/P2/P3 order are coherent and fully classified.
- Boundary: this does not authorize P1 source edits, deletion/archive of old runtime files, or installed-copy synchronization.
- Evidence: `runs/T001-baseline-contraction-audit/review-result.md`.

## D004 — P1 decision-compressor contract accepted

- Date: 2026-07-31
- Status: accepted
- Decision: source Clear-Mind now uses `direct` or `decision`, emits one inline decision card by default, separates facts/assumptions/preferences/recommendation, states `worth_doing` and `do_now`, and persists only one threshold-triggered `decision.md`.
- Boundary: old files remain untouched; no source-to-installed synchronization, deletion/archive, or automatic Enloom invocation occurred.
- Evidence: `runs/T002-contract-cutover/review-result.md`, `runs/T004-new-skill-dogfood/review-result.md`, and `runs/T007-p1-independent-review/review-result.md`.

## D005 — P2 source-only cleanup accepted

- Date: 2026-07-31
- Status: accepted
- Decision: delete the 16 unreachable legacy source files after local and external consumer audits. The retained source runtime is exactly the four P1 owners.
- Boundary: do not synchronize `/Users/bigo/.agents/skills/clear-mind/**` and do not modify Enloom's optional legacy `review.md` reader.
- Evidence: `runs/T008-local-consumer-audit/review-result.md`, `runs/T009-external-consumer-audit/review-result.md`, `runs/T010-source-cleanup/review-result.md`, and `runs/T011-p2-independent-review/review-result.md`.

## D006 — P3 source-to-installed convergence accepted

- Date: 2026-07-31
- Status: accepted
- Decision: synchronize the accepted four-file source package into `/Users/bigo/.agents/skills/clear-mind/` using exactly four named copies/overwrites and sixteen audited named removals. The resulting installed tree is byte-identical to source and passes structural validation.
- Boundary: do not alter Clear-Mind source semantics, root docs, or Enloom's optional legacy `review.md` reader.
- Evidence: `runs/T012-installed-baseline/review-result.md`, `runs/T013-installed-sync/report.md`, and `runs/T014-p3-independent-review/review-result.md`.
