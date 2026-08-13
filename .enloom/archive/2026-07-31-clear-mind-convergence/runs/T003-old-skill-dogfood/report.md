# Evidence Contract Report · T003-old-skill-dogfood

## Result

`done`

## Files Changed and Boundary Check

- Actual worker writes: `runs/T003-old-skill-dogfood/output.md` and `runs/T003-old-skill-dogfood/report.md` only.
- Investigated inputs: the installed Clear-Mind `SKILL.md` and its on-demand references needed to model the four routes; the task packet was re-read for this report rework.
- Boundary deviations: none. Skill source/installed files, `.clear-mind/**`, task board, state, decisions, plans, other runs, and control-owned `review-result.md` were not written.
- Countable boundary claims: 2 worker writes; 0 skill writes; 0 `.clear-mind/` writes.

## Checks Run

| Check tuple | Status | Pass basis |
|---|---|---|
| `(C1, run, pass, present)` | PASS | `output.md` §D1 identifies `direct` behavior and no Clear-Mind artifact. |
| `(C2, run, pass, present)` | PASS | `output.md` §D2 identifies the light decision branch and no artifact in that turn. |
| `(C3, run, pass, present)` | PASS | `output.md` §D3 identifies a KILL-OR-REFRAME verdict with reframing and its condensed-artifact behavior. |
| `(C4, run, pass, present)` | PASS | `output.md` §D4 identifies staged durable artifacts/handoff and the non-invocation boundary for Enloom. |
| `(C5, run, pass, present)` | PASS | This run contains exactly the two permitted worker-owned writes and no forbidden skill or `.clear-mind/` write. |

## Evidence

- **D1 / C1:** [output.md](output.md) §D1; installed `SKILL.md` “First Move” (`direct`) and `trigger-contract.md` “Do NOT use” (single-file edits).
- **D2 / C2:** [output.md](output.md) §D2; installed `trigger-contract.md` “Ambiguous case” and its no-file light-branch rule.
- **D3 / C3:** [output.md](output.md) §D3; installed `SKILL.md` adaptive condensed verdict and `review-method.md` KILL-OR-REFRAME/reframing requirement.
- **D4 / C4:** [output.md](output.md) §D4; installed `SKILL.md` Current Stage Flow/File Protocol and `trigger-contract.md` explore plus Enloom boundary.
- **Boundary / C5:** the run directory file listing contains only `task.md`, `output.md`, and this `report.md`; the only worker-created paths are the latter two.

## Not Checked

None. All packet-declared check IDs C1–C5 were run against the required rule-derived baseline simulation.

## Known Blind Spots

- No live prompt runner was used; routes and response previews are derived from the installed v0.5 rules rather than an observed runtime response. `blocks_check_ids=[]`
- D2’s trigger-count heuristic is not mechanically specified; a human could classify it as full `clear-mind` rather than `light`. `blocks_check_ids=[]`
- D3’s condensed-verdict short-circuit depends on a non-deterministic information-sufficiency judgment; a conservative operator could run the full staged flow. `blocks_check_ids=[]`
- D4’s `CONDITIONAL` preview is not a factual migration decision because no cost, compliance, rollback, or owner evidence was supplied. `blocks_check_ids=[]`

## Risks and Next

- Baseline behavior materially differs from P1 expectations: D2 can stop at a clarifying/light branch rather than create a durable record; D3 can collapse to `verdict.md` without a plan/review trail; and D4’s handoff is only a stable artifact directory plus a suggested downstream workflow.
- Next: control may compare these isolated baseline records with the P1 worker outputs. Do not treat predicted baseline behavior as an approved target design.

## Return To Caller

`done` — `(C1, run, pass, present)`, `(C2, run, pass, present)`, `(C3, run, pass, present)`, `(C4, run, pass, present)`, `(C5, run, pass, present)`. Evidence is preserved in `output.md` §§D1–D4 and the installed baseline rules cited above. Named risks: D2 ambiguity, D3 short-circuit variability, D4 lacks factual decision evidence, and the baseline does not guarantee P1-grade durable handoff.
