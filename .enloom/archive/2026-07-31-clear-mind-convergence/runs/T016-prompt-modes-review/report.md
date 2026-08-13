# Worker Report: T016 prompt modes review

## Result

`done`

## Checks Run

| Check ID | Run state | Outcome | Evidence |
|---|---|---|---|
| R1 | run | pass | Read `phase-plan-P4.md`, T015 report/output, the four changed files, and `git diff`; each P4 acceptance criterion has a matching implementation. |
| R2 | run | pass | Ran a three-mode user-level prompt exercise against the contract and README prompts; each mode has a bounded, distinguishable behavior. |
| R3 | run | pass | `git diff --check` returned no output; source file inventory shows exactly four runtime files and no new runtime reference. |

## Evidence

- R1: `trigger-contract.md` defines `none`, `repository`, and `external` as evidence modes within one `decision` card; `decision.md` provides `evidence_mode` and `Not Checked`; `README.md` and `README_EN.md` contain equivalent copyable prompts.
- R2: `none` forbids all search; `repository` is local, read-only, and locator-aware; `external` is opt-in, decision-changing-only, 1–3 targeted questions in the prompts, and requires unavailable, stale, or conflicting sources to remain unchecked or assumptions.
- R3: `git diff --check` completed with no output. `find clear-mind-skill -type f | sort` returned only `SKILL.md`, `references/honest-limitations.md`, `references/templates/decision.md`, and `references/trigger-contract.md`.

## Not Checked

None.

## Known Blind Spots

- `cross-worker-real-isolation`: file ownership is evaluated from the diff, not an independent runtime; `blocks_check_ids=[]`.
- `cross-role-verification`: reviewer and writer may share a model/session despite this fresh review; `blocks_check_ids=[]`.
- `virtual-parallelism`: this review provides no evidence of runtime parallelism; `blocks_check_ids=[]`.

## Issues / Smallest Rework

None. No Registry entry is proposed.

## Return To Caller

`PASS / accepted` — P4's explicit evidence modes, card semantics, and bilingual prompts meet the packet acceptance criteria without restoring a lifecycle or enlarging the runtime surface.
