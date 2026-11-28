# Decision: Launch as an open link with a founding code for the first 100, a $300 AI cap, and fixes-yes / features-ask after launch

## Status
decided

## Date
2026-11-26

## Context
Before Phase 10 the owner answered a set of launch questions as cards with a recommended option. The coordinator recorded how production would be set up.

## Options considered
1. Open link plus a founding code (picked).
2. The other launch options on the cards. The sources record only the answer that was picked.

## Decision
- Anyone with the link can sign up. The FOUNDING code gives 50% off for 3 months, on Solo and Team only, and stops after 100 uses.
- AI spend is capped at $300 a month, to be raised as paying customers grow.
- After launch, bug fixes that pass review and testing go live on their own and the owner is told after. Anything new customers would notice waits for the owner's OK.
- One empty production project. Previews stay on the test database, Stripe test mode and Nango's dev environment.
- Slack is hidden. Phase 10's merge is the launch.

## Why
The owner picked the recommended option on each card. The coordinator's stated reasons: a preview never touches a real customer, and the consumer rewrite waits so what the first 100 people say can shape it.

## Evidence
- Owner answers on launch, founding code, AI cap and after-launch rule  [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)
- Founding coupon terms: 50% for 3 months, Solo and Team only, stops after 100 uses  [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)
- Owner, 2026-11-26: "Hide Slack for now."  [source/adhoc/2026-11-28-nogginit-project-claude-md.md](../source/adhoc/2026-11-28-nogginit-project-claude-md.md)
- Launch happened 2026-11-27 about 09:45 UTC with PR #27  [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)

## Explicitly NOT doing
- Slack in production  [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)
- An uptime or error service at launch; logs, runs and Stripe are read weekly instead  [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)
- The consumer front-end rewrite, an EU region and pushing brains to GitHub before the first 100 users  [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md)

## What would reverse this
- Founding code: used 100 times, when it stops by design.
- AI cap: a month's AI spend nears $300, or paying customers grow. The source gives no number for either.
- Slack: the owner reopens it. Slack only reviews a Marketplace app after 10 workspaces have used it in the last 28 days.

## Remaining ambiguities
- The cards' other options aren't recorded, so this brain can't say what was turned down.
- No paying-customer count is set for raising the AI cap.

## Linked
- Hypotheses: [../hypotheses/first-100.md](../hypotheses/first-100.md)
- Strategy: [../knowledge/strategy.md](../knowledge/strategy.md) § 1–2 quarter priorities
- Stakeholders informed: [../stakeholders/laurent-courtines.md](../stakeholders/laurent-courtines.md)
