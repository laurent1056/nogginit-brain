# Data rules

> Source-of-truth per metric, naming conventions, what counts as evidence.

## Source of truth per metric
<!-- For each tracked metric: where the canonical value lives. Two systems disagreeing is a signal, not a margin of error. -->
From build plan §10.5 (S48): "The SQL lives in the note; Stripe gives the money numbers." [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)

| Metric | Source of truth |
| --- | --- |
| Sign-ups, brains, brains active this week (a save in the last 7 days) | Production database (Supabase) |
| Trials, paying, cancelled, revenue | Stripe |
| AI cost | `runs.cost_usd` in the production database |
| Errors | `runs` errors and Vercel's error logs |
| Feedback | Contact-form mail in the owner's inbox |

No visitor analytics by decision: [2026-11-27 no visitor analytics](../decisions/2026-11-27-no-visitor-analytics.md).

## Naming conventions
<!-- Event names, property names, segment definitions. Consistency over cleverness. -->
**Active brain** means a save in the last 7 days (S48). The growth draft's "weekly active brains" uses a different test; see [strategy § Tensions](../knowledge/strategy.md#tensions) (e).

## Evidence quality

What counts as evidence, by tier:

1. **Direct customer evidence** — quotes, interviews, support tickets, recorded behavior.
2. **Product analytics** — instrumented events, cohort behavior, funnel metrics.
3. **Stakeholder opinions** — internal but informed.
4. **Market / competitor signals** — directional, not definitive.
5. **Internal speculation** — lowest weight. Label as assumption.

## TODO
PM-fillable. Whether the test accounts are left out of the counts, and how.
