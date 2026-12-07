# Product Metrics

## North-star
<!-- Mirror from strategy.md -->
Brains active this week (a save in the last 7 days). See [strategy](../strategy.md#north-star-metric). Current: 1 brain with any save at all, as of 2026-12-01. [source/adhoc/2026-12-01-coordinator-chat.md](../../source/adhoc/2026-12-01-coordinator-chat.md)

## AARRR

### Acquisition
- Current: 4 sign-ins as of 2026-12-01, none created after 2026-11-28; the link hasn't been shared yet. [source/adhoc/2026-12-01-coordinator-chat.md](../../source/adhoc/2026-12-01-coordinator-chat.md)
- Launch day: 4 sign-ins as of 2026-11-27. Inference: all four are the owner and go-live test accounts. [source/adhoc/2026-11-28-growth-strategy-draft.md](../../source/adhoc/2026-11-28-growth-strategy-draft.md)
- Definition: sign-ups per week (S48).
- Source: production database (`auth.users`); no visitor analytics by decision. A source tag on our own links, saved at sign-up, was decided on 2026-12-05 and isn't built yet ([decision](../../decisions/2026-12-05-signup-source-tag.md)). The proof that unlocks ads: 20 trials from free posts within 30 days ([decision](../../decisions/2026-12-05-no-paid-until-proof.md)). [decision](../../decisions/2026-11-27-no-visitor-analytics.md)

### Activation
- Current: 4 brains, 0 AI tools connected, 0 tool connections, 0 files added, as of 2026-11-27. [source/adhoc/2026-11-28-growth-strategy-draft.md](../../source/adhoc/2026-11-28-growth-strategy-draft.md)
- Definition: TODO. S48 reports trials and brains active this week; what counts as an activated brain isn't decided. See [strategy Tensions (e)](../strategy.md#tensions).
- Source: production database.

### Retention
- Current: TODO (no weekly report yet).
- Definition: brains active this week, a save in the last 7 days (S48). [source/adhoc/2026-11-28-nogginit-build-plan.md](../../source/adhoc/2026-11-28-nogginit-build-plan.md)
- Source: production database, read when the owner asks (the weekly note was dropped on 2026-12-01, [decision](../../decisions/2026-12-01-no-weekly-report.md)).

### Revenue
- Current: 1 Solo trial using FOUNDING, ending 2026-12-11; 0 paying, as of 2026-11-27. [source/adhoc/2026-11-28-growth-strategy-draft.md](../../source/adhoc/2026-11-28-growth-strategy-draft.md)
- Definition: trials, paying and cancelled per week; AI cost (`runs.cost_usd`) against revenue (S48). Prices: Solo $19, Team $79, 14-day trial with a card. [source/adhoc/2026-11-28-nogginit-spec.md](../../source/adhoc/2026-11-28-nogginit-spec.md)
- Source: Stripe live for money; `runs.cost_usd` for AI cost.

### Referral
- Current: TODO. Nothing tracks referral yet.
- Definition: TODO. Claude's growth draft proposes one promotion code per channel ("needs your OK"); not accepted. [source/adhoc/2026-11-28-growth-strategy-draft.md](../../source/adhoc/2026-11-28-growth-strategy-draft.md)
- Source: TODO.

## Recent movements
<!-- Brief notes when a metric shifts materially. Links to relevant decisions or hypotheses. -->
- 2026-12-07 — still 4 sign-ins, none new since launch; 0 sign-up or trial emails sent (none due); 1 brain saved in the last 7 days; AI cost $0.03 in total. The link hasn't been shared yet. (chat, no artifact)
- 2026-12-01 — no new sign-ups in the four days after launch; AI cost $0.02 in total. Sign-up and trial emails and 67 skill pages went live. [source/adhoc/2026-12-01-coordinator-chat.md](../../source/adhoc/2026-12-01-coordinator-chat.md)
- 2026-11-27 — launched; launch-day counts above are the baseline. [decision](../../decisions/2026-11-26-launch-shape.md)
