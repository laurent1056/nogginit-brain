# Decision: Launch on the individual Stripe account and switch it to the company after launch

## Status
decided

## Date
2026-11-27

## Context
The live Stripe account for NogginIT was set up as an individual, not as the company. Fixing it before launch would have delayed the launch.

## Options considered
1. "Fix it after launch (Recommended)" (picked).
2. Fix it before launch.

## Decision
Launch as it is. After launch, switch the account to the company, Cup of Joe Solutions LLC. The coordinator reminds the owner.

## Why
The owner took the recommended option, in keeping with "keep everything simple and ship."

## Evidence
- Owner, 2026-11-27: "Fix it after launch (Recommended)"  [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)
- Phase 10's done-when names Stripe live as Cup of Joe Solutions LLC; that box is unticked at this snapshot  [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)

## Explicitly NOT doing
- Holding the launch for the company switch  [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)

## What would reverse this
Nothing reverses it. It ends when the account shows the company as its business type. Stripe asking for the business details before payouts would make it urgent.

## Remaining ambiguities
- No date is set for the switch.
- Whether the switch affects existing customers or payouts isn't in the sources.

## Linked
- Hypotheses: none yet
- Strategy: [../knowledge/strategy.md](../knowledge/strategy.md) § 1–2 quarter priorities
- Stakeholders informed: [../stakeholders/laurent-courtines.md](../stakeholders/laurent-courtines.md)
