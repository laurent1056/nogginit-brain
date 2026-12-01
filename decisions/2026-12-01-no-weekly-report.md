# Decision: No weekly First-100 report; numbers when the owner asks

## Status
decided

## Date
2026-12-01

## Context
The build plan's S48 had the coordinator write a weekly note: sign-ups, trials, paying, cancelled, active brains, AI cost against revenue, feedback and errors. Asked when it should start, the owner turned it off.

## Options considered
1. Start after the link is out (recommended).
2. Start this Monday, 7 December.
3. No report (picked).

## Decision
No weekly report. The owner asks for numbers when they want them. S48's weekly note is dropped in the build plan.

## Why
The owner chose it. With nobody signed up yet, a weekly report would mostly report zeros.

## Evidence
- Owner's answer to "When should the Monday report start?": "No report"  [source/adhoc/2026-12-01-coordinator-chat.md](../source/adhoc/2026-12-01-coordinator-chat.md)
- The build plan records it: "No report". The weekly note below is dropped  [source/adhoc/2026-12-01-phase-11-plan.md](../source/adhoc/2026-12-01-phase-11-plan.md)

## Explicitly NOT doing
- A scheduled session that reads the database and Stripe each week  [source/adhoc/2026-12-01-coordinator-chat.md](../source/adhoc/2026-12-01-coordinator-chat.md)

## What would reverse this
The owner asks for numbers twice in one month, or the first 20 trials end (first-100 H-V1 compares payers with leavers then, which needs a regular read).

## Remaining ambiguities
- Several first-100 hypothesis tests name "the weekly note" as their data source. Until this is reversed, those numbers come only when someone asks.

## Linked
- Hypotheses: [../hypotheses/first-100.md](../hypotheses/first-100.md)
- Strategy: [../knowledge/strategy.md](../knowledge/strategy.md)
- Stakeholders informed: [../stakeholders/laurent-courtines.md](../stakeholders/laurent-courtines.md)
