# Ingestion — NogginIT BUILD-PLAN (Phase 10 focus)

- **Source:** [source/adhoc/2026-11-28-nogginit-build-plan.md](../../source/adhoc/2026-11-28-nogginit-build-plan.md)
- **Date of artifact:** as of NogginIT `origin/main` 244e37a, retrieved 2026-11-28
- **Kind:** adhoc (build plan: one row per session, phases with "Done when" lists)

## Summary
- **Observation:** Phase 10's outcome: NogginIT runs at getnogginit.com on its own production database, with live Stripe and mail from its own domain.
- **Decision (owner, 2026-11-26):** Launch as "Open link + founding code". Hosting "Pro + fresh database". Company Cup of Joe Solutions LLC (Delaware).
- **Decision (owner, 2026-11-26):** Founding code "50% off 3 months (Recommended)", usable by the first 100 people.
- **Decision (owner, 2026-11-26):** AI cap "$300 a month (Recommended)", to rise as paying customers grow.
- **Decision (owner, 2026-11-26):** After launch "Fixes yes, features ask (Recommended)". Reviewed and tested bug fixes go live on their own; anything new customers would notice waits for the owner's OK.
- **Decision (owner, 2026-11-27):** Visitor counts "Not now (Recommended)". Phase 10 has no analytics.
- **Decision (owner, 2026-11-27):** Undo "Keep the file and say so"; tabs across a deploy "Skip it"; Filey wording "Keep it".
- **Decision (coordinator, 2026-11-26):** One empty production project; previews stay on test; Slack hidden ("Hide Slack for now"); no analytics, uptime or error service; migrations go to test first; Phase 10's merge is the launch; the consumer front-end rewrite waits until after the first 100 users.
- **Observation:** 10.5 First 100 (S48) defines a weekly note of 10 lines at most: sign-ups, trials, paying, cancelled; brains active this week (a save in the last 7 days); AI cost (`runs.cost_usd`) against revenue; feedback and errors; bug rows opened. Feature requests go on the ideas line and nothing is built unless the owner picks it. The row stays open until 100 sign-ups or the owner closes it.
- **Observation:** At this snapshot only the first 10 boxes of Phase 10's "Done when" are ticked. Production Supabase, the Vercel split, Stripe live, Resend, Nango prod, domain and Google setup, the launch merge, the 10.4 check, the Calendar submission and the first S48 report are unticked.
- **Observation:** Risks accepted for launch include Storage outside backups, the supabase.co name on Google's sign-in, Calendar unverified (stops at 100 users), no sales tax, inbound email trusting From, PERMISSIONS Gaps 2, 4 and 6, runaway AI cost, and Haiku passing 4 of 17 eval scenarios (changing `MODEL` is the owner's call).
- **Observation:** Running costs of about $55 a month for Vercel and Supabase (owner yes 2026-11-26).

## Routed to
- [knowledge/strategy.md](../../knowledge/strategy.md)
- [knowledge/product/roadmap.md](../../knowledge/product/roadmap.md)
- [knowledge/product/metrics.md](../../knowledge/product/metrics.md)
- [knowledge/product/features/first-100.md](../../knowledge/product/features/first-100.md)
- [knowledge/product/features/go-live-check.md](../../knowledge/product/features/go-live-check.md)
- [decisions/2026-11-26-launch-shape.md](../../decisions/2026-11-26-launch-shape.md)
- [decisions/2026-11-27-no-visitor-analytics.md](../../decisions/2026-11-27-no-visitor-analytics.md)
