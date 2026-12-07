# Strategy

> The north star. Loaded at the start of any prioritization, planning, or review task. Updated only deliberately — drift is surfaced, not silently absorbed.

## North-star metric
- **Decision** — brains active this week: a brain with a save in the last 7 days, read from the production database when the owner asks (the weekly report was dropped on 2026-12-01, [decision](../decisions/2026-12-01-no-weekly-report.md)). [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md) (§10.5)
- **Current value** — 1 brain with a save in the last 7 days, the owner's own, as of 2026-12-07. Values live in [metrics](./product/metrics.md).
- **Proposal, not accepted** — Claude's growth draft suggests "weekly active brains": something new went in **and** something useful came back out. [source/adhoc/2026-11-28-growth-strategy-draft.md](../source/adhoc/2026-11-28-growth-strategy-draft.md). The two definitions differ; see Tensions (e).

## 1–2 quarter priorities
1. **First 100 users** — what: the owner shares the link and the FOUNDING code with their first 100 people; weekly numbers and feedback; bugs become rows. Why now: launched 2026-11-27, 0 paying customers so far. Success: 100 sign-ups (the row closes at 100 or when the owner closes it). [first-100](./product/features/first-100.md) · [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)
2. **Finish the go-live check** — what: the owner's click-through on https://getnogginit.com. Why now: Google sign-in, cancel on a second account, hello@, MCP, connectors and export/delete are still open. Success: every 10.4 item passed on production. [go-live-check](./product/features/go-live-check.md) · [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)
3. **Close the open owner steps** — what: 6 (Anthropic production key, $300 cap), 7 (Nango production), 9 (Google Cloud production callback, origin, publish), 11 (Resend limits) and 14 (Calendar verification, with the Google logo). Why now: connectors and the AI cap on production depend on them. Success: each step ticked with its date. [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../source/adhoc/2026-11-28-nogginit-coordinator-notes.md) · [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md) (owner step 14). Step 14's wording confirmed by the owner, 2026-11-28.

## Explicit non-goals
<!-- From GOAL.md §7 "What we are NOT doing". -->
- **Until after the first 100 users:** the consumer front-end rewrite, an EU region, pushing to the user's GitHub from the product. [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md)
- **Engineering:** no Clerk; no deploy scripts, shell helpers or generators; no feature flags, config systems, plugin layers, retry frameworks, caches or job queues beyond Vercel Cron and `after()`. [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md)
- **Brand:** no new brand work. [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md)
- **No visitor analytics, uptime or error service for now** (owner: "Not now"), except a source tag on our own links, saved at sign-up, with no visitor tracking or cookies (owner, 2026-12-05). [decision](../decisions/2026-11-27-no-visitor-analytics.md) · [exception](../decisions/2026-12-05-signup-source-tag.md)
- **Slack stays hidden.** [decision](../decisions/2026-11-26-launch-shape.md)
- **Features wait for the owner's pick;** fixes go ahead. [decision](../decisions/2026-11-26-launch-shape.md)

## Bets vs. commitments
- **Bets** (testing): see [`hypotheses/`](../hypotheses/)
- **Commitments** (decided): see [`decisions/`](../decisions/)

## Last reviewed
2026-11-28 (brain set up from the NogginIT repo's docs at origin/main 244e37a).

## Tensions
<!-- Maintenance and ingestion append here when signals conflict with the strategy. Tensions are not rejections — new bets, features, opportunities, and user needs can inform strategy just as strategy informs them. Each entry: signal, what it tensions, possible resolutions (update strategy / reject signal / hold as open tension). PM resolves deliberately. -->

### (a) Launched, but 11 of Phase 10's Done-when boxes are unticked — open, 2026-11-28
- **Signal (Observation):** the coordinator notes record "LAUNCHED 2026-11-27 ~09:45 UTC" (PR #27). [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)
- **What it tensions:** the 11 production and launch boxes in Phase 10's Done-when are still `[ ]`, including "The owner said yes to the launch merge" and "The owner shared the link, and the first weekly report is in `docs/work/S48.md`" (BUILD-PLAN lines 928–938). [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)
- **Possible resolutions:** tick the boxes that are done, with dates, in the NogginIT repo / reject the signal (launch isn't "done" until the go-live check passes) / hold as open until the go-live check finishes.

### (b) SPEC's stack is older than GOAL's — open, 2026-11-28
- **Signal (Observation):** SPEC still names Inngest (lines 129, 167), Postmark inbound plus Resend (line 133), and Sentry plus PostHog (line 135). [source/adhoc/2026-11-28-nogginit-spec.md](../source/adhoc/2026-11-28-nogginit-spec.md)
- **What it tensions:** GOAL replaced these with Vercel Cron and `after()`, Resend only, and no analytics or error service. [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md) · [decision](../decisions/2026-11-27-no-visitor-analytics.md)
- **Possible resolutions:** update SPEC to match what shipped / leave SPEC as the original plan and treat GOAL as the source / hold.

### (c) Trial with or without a card — open, 2026-11-28
- **Signal (Observation):** SPEC line 92: "Trial starts (card collected at Stripe Checkout, or no card; see open question 3)". [source/adhoc/2026-11-28-nogginit-spec.md](../source/adhoc/2026-11-28-nogginit-spec.md)
- **What it tensions:** SPEC lines 37 and 150 and the launched product use a 14-day trial with a card required. Item 3 of SPEC §9 "Still open" is now about the domain, not the card.
- **Possible resolutions:** fix SPEC line 92 to "card required" / reopen no-card trials as a bet / hold.

### (d) Growth draft ideas vs. "features ask" — open, 2026-11-28
- **Signal (Proposal, Claude's draft):** a viral loop through shared outputs (priority 4, "after the first 100"; "a new feature, and it needs privacy care") and an "invite your team" nudge (marked "needs your OK"). [source/adhoc/2026-11-28-growth-strategy-draft.md](../source/adhoc/2026-11-28-growth-strategy-draft.md)
- **What it tensions:** the launch rule that features wait for the owner's pick, and GOAL §7's narrow scope before 100 users. GOAL names neither idea. [decision](../decisions/2026-11-26-launch-shape.md) · [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md)
- **Possible resolutions:** the owner picks one as a feature / reject both until after 100 users / hold as open bets in [first-100 hypotheses](../hypotheses/first-100.md).

### (e) Two definitions of an active brain — open, 2026-11-28
- **Signal (Proposal, Claude's draft):** "weekly active brains" means something went in **and** something useful came out. [source/adhoc/2026-11-28-growth-strategy-draft.md](../source/adhoc/2026-11-28-growth-strategy-draft.md)
- **What it tensions:** S48's decided count, "a save in the last 7 days". [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)
- **Possible resolutions:** keep S48's count (simpler, already in the plan) / switch to the draft's in-and-out count / report both for a few weeks.
