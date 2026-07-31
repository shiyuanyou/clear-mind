# Phase Plan: P1

## Phase Goal

Cut Clear-Mind over to the single-pass decision contract, then dogfood its direct, ambiguous, rejection/reframe, and durable-decision boundaries without syncing the installed copy or deleting the old runtime files.

## Anti Goal

Do not turn the decision card into a hidden multi-stage pipeline, delete/archive old files, alter `/Users/bigo/.agents/skills/clear-mind`, create `.enloom/**` from Clear-Mind, or claim behavioral quality before dogfood evidence.

## Constraints

- User accepted: `worth_doing` + `do_now`; inline by default plus one threshold-triggered `decision.md`; old artifacts remain physically present during P1.
- The four target owners are `SKILL.md`, `references/trigger-contract.md`, `references/honest-limitations.md`, and `references/templates/decision.md`.
- `README.md` and `README_EN.md` are public entry documents and must match the new contract.
- `verdict.md` and all superseded references remain untouched on disk and are not linked from the new live route.
- Installed-copy sync is explicitly deferred; `/Users/bigo/.agents/skills/clear-mind/**` is read-only throughout P1.
- C12 frozen preflight: independent sub-agent availability = yes, confirmed from this runtime on 2026-07-31.

## Strategy

hybrid: one serial source writer; after its accepted review, isolated baseline/new dogfood runs may write only their own result directories; integration and final review remain serial.

## Ownership Table

| Resource / path | Tier | Writer | Stage |
|---|---|---|---|
| `clear-mind-skill/SKILL.md`, `references/trigger-contract.md`, `references/honest-limitations.md`, `references/templates/decision.md`, `README.md`, `README_EN.md` | serial-integration zone | T002 coder | Execute |
| `runs/T002-contract-cutover/{output,report}.md` | parallel-write zone | T002 coder | Execute |
| `runs/T003-*/**`, `runs/T004-*/**` | parallel-write zone | assigned dogfood workers | Execute / Verify |
| `.enloom/task_board.md`, `project_state.md`, `decisions.md`, `tasks/**`, `archive/**`, all `review-result.md` | serial-integration zone | control | Plan / Verify / Integrate / Close |
| `/Users/bigo/.agents/skills/clear-mind/**`, all old runtime files, `archive/history/**` | read-only zone | no one | All |

## Reference Tolerance Decision

The new live documents use Markdown links to existing target files. Their targets are created by the single serial writer, so no dangling-reference or Promise Registry mechanism is needed.

## Promise Registry Draft

Not needed: no worker forward-declares an output consumed by another worker before the serial source write completes.

## Tasks

- T002: rewrite the four target owners and both README entry documents; create `decision.md`; run static contract checks.
- T003/T004: after T002 acceptance, run the same four dogfood cases as isolated old-installed-copy and new-source suites, with per-case evidence. They launch together as the baseline/new pair.
- T007: independent reviewer checks T002 plus all dogfood evidence and proposes the P1 verdict.

## Review Plan

- Control applies the Evidence Contract to T002 before dogfood dispatch.
- T003/T004 are comparison evidence, not permission to mutate the source; they write only their own outputs.
- T007 runs in a fresh reviewer context, report-first, and cannot edit source or control state.
- Any live reference to old staged files, any unexpected file write in D1/D2, or any Enloom auto-invocation is an acceptance-blocking failure.

## Human Decisions Needed

- recon decision: no. P0 classified the full current surface and the P1 paths are fixed.

## Gate Check

- Phase goal is clear: yes
- Acceptance criteria are clear: yes
- Parallel ownership is defined if needed: yes
- Promise Registry drafted if forward declarations exist: not-needed
- recon considered: yes
- Landing gate confirmed: this phase plan is written to `tasks/phase-plan-P1.md`: yes
