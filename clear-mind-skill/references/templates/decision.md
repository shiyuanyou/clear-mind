# Template: decision.md

> Use this one card inline by default. Persist it as the only file at `.clear-mind/<created>-<project>/decision.md` only when the persistence threshold is met.

# Decision · <project or topic>

```yaml
created: <YYYY-MM-DD>
question: <decision to make>
positive_target: <what success is>
negative_target: <what must not be sacrificed or accidentally built>
worth_doing: <yes | conditional | no>
do_now: <now | later | no>
handoff: <none | enloom-recommended>
evidence_mode: <none | repository | external>
```

## Facts

- <observed claim> — source/locator: <path, line, URL, or unavailable>

## Assumptions

- <unverified belief> — reversal condition: <what would change this decision>

## Not Checked

- <material fact not checked because the selected mode excludes it, a source was unavailable, or sources conflict> — decision effect: <what would change if confirmed>

## Preferences

- <stakeholder value choice; not a fact>

## Key Conflict and Realistic Options

| Option | Upside | Cost / risk | Why it is realistic now |
|---|---|---|---|
| <option> | <upside> | <cost or risk> | <basis> |

## Recommendation

<Synthesize the labeled material. State why the selected option best serves the positive target without violating the negative target.>

## Next Step

<The smallest safe commitment or learning action that changes knowledge. For `do_now=later`, include an observable revisit condition.>

## Reframe or Learning Step

> Required when `worth_doing=no`.

<A better problem frame or the smallest learning step that could reopen the decision.>

## Durable Record Additions

> Include this section only when the card is persisted.

- **Sources:** <exact locators and URLs used>
- **Open assumptions:** <unresolved items that could reverse the decision>
- **Revisit when:** <observable condition>
- **Persistence trigger:** <cross-session | costly-or-irreversible | multi-owner | evidence-dispute>
