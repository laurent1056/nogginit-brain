# Feature — First 100

## Meta
- Owner: Laurent Courtines
- Status: measuring
- Priority: 1 of 2 current priorities ([strategy](../../strategy.md))
- Last updated: 2026-12-05

## Problem
NogginIT launched on 2026-11-27 with no customers. The plan's next step is for the owner to share the link and the founding code with their first 100 people, then read weekly numbers and feedback. ([build plan](../../../source/adhoc/2026-11-28-nogginit-build-plan.md), phase 10.5)

## Target users
- PMs who don't use git, and more and more PMs who don't use Claude Code at all. See [personas](../../users/personas.md).
- The first 100 are people the owner knows, reached through the link and the FOUNDING code.

## Success metrics
- **Dropped 2026-12-01 ([decision](../../../decisions/2026-12-01-no-weekly-report.md)), numbers now come when the owner asks.** The plan's weekly First-100 note was to report sign-ups, trials, paying and cancelled; brains active this week; AI cost against revenue; feedback and errors; bugs as plan rows. Definitions in [metrics](../metrics.md).
- **Proposal (Claude's growth draft, not accepted):** by 28 Feb 2027 all 100 founding codes are used, at least half of those people pay after their trial, and they are active in a normal week. ([growth draft](../../../source/adhoc/2026-11-28-growth-strategy-draft.md))

## Risks
Full list in [hypotheses/first-100.md](../../../hypotheses/first-100.md). In short: whether people get a useful give-back inside the 14-day trial; whether setup help is needed; the $300 AI cap if many trials start in one month; founding prices barely covering AI.

## Live since 2026-12-01
- Six sign-up and trial emails in the owner's name, sent by the app's cron ([decision](../../../decisions/2026-12-01-onboarding-emails.md)).
- 67 public skill pages for search, and a launch kit of posts and a Product Hunt kit for the owner ([decision](../../../decisions/2026-12-01-first-users-channels.md)).

## Dependencies
- Owner, before sharing widely: switch on Stripe's trial-ending, failed-payment and expiring-card emails (live mode); move Resend to Pro; then post the launch kit. ([ingestion](../../../ingestion/adhoc/2026-12-01-coordinator-chat.md))
- Owner steps still open: 6 (Anthropic production key with the $300 cap), 7 (Nango production), 9 (Google Cloud), 11 (Resend limits), 14 (Calendar verification, with the Google logo). ([coordinator notes](../../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md))
- The [go-live check](./go-live-check.md) finishing.

## Timeline
- 2026-11-27: launch, FOUNDING live.
- Growth draft window (proposal): 30 Nov 2026 – 28 Feb 2027.
- 2026-12-01: no new sign-ups since launch; sign-up and trial emails and skill pages go live (PR 35).

## Evidence
- [ingestion/adhoc/2026-11-28-nogginit-build-plan.md](../../../ingestion/adhoc/2026-11-28-nogginit-build-plan.md)
- [ingestion/adhoc/2026-11-28-growth-strategy-draft.md](../../../ingestion/adhoc/2026-11-28-growth-strategy-draft.md)
- [ingestion/adhoc/2026-11-28-nogginit-coordinator-notes.md](../../../ingestion/adhoc/2026-11-28-nogginit-coordinator-notes.md)
- [ingestion/adhoc/2026-12-01-phase-11-plan.md](../../../ingestion/adhoc/2026-12-01-phase-11-plan.md)
- [ingestion/adhoc/2026-12-01-coordinator-chat.md](../../../ingestion/adhoc/2026-12-01-coordinator-chat.md)

## Linked
- Hypotheses: [../../../hypotheses/first-100.md](../../../hypotheses/first-100.md)
- Decisions: [onboarding emails](../../../decisions/2026-12-01-onboarding-emails.md), [first-user channels](../../../decisions/2026-12-01-first-users-channels.md), [no weekly report](../../../decisions/2026-12-01-no-weekly-report.md), [launch shape](../../../decisions/2026-11-26-launch-shape.md), [no visitor analytics](../../../decisions/2026-11-27-no-visitor-analytics.md), [Haiku for the app](../../../decisions/2026-11-23-haiku-for-the-app.md)
- Stakeholders affected: [laurent-courtines](../../../stakeholders/laurent-courtines.md)

## Open questions
- The marketing machine plan (AI-run, Filey as an openly-AI marketer, $600 paid test) waits for the owner's review and seven decisions. [ingestion](../../../ingestion/adhoc/2026-12-05-marketing-machine-plan.md) · [pending decision](../../../decisions/2026-12-04-marketing-machine.md)
- Which of the growth draft's proposals does the owner accept? The draft's first ask, "first-100 outreach or referral program?", is unanswered.
- What counts as "active": a save in the last 7 days (build plan) or something in **and** something out (growth draft)? See [strategy § Tensions](../../strategy.md#tensions).

## Follow-up after launch
- Ask for numbers when needed (no weekly note since 2026-12-01).
- After 20 trials end, compare what payers did in week 1 with what leavers did (growth draft proposal).
