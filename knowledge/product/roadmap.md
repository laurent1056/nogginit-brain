# Roadmap

> What's next, what's parked, what's killed. Status snapshot — full feature detail lives in [features/](./features/).

## Now
<!-- Active features currently being built or measured. Link to features/<slug>.md. -->
- [first-100](./features/first-100.md) — measuring. The owner shares the link and FOUNDING; the coordinator writes a weekly report. [source/adhoc/2026-11-28-nogginit-build-plan.md](../../source/adhoc/2026-11-28-nogginit-build-plan.md)
- [go-live-check](./features/go-live-check.md) — shipping. The owner's click-through on https://getnogginit.com; six paths still open. [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)

## Next
<!-- Scoped but not started. Big bets being framed. -->
- [consumer-voice-rewrite](./features/consumer-voice-rewrite.md) — scoping. Waits until after the first 100 users, so what they say shapes it. [source/adhoc/2026-11-28-nogginit-goal.md](../../source/adhoc/2026-11-28-nogginit-goal.md)

## Later
<!-- Acknowledged but deferred. Why deferred matters. -->
- An EU region — after the first 100 users (GOAL §7). [source/adhoc/2026-11-28-nogginit-goal.md](../../source/adhoc/2026-11-28-nogginit-goal.md)
- Pushing to the user's GitHub from the product — after the first 100 users (GOAL §7). [source/adhoc/2026-11-28-nogginit-goal.md](../../source/adhoc/2026-11-28-nogginit-goal.md)
- Sales tax — "Accepted for launch. The owner checks with an accountant before revenue grows; Stripe Tax is the likely fix." [source/adhoc/2026-11-28-nogginit-build-plan.md](../../source/adhoc/2026-11-28-nogginit-build-plan.md)
- Switch the Stripe account to Cup of Joe Solutions LLC — after launch, no date. [decision](../../decisions/2026-11-27-stripe-company-switch-after-launch.md)
- Jira sharing (Atlassian distribution) — after launch. [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)
- Resend Pro — when the link is shared widely (owner asked to be reminded). [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)

## Parked
<!-- Started, paused. What would unpark? -->
- Slack — built (S30), hidden before launch: "Hide Slack for now." Unparks when the owner reopens it; Slack reviews a Marketplace app only after 10 workspaces have used it in the last 28 days. [decision](../../decisions/2026-11-26-launch-shape.md) · [source/adhoc/2026-11-28-nogginit-project-claude-md.md](../../source/adhoc/2026-11-28-nogginit-project-claude-md.md)

## Killed
<!-- Dropped. Why — link to the decision record. -->
- Clerk for sign-in and billing — Supabase Auth and Stripe used directly. [decision](../../decisions/2026-11-21-supabase-auth-stripe-direct.md)

## Shipped since launch (2026-11-27)
- PR #27 the launch merge; #28 Checkout with managed payments off; #29 Manage billing only once there's a plan, plus "Delete your brain"; #30 word addresses; #31 Sign out; #32 Filey moments (origin/main at 244e37a). [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)

## TODO
<!-- PM-fillable. Populate from interview Batch C. -->
- Anything the owner has decided to drop that isn't recorded yet (Killed holds only Clerk).
