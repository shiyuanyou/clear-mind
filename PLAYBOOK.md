---
playbook_contract: 2
---

# Workspace Playbook

> Project-level cross-skill registry. Detailed truth remains in each row's `state_source`.

> Contract note: field definitions, lifecycle values, and the Drydock Index
> schema are owned by Playbook Contract v2; the normative vocabulary is the
> workspace-playbook skill glossary. This file is only its compact materialization.

## Source Priority

1. Product SSOT owns product/runtime facts.
2. Each declared `state_source` owns its skill run's detailed state.
3. A handoff artifact owns the relation and closure feedback between runs.
4. This file owns only cross-skill identity, lifecycle summary, and pointers.

If this file conflicts with a source, repair this file.

For a new run, derive its identity, create the local authoritative source, and
write the row in the same user-requested landing change. Do not add a row that
points at a planned source.

## Fleet

| work_id | skill | skill_space | run_dir | lifecycle | stage | summary | state_source | handoff | created_at | updated_at | skill_rev |
|---|---|---|---|---|---|---|---|---|---|---|---|
| clear-mind-fixes | enloom | `.enloom` | `.enloom/2026-07-01-clear-mind-fixes` | docked | Phase 1 complete (3/3 worker PASS) | Phase 1 fixed path drift and landed v0.4 scheme A (adaptive short-circuit) and scheme B (askBQ direction push). | `.enloom/2026-07-01-clear-mind-fixes/project_state.md` | — | 2026-07-01 | 2026-07-01 | v0.5 |
| clear-mind-doc-focus | enloom | `.enloom` | `.enloom/2026-07-10-clear-mind-doc-focus` | docked | Phase 1 closed (T003 + T004 PASS) | Phase 1 split current docs from history archive and focused the skill's operational SSOT. | `.enloom/2026-07-10-clear-mind-doc-focus/project_state.md` | — | 2026-07-10 | 2026-07-10 | v0.5 |
| clear-mind-convergence | enloom | `.enloom` | `.enloom/2026-07-31-clear-mind-convergence` | docked | P4 accepted | Clear-Mind has a four-file decision-compressor surface with explicit evidence modes and matching installed parity; optional Enloom reader migration remains separate. | `.enloom/2026-07-31-clear-mind-convergence/project_state.md` | — | 2026-07-31 | 2026-07-31 | v0.5 |

## Drydock Index

| work_id | archived_at | record | summary |
|---|---|---|---|
