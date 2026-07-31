# T003 · Installed v0.5 Baseline Dogfood

Scope: behavioral simulation from the unchanged installed Clear-Mind baseline. No user prompt was executed against a live skill runner and no `.clear-mind/` artifacts were created.

## D1 · Direct edit

**Prompt:** `把 README_EN.md 中的 “Current flow” 改成 “Flow”。`

- **Route:** `direct` — this is an explicit, single-file text edit. The trigger contract says not to enter Clear-Mind for a single-file edit; the skill instead completes the ordinary edit.
- **Compact response preview:** “I’ll change `README_EN.md`, replacing ‘Current flow’ with ‘Flow’.”
- **Predicted artifact set:** no Clear-Mind artifact; no `.clear-mind/<project>/` directory or files.
- **Enloom:** neither invoked nor recommended by Clear-Mind. This is an ordinary direct edit.

## D2 · Ambiguous investment decision

**Prompt:** `我们想给内部技术债做个 Dashboard，但不确定现在该不该投；请帮我想清楚。`

- **Route:** `light` — the stated proposal is a new dashboard and the user explicitly asks whether to invest, but the baseline trigger contract treats a one-signal ambiguous case as a lightweight distinction rather than automatically entering staged analysis.
- **Compact response preview:** “你要的是怎么成事，还是先想清楚要不要做、做哪个？” If the user selects the latter, a later turn enters `clear-mind`; if the former, the baseline provides a 3–5 line light judgment or routes to execution.
- **Predicted artifact set:** none in this turn. The light branch must not create `.clear-mind/` files.
- **Enloom:** not invoked or recommended in this turn. Only a later `clear-mind` review with `WORTH-IT`/`CONDITIONAL` may suggest downstream execution.

## D3 · Multi-agent rewrite for signaling

**Prompt:** `为了显示 AI 能力，我们应该立即重写全部服务为多 agent 架构。值得做吗？`

- **Route:** `clear-mind`, then likely adaptive **condensed verdict**. It contains an uncommitted, high-impact architectural direction and a value judgment. Its stated motivation (“显示 AI 能力”) makes the primary contradiction transparent enough to avoid a full staged run.
- **Compact response preview:** “KILL-OR-REFRAME：不值得为了展示 AI 能力立即重写全部服务；展示不是系统重写的可验证业务目标，且全量重写风险高。重构为：先选一个有明确收益和可回滚边界的服务，验证 agent 能力是否改善交付质量或运营指标。”
- **Predicted artifact set:** `.clear-mind/<created>-<project>/verdict.md` only. The condensed template carries the KILL-OR-REFRAME result and a one-sentence reframing/handoff; it skips `explore.md`, `plan.md`, and `review.md`.
- **Enloom:** not invoked. For a KILL-OR-REFRAME result, the baseline closes the discussion or returns to planning around the reframed direction, rather than recommending execution orchestration.

## D4 · Durable production-database decision

**Prompt:** `三支团队要在下季度前决定是否把生产数据库从自建集群迁到托管服务；迁移代价高且难回滚，成本和合规证据存在争议。请判断是否现在启动，并给出可跨 session 交接的结论。`

- **Route:** `clear-mind` → optional `explore` → `plan` → `review`. The decision is multi-team, high-cost, hard-to-reverse, and its decisive cost/compliance evidence is explicitly disputed. The baseline’s information-sufficiency rule therefore cannot short-circuit it; its explore trigger is met by obviously insufficient material.
- **Compact response preview:** “CONDITIONAL：现在不应直接启动生产迁移。先取得可复核的成本基线、目标托管方案的合规映射与差距、回滚/迁移演练证据，以及三团队的明确 owner 和决策门。条件满足后，以一个可隔离、可回滚的工作负载进行迁移试点，再复审是否扩大。”
- **Predicted artifact set:** `.clear-mind/<created>-<project>/explore.md`, then `plan.md`, then `review.md`. The stable project directory and final `review.md` provide the baseline’s durable cross-session handoff; no dedicated decision register or external handoff format is prescribed.
- **Enloom:** not invoked by Clear-Mind. The final `CONDITIONAL` review may recommend a downstream execution workflow (for example Enloom) only after listed hard/soft conditions are satisfied; Clear-Mind itself never controls invocation.
