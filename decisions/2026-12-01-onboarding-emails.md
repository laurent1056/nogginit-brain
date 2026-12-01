# Decision: Six sign-up and trial emails in the owner's name, on the app's own cron and Resend

## Status
decided

## Date
2026-12-01

## Context
Nothing emailed a new person, a stalled trial or someone who left. The owner asked for marketing that runs "as automated and hands off as possible" before sharing the link with the first 100.

## Options considered
1. All six emails (finish sign-up, welcome, add something, connect an AI, trial recap, goodbye) on the app's existing 15-minute cron and Resend (recommended, picked).
2. Only the first two (finish sign-up and welcome).
3. Wait until people sign up.
4. A dedicated lifecycle email service (not offered as a card option: it would be a new service).

## Decision
Build all six. Plain text, from "Laurent at NogginIT", replies to hello@ (which reaches the owner). Each person gets each email at most once; one link stops them all. Sign-up checks only count a confirmed address. Billing emails (trial ending, failed payment, expiring card) are Stripe's own switches, not code. Live since PR 35 (e402a64).

## Why
The emails reuse the cron and Resend the app already runs, so no new service, key or bill. Per-email stop conditions (e.g. "nothing added yet") keep them relevant without a separate tool. A founder-signed plain note invites replies, which is the feedback the first 100 are for.

## Evidence
- Owner picked "All six (Recommended)" and "You (Recommended)" for the sender  [source/adhoc/2026-12-01-coordinator-chat.md](../source/adhoc/2026-12-01-coordinator-chat.md)
- Owner approved the six as written: "Yes, they're good (Recommended)"  [source/adhoc/2026-12-01-coordinator-chat.md](../source/adhoc/2026-12-01-coordinator-chat.md)
- The plan names no new service, key, dependency or env variable, and one migration  [source/adhoc/2026-12-01-phase-11-plan.md](../source/adhoc/2026-12-01-phase-11-plan.md)
- The project rule against unplanned services: "You keep adding new things that we did not discuss."  [source/adhoc/2026-11-28-nogginit-project-claude-md.md](../source/adhoc/2026-11-28-nogginit-project-claude-md.md)
- Four days after launch nobody new had signed up, so nothing is sent until people arrive  [source/adhoc/2026-12-01-coordinator-chat.md](../source/adhoc/2026-12-01-coordinator-chat.md)

## Explicitly NOT doing
- A separate email or lifecycle service, A/B tests or a visual editor  (chat, no artifact)
- Writing our own billing emails; Stripe sends trial-ending, failed-payment and expiring-card emails once the owner switches them on  [source/adhoc/2026-12-01-phase-11-plan.md](../source/adhoc/2026-12-01-phase-11-plan.md)
- Lead scoring or a CRM before there are users to score  (chat, no artifact)

## What would reverse this
The owner wants to change the wording more than once a month without a code change, or wants to A/B test subject lines; or more than 1 in 10 people who get an email stop them. Any of these points to a dedicated email tool or fewer emails.

## Remaining ambiguities
- The footer uses the owner's own mailing address. A virtual mailbox was offered to keep it private and not taken up for now.
- Someone who cancels inside the trial still gets the later trial emails until it ends; the recap says "Unless you've already cancelled".
- The live Stop button hadn't been clicked end to end when this was written; the first real email is the check.

## Linked
- Hypotheses: [../hypotheses/first-100.md](../hypotheses/first-100.md) (H-U3, H-V2)
- Strategy: [../knowledge/strategy.md](../knowledge/strategy.md)
- Stakeholders informed: [../stakeholders/laurent-courtines.md](../stakeholders/laurent-courtines.md)
