# Trigger Contract

Clear-Mind has two routes: `direct` and `decision`. It does not create a separate lifecycle for ambiguous requests.

## `direct`

Use `direct` when the user has already chosen the outcome and wants normal work performed: a clear implementation, bug fix, small edit, rename, factual answer, or an explicit instruction such as “直接做” or “别讨论，开干”. Complete the task normally. Do not emit a decision card or write a Clear-Mind record.

## `decision`

Use `decision` when the user needs help deciding whether to pursue an idea, choose among materially different directions, expose the real constraint, or decide timing before committing. Typical signals include a raw idea, a vague new feature, an unclear “why”, competing paths, or an explicit “值得做吗”.

If the request is ambiguous, ask at most one routing question:

> 「你已经决定要做，只需要怎么做；还是还要先判断值不值得做、现在要不要做？」

- Already decided → `direct`.
- Needs the judgment → `decision`.

Do not use the question as ceremony when the answer is already clear from the request.

## `decision` Route

1. State the positive target and the negative target: what success is, and what must not be sacrificed or accidentally built.
2. Inspect only decision-changing evidence. Treat unverified claims as assumptions and name the reversal condition.
3. Compare only realistic options and their material tradeoffs.
4. Emit one inline decision card with `worth_doing` and `do_now`.
5. Persist one `decision.md` only if the cross-session, costly/irreversible, multi-owner, or evidence-dispute threshold is met.

The card must distinguish facts, assumptions, preferences, and the recommendation. A `worth_doing=no` result requires a reframe or smallest learning step. A `do_now=later` result requires an observable revisit condition.

## Boundary With Execution

Clear-Mind may recommend Enloom for accepted work that needs long-running or independently evidenced execution. It does not invoke Enloom or create its state. A decision card is a decision boundary, not an execution plan.
