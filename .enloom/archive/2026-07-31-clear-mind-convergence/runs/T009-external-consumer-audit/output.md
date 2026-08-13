# T009 External Consumer Audit

## Scope and classification rule

This audit scanned the two packet-named external roots only:

- `/Users/bigo/.agents/skills/enloom/**`
- `/Users/bigo/.agents/skills/clear-mind/**`

The P0 inventory makes the retired surface **16** files, not 15: eleven
legacy reference documents (including `references/glossary.md`) and five
legacy templates. The scan includes all sixteen names plus the four runtime
artifact paths.

`hard` means removal would break a required runtime read. `optional` means the
reader explicitly tolerates absence. `historical` means provenance only.
`stale` means a live reader still describes the retired interface, rather than
the P1 `decision.md` contract.

## External-consumer table

| Consumer / locator | Legacy surface found | Classification | Dependency strength | Effect on P2 source cleanup | Separately authorized follow-up |
|---|---|---|---|---|---|
| Enloom Orient: `/Users/bigo/.agents/skills/enloom/references/workflow-steps.md:85` | `.clear-mind/<project>/review.md` | `optional` and `stale` | The text says “存在，可选读取”; missing file is skipped and Clear-Mind “不阻断 Orient”. | Does **not** block deletion of Clear-Mind's legacy source templates/methods. It does leave Enloom unable to discover the new durable `decision.md` record. | Updating Enloom's external workflow contract is outside P2's source-only authority and needs a separately scoped Enloom change. |
| Enloom trigger: `/Users/bigo/.agents/skills/enloom/references/trigger-contract.md:28` | Generic “Clear-Mind 做前置澄清”; no legacy filename/reference | `stale` semantic adjacency, not a legacy-file consumer | No artifact read or source path. | No cleanup block. | None required for source deletion; align wording only if an Enloom contract update is later approved. |
| Installed Clear-Mind v0.5: `/Users/bigo/.agents/skills/clear-mind/SKILL.md:16`, `:74-87` | Its own `explore/plan/review/verdict` lifecycle and legacy reference links | `stale` parallel runtime copy, not a consumer of source files | It is self-contained: scans found no source path, source-skill name, or symlink linkage. | Does **not** block source deletion, but it will continue exposing the old behavior until P3 sync. | Source-to-installed synchronization requires separate authorization because it writes `/Users/bigo/.agents/skills/clear-mind/**`. |
| Installed Clear-Mind legacy reference set: e.g. `/Users/bigo/.agents/skills/clear-mind/references/plan-method.md:13-18`, `/Users/bigo/.agents/skills/clear-mind/references/review-method.md:11-18` | Internal links and reads among legacy methods/templates and `.clear-mind/**/{explore,plan,review,verdict}.md` | `stale` internal dependency within installed v0.5 only | These references resolve only inside the installed copy; they do not read `clear-mind-skill/**`. | No source-cleanup block. | P3 sync/migration, not P2. |
| Retired source `references/glossary.md` | No Clear-Mind glossary locator in Enloom or installed-copy files outside the installed Clear-Mind's own legacy `SKILL.md:83` reference | No external consumer | Enloom's `SKILL.md:79` and `references/evidence-contract.md:139` link only to **Enloom's own** glossary via relative paths. | No source-cleanup block. The installed v0.5 self-reference is already covered by the separate-copy row. | P3 only if/when the installed copy is migrated. |
| New source live contract: `clear-mind-skill/SKILL.md:10-44`; `clear-mind-skill/references/trigger-contract.md:1-42`; `clear-mind-skill/references/honest-limitations.md:1-22` | No legacy method/template or `explore/plan/review/verdict` runtime references; it names `decision.md` only | No consumer | None | Supports source-only removal/archive of the P2 legacy set. | None. |

## Installed-copy separation

Facts:

- `diff -qr clear-mind-skill /Users/bigo/.agents/skills/clear-mind` reports differences only for `SKILL.md`, `honest-limitations.md`, `trigger-contract.md`, plus source-only `references/templates/decision.md`.
- No symlink exists under `/Users/bigo/.agents/skills/clear-mind`; no scanned Markdown file in either named root refers to `clear-mind-skill`, `NewIdeas/clear-mind`, or `/Users/bigo/.agents/skills/clear-mind` as a source dependency.

Conclusion: installed v0.5 is an unsynced, independently usable duplicate of
the prior runtime, not an external consumer of the source legacy files.

## Cleanup proposal (not executed)

Source-only P2 cleanup is safe with two explicit consequences:

1. Legacy source material may be removed from the live source surface or moved
   to the source history location without breaking the scanned external reader.
2. The result is not an end-to-end cutover: installed v0.5 remains legacy, and
   Enloom's optional Orient read remains stale for durable new `decision.md`
   records. Neither consequence requires an external write to finish source
   cleanup; both require separately authorized follow-up to change.

## Evidence record

- `E1` — Enloom's only scanned artifact-path consumer is the optional
  `review.md` read at `workflow-steps.md:85`.
- `E2` — Enloom's other Clear-Mind mention at `trigger-contract.md:28` has no
  artifact-path or legacy-reference locator.
- `E3` — the installed `SKILL.md:16, 31-35, 49-87` owns legacy lifecycle
  references internally; no source-location locator was found.
- `E4` — the P1 source live map above routes only to `decision.md`, trigger,
  and limitations, not to the legacy surface.
- `E5` — exact Clear-Mind glossary scans returned no external locator;
  Enloom's two generic `glossary.md` links are relative links to Enloom-owned
  files at `SKILL.md:79` and `references/evidence-contract.md:139`.

## Hypothesis (unverified)

If a future Enloom integration wants durable Clear-Mind context, it should
read the optional `decision.md` record rather than recreate the old
plan/review protocol. This is a migration proposal, not an observed
requirement of the currently scanned Enloom contract.
