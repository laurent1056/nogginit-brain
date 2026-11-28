# Ingestion — NogginIT GOAL

- **Source:** [source/adhoc/2026-11-28-nogginit-goal.md](../../source/adhoc/2026-11-28-nogginit-goal.md)
- **Date of artifact:** as of NogginIT `origin/main` 244e37a, retrieved 2026-11-28
- **Kind:** adhoc (the goal and operating rules for the build sessions)

## Summary
- **Observation:** Goal: phases 4–9 plus S14 ticked, QA passed, and a 17-scenario eval recorded.
- **Observation:** Intent names the audience as PMs who don't use git, "and increasingly PMs who don't use Claude Code at all (Claude chat, Claude Work, ChatGPT)".
- **Observation:** Health measures: no data crosses workspaces, no data lost, every claim tagged, cost recorded in `runs`, lean code, no git words in the product, nothing undiscussed.
- **Decision:** When goals conflict: (1) data safety and isolation, (2) Done-when on the preview, (3) lean code, (4) speed.
- **Decision:** Roles: coordinator, maker and VP on Opus 5.5, QA on Sonnet. A spend cap of $200 per phase.
- **Decision:** Phase 10's merge is the launch and is asked first. After it, fixes merge on their own and features ask.
- **Decision:** Swaps from the spec: Inngest → Vercel Cron + `after()`; Postmark + Resend → Resend; Sentry + PostHog → nothing until phase 7. The coordinator edits the spec row when a phase ships.
- **Decision:** Not doing until after the first 100 users: the consumer front-end rewrite, an EU region, pushing brains to GitHub. Also no Clerk, feature flags or job queues, and no new brand work.
- **Decision:** Checkpoints that always ask first: deleting, buying, emailing others, DNS changes, charging a real card.

## Routed to
- [knowledge/strategy.md](../../knowledge/strategy.md)
- [knowledge/users/personas.md](../../knowledge/users/personas.md)
- [knowledge/product/features/consumer-voice-rewrite.md](../../knowledge/product/features/consumer-voice-rewrite.md)
- [rules/shipping.md](../../rules/shipping.md)
