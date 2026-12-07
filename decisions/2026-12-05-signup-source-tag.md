# Decision: Record which of our own links brought each sign-up, with no visitor tracking

## Status
decided

## Date
2026-12-05

## Context
To know whether the free posting works, and so whether ads can start, NogginIT has to tell which post or channel brought each trial. The 2026-11-27 decision ruled out visitor analytics.

## Options considered
1. Tag our own links and save the tag at sign-up; no visitor tracking or cookies (recommended, picked).
2. Totals only: keep "no visitor analytics" exactly as decided and see only total sign-ups a week.

## Decision
Every link the marketing machine posts carries a short source tag. When someone signs up, NogginIT saves that tag with the account. Nothing tracks visitors who don't sign up, and no cookie or analytics service is added. This narrows, and doesn't replace, [no visitor analytics](./2026-11-27-no-visitor-analytics.md), which still holds.

## Why
Without it, the proof that unlocks ads (20 trials from free posts in 30 days) can't be counted, and no channel can be judged against another.

## Evidence
- Owner picked "Yes, tag our links (Recommended)"  [source/adhoc/2026-12-05-coordinator-chat.md](../source/adhoc/2026-12-05-coordinator-chat.md)
- The [no-analytics decision](./2026-11-27-no-visitor-analytics.md) names "before a paid test or a Product Hunt launch" as the time to reconsider measuring where sign-ups come from  (chat, no artifact)
- The proof counts trials from free posts, which needs a source per sign-up  [source/adhoc/2026-12-05-coordinator-chat.md](../source/adhoc/2026-12-05-coordinator-chat.md)

## Explicitly NOT doing
- Visitor analytics, an analytics package, tracking cookies or ad pixels  [source/adhoc/2026-12-05-coordinator-chat.md](../source/adhoc/2026-12-05-coordinator-chat.md)

## What would reverse this
Real users object to the tag, or the tags turn out not to tell channels apart (for example, most sign-ups arrive untagged through word of mouth).

## Remaining ambiguities
- Live since 2026-12-07 (app PR #36; the `signup_sources` table on production). The owner checked it on the preview first: an email sign-up and a Google sign-up each saved their tag, and a failed sign-in kept it  (stakeholder-verbal, Laurent Courtines, 2026-12-07)
- Count a tagged trial only once the person confirmed their email or started a plan; Supabase creates the account when the sign-in link is requested, so raw tag rows overcount  (chat, no artifact)
- The launch kit's six posts carry their own tags: `linkedin-launch`, `personal-note`, `reddit-pm`, `indiehackers`, `slack-pm`, `producthunt`  (chat, no artifact)
- `knowledge/strategy.md` names this exception under its non-goals (owner's OK, 2026-12-05).

## Linked
- Hypotheses: [../hypotheses/first-100.md](../hypotheses/first-100.md)
- Strategy: [../knowledge/strategy.md](../knowledge/strategy.md)
- Stakeholders informed: [../stakeholders/laurent-courtines.md](../stakeholders/laurent-courtines.md)
- Narrows: [2026-11-27-no-visitor-analytics.md](./2026-11-27-no-visitor-analytics.md)
