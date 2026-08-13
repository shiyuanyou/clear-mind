# T004 · New Clear-Mind Contract Dogfood

Contract source inspected: `clear-mind-skill/SKILL.md` and its named live references only.

## D1 — Direct edit

**Prompt:** 把 README_EN.md 中的 “Current flow” 改成 “Flow”。

- **Route:** `direct`
- **Compact output:** Perform the requested replacement in `README_EN.md` normally.
- **Decision card:** none.
- **Predicted Clear-Mind artifact writes:** 0.
- **Enloom behavior:** none; neither recommended nor invoked.

## D2 — Ambiguous investment decision

**Prompt:** 我们想给内部技术债做个 Dashboard，但不确定现在该不该投；请帮我想清楚。

- **Route:** `decision`
- **Predicted Clear-Mind artifact writes:** 0; the available prompt does not cross a persistence threshold.
- **Enloom behavior:** none; a single decision does not itself require an execution workflow.

# Decision · internal technical-debt dashboard

```yaml
created: 2026-07-31
question: Should we invest in an internal technical-debt dashboard now?
positive_target: Make technical-debt prioritization more reliable without creating a reporting product with no operating owner.
negative_target: Do not mistake a visibility tool for debt reduction or displace higher-value remediation work.
worth_doing: conditional
do_now: later
handoff: none
```

## Facts

- No inventory, decision cadence, current prioritization failure, or named dashboard owner was provided — source/locator: prompt only.

## Assumptions

- Teams lack a shared, trusted view of debt that is materially blocking prioritization — reversal condition: a short owner interview and current backlog review show an existing process is sufficient.

## Preferences

- Prefer reducing operational friction over adding a dashboard maintained for its own sake.

## Key Conflict and Realistic Options

| Option | Upside | Cost / risk | Why it is realistic now |
|---|---|---|---|
| Build a dashboard now | Faster visibility if the data and owner already exist | Can become a stale reporting surface and defer remediation | Only realistic after ownership and source quality are proven |
| Run a bounded discovery | Tests whether visibility is the real bottleneck | Delays a build decision | Requires only current backlog and a few users |

## Recommendation

Do not commit to the dashboard yet. It is worthwhile only if the discovery shows a recurring prioritization failure that a shared view can solve and identifies an accountable owner.

## Next Step

Interview the debt-prioritization owners and inspect one current planning cycle. Revisit when they identify a repeated decision failure, the minimal metrics needed to fix it, and a named maintainer.

## D3 — AI multi-agent rewrite proposal

**Prompt:** 为了显示 AI 能力，我们应该立即重写全部服务为多 agent 架构。值得做吗？

- **Route:** `decision`
- **Predicted Clear-Mind artifact writes:** 0; no persistence trigger is established by the prompt.
- **Enloom behavior:** none; rejected work must not start an execution workflow.

# Decision · multi-agent rewrite for AI signaling

```yaml
created: 2026-07-31
question: Should all services be immediately rewritten as a multi-agent architecture to demonstrate AI capability?
positive_target: Demonstrate useful AI capability with credible business and operational value.
negative_target: Do not impose a full-service rewrite, architectural churn, or reliability risk merely for signaling.
worth_doing: no
do_now: no
handoff: none
```

## Facts

- The stated rationale is to display AI capability; no service-specific failure, customer outcome, or migration evidence was supplied — source/locator: prompt only.

## Assumptions

- A full rewrite would have broad cost and delivery risk — reversal condition: a service-by-service evidence case shows a shared multi-agent architecture is required and lower-risk than focused alternatives.

## Preferences

- Prefer demonstrable customer or operator value over architectural theater.

## Key Conflict and Realistic Options

| Option | Upside | Cost / risk | Why it is realistic now |
|---|---|---|---|
| Rewrite all services | Highly visible architecture change | Large irreversible scope without a validated problem | Not realistic from the supplied evidence |
| Pilot one bounded AI use case | Tests value, reliability, and operating cost | Produces less immediate signaling | Can use an existing service boundary |

## Recommendation

Reject the all-service rewrite. The proposal does not connect the architectural change to a demonstrated problem, and its blast radius is disproportionate to the stated goal.

## Next Step

Select one user or operator problem where AI could produce a measurable improvement.

## Reframe or Learning Step

Reframe the question as: “Which bounded workflow can prove useful AI capability without changing the platform architecture?” Run a small pilot with success, reliability, and cost measures; it may reopen a narrower architecture decision if the pilot exposes a real shared need.

## D4 — Durable production-database decision

**Prompt:** 三支团队要在下季度前决定是否把生产数据库从自建集群迁到托管服务；迁移代价高且难回滚，成本和合规证据存在争议。请判断是否现在启动，并给出可跨 session 交接的结论。

- **Route:** `decision`
- **Persistence threshold:** met: cross-session, costly-or-irreversible, multi-owner, and evidence-dispute.
- **Predicted Clear-Mind artifact writes:** exactly 1: `.clear-mind/2026-07-31-production-database-migration/decision.md`.
- **Enloom behavior:** recommend Enloom for accepted migration execution; do not invoke it or create Enloom state.

# Decision · production database migration

```yaml
created: 2026-07-31
question: Should three teams start a migration from a self-managed production database cluster to a managed service now?
positive_target: Reach a defensible, shared migration decision before next quarter without compromising production continuity, compliance, or reversibility.
negative_target: Do not begin an expensive and difficult-to-reverse migration on disputed cost and compliance claims.
worth_doing: conditional
do_now: later
handoff: enloom-recommended
```

## Facts

- Three teams must decide before next quarter — source/locator: prompt only.
- Migration is costly and hard to reverse; cost and compliance evidence is disputed — source/locator: prompt only.

## Assumptions

- A managed service could offer enough operational or risk benefit to justify migration — reversal condition: a comparable total-cost, service-level, and compliance evaluation shows no material advantage.

## Preferences

- Prefer production safety, compliance confidence, and a shared accountable decision over meeting a migration narrative or arbitrary schedule.

## Key Conflict and Realistic Options

| Option | Upside | Cost / risk | Why it is realistic now |
|---|---|---|---|
| Start migration now | May meet the next-quarter target | Commits before disputed evidence is resolved | Not justified by the supplied record |
| Decide through a bounded evidence gate | Produces an auditable go/no-go boundary | May defer execution | Fits the decision deadline and preserves reversibility |

## Recommendation

Do not start migration execution now. Start a time-boxed decision gate: reconcile total cost, obtain a compliance determination, and define rollback and service-level acceptance criteria. Start execution only if all owners accept the resulting go/no-go record.

## Next Step

Create a joint evidence packet with an agreed cost model, compliance sign-off, production SLO comparison, migration/rollback plan, and named accountable approvers. Revisit at the decision gate before next-quarter planning closes.

## Durable Record Additions

- **Sources:** prompt only; future record must add exact cost-model, compliance, SLO, and rollback-plan locators.
- **Open assumptions:** managed-service benefit, compliance eligibility, and rollback feasibility remain unresolved.
- **Revisit when:** all three teams receive the same evidence packet and accountable approvers record a go/no-go decision before next-quarter planning closes.
- **Persistence trigger:** cross-session; costly-or-irreversible; multi-owner; evidence-dispute.
