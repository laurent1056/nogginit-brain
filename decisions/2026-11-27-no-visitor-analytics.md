# Decision: No visitor analytics for now

## Status
decided

## Date
2026-11-27

## Context
Phase 10 asked whether to add visitor counts to getnogginit.com before launch.

## Options considered
1. "Not now" (recommended, picked).
2. Add visitor counts.

## Decision
No analytics. The code adds no analytics package. Product numbers come from the production database, the runs table and Stripe, read weekly.

## Why
The owner took the recommended option. The plan was to keep launch simple, with no extra services.

## Evidence
- Owner, question 5, 2026-11-27: "Not now (Recommended)"; Phase 10 has no analytics  [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)
- Coordinator recorded the same answer at about 05:50 UTC  [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)

## Explicitly NOT doing
- Visitor counts or an analytics package at launch  [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)

## What would reverse this
The owner decides to measure where sign-ups come from: for example, before a paid test or a Product Hunt launch, where acquisition cost can't be worked out without visitor counts.

## Remaining ambiguities
- Without visitor counts, the share of visitors who sign up can't be measured. Sign-ups by founding code are still visible in Stripe.

## Linked
- Hypotheses: [../hypotheses/first-100.md](../hypotheses/first-100.md)
- Strategy: [../knowledge/strategy.md](../knowledge/strategy.md) § Tensions
- Stakeholders informed: [../stakeholders/laurent-courtines.md](../stakeholders/laurent-courtines.md)
