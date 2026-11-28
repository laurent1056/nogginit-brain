# Feature — Go-live check

## Meta
- Owner: Laurent Courtines
- Status: shipping
- Priority: 2 of 2 current priorities ([strategy](../../strategy.md))
- Last updated: 2026-11-28

## Problem
Each production path has to be tried once for real after launch, so the first 100 don't find the breaks. ([coordinator notes](../../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md))

## Target users
Every new customer. See [personas](../../users/personas.md).

## Success metrics
Every path below passes once on production.
- **Passed:** email sign-in; founding code plus Solo trial; a $10 top-up (refunded); the contact form.
- **Still open:** Google sign-in and cancel on a second account; hello@ forwarding; MCP; connectors; export and delete.

## Risks
See [hypotheses/go-live-check.md](../../../hypotheses/go-live-check.md).

## Dependencies
Owner steps 6, 7, 9, 11 and 14 ([coordinator notes](../../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)). Connectors depend on Nango production (step 7).

## Timeline
Started 2026-11-27, after the launch merge.

## Evidence
- [ingestion/adhoc/2026-11-28-nogginit-coordinator-notes.md](../../../ingestion/adhoc/2026-11-28-nogginit-coordinator-notes.md)
- [ingestion/adhoc/2026-11-28-nogginit-build-plan.md](../../../ingestion/adhoc/2026-11-28-nogginit-build-plan.md)

## Linked
- Hypotheses: [../../../hypotheses/go-live-check.md](../../../hypotheses/go-live-check.md)
- Decisions: [launch shape](../../../decisions/2026-11-26-launch-shape.md), [Stripe company switch](../../../decisions/2026-11-27-stripe-company-switch-after-launch.md)
- Stakeholders affected: [laurent-courtines](../../../stakeholders/laurent-courtines.md)

## Open questions
- Phase 10's done-when boxes are unticked in the build plan, even though the launch happened. See [strategy § Tensions](../../strategy.md#tensions).

## Follow-up after launch
A failure found here is a fix, and fixes ship on their own after review and testing ([launch shape](../../../decisions/2026-11-26-launch-shape.md)).
