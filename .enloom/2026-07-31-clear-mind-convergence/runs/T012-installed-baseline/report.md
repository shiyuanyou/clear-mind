# Worker Report: T012-installed-baseline

## Result

`done`

## Files Changed and Boundary Check

Wrote only `runs/T012-installed-baseline/output.md` and this report. Read the P3 plan, project state, source runtime tree, and installed runtime tree. No source, installed, Enloom-control, or Playbook file was modified; no sync was run.

## Checks Run

| check_id | outcome | evidence_ref |
|---|---|---|
| R1-source-surface | pass | `output.md` §Exact Copy Set and §Retained Installed Set After Sync |
| R2-installed-removal-set | pass | `output.md` §Exact Removal Set |
| R3-shared-content-delta | pass | `output.md` §Exact Copy Set |
| R4-decision-addition | pass | `output.md` §Exact Copy Set |
| R5-unexpected-installed-file | pass | `output.md` §Unexpected Installed Files |

## Evidence

- `find clear-mind-skill -type f -print | sort` returned exactly four source paths, recorded in `output.md` §Retained Installed Set After Sync.
- `find /Users/bigo/.agents/skills/clear-mind -type f -print | sort` returned nineteen installed paths: three shared paths plus the sixteen paths in `output.md` §Exact Removal Set.
- `cmp -s` returned exit `1` for each shared path; the source/installed SHA-256 values are recorded in `output.md` §Exact Copy Set.
- `test -f` confirmed source `references/templates/decision.md` (exit `0`) and its installed absence (exit `1`); `diff -qr` independently reports the source-only addition and every installed-only removal path.

## Not Checked

None. All packet-declared acceptance checks were executed.

## Known Blind Spots

- `B1`: This read-only baseline proves the filesystem state at inspection time, not successful future host-approved installation. `blocks_check_ids=[]`.
- `B2`: Cross-worker real isolation is not independently verified by this runtime; packet boundary discipline is the control. `blocks_check_ids=[]`.
- `B3`: A later installed target change by another process could invalidate this frozen set before T013. `blocks_check_ids=[]`.

## Risks and Next

The frozen T013 delta is exactly four copies/overwrites and sixteen named removals. T013 must obtain host approval before any installed-path write and must not use a broad deletion-by-discovery mechanism. T014 should verify empty source/installed diff, installed validation, four-file surface, and no out-of-bound changes.

## Return To Caller

`done` — R1–R5 passed with concrete tree, content-comparison, and existence evidence. Exact delta: 4 copy targets, 16 named removals, no unexpected installed file.
