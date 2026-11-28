# Decision: Sign-in runs on Supabase Auth and billing on Stripe directly, not Clerk

## Status
decided

## Date
2026-11-21

## Context
NogginIT needed sign-in (Google and magic link) and billing with card-required trials and one-time AI top-ups. Clerk with Clerk Billing was the other option on the table.

## Options considered
1. Supabase Auth plus Stripe used directly.
2. Clerk plus Clerk Billing.

## Decision
Supabase Auth (Google and magic link) with Stripe used directly.

## Why
The spec gives the reasons: Stripe directly supports card-required trials and one-time credit top-ups, Supabase row security works as it is, and users stay in NogginIT's own database.

## Evidence
- Spec row records the choice and its reasons, dated 2026-11-21  [source/adhoc/2026-11-28-nogginit-spec.md](../source/adhoc/2026-11-28-nogginit-spec.md)
- The build goal lists no Clerk among the things not to add  [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md)

## Explicitly NOT doing
- Clerk or Clerk Billing  [source/adhoc/2026-11-28-nogginit-spec.md](../source/adhoc/2026-11-28-nogginit-spec.md)

## What would reverse this
The spec's own trigger: team brains move earlier in the plan than now. Seen as a team-brain row being pulled ahead of the first-100 work.

## Remaining ambiguities
- The spec doesn't say why team brains moving earlier would favour Clerk. Probably its organisation features; that is an inference, not something the spec states.

## Linked
- Hypotheses: none yet
- Strategy: [../knowledge/strategy.md](../knowledge/strategy.md) § Bets vs. commitments
- Stakeholders informed: [../stakeholders/laurent-courtines.md](../stakeholders/laurent-courtines.md)
