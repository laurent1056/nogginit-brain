- Source: NogginIT repo `docs/work/coordinator.md` at origin/main 244e37a
- Retrieved-at: 2026-11-28
- Ingestion: [ingestion/adhoc/2026-11-28-nogginit-coordinator-notes.md](../../ingestion/adhoc/2026-11-28-nogginit-coordinator-notes.md)

---

~~~~~~markdown
# Coordinator handover (cloud session session_01Ur1CJtFLiUqGVZYr1sXHMo; true as of 2026-11-27 09:50 UTC)

**Objective.** Owner, 2026-11-26: "Coordinate all the open sessions and move it forward… towards final launch." Owner, 2026-11-27, said twice: "keep everything simple and ship. I want the getnogginit.com domain to have the latest as soon as we can. Please continue shipping working software." and "Focus on shipping working software and getting us to production at getnogginit.com". The owner answers only in the coordinator chat, as cards with options and a recommendation.

**Shipped today (each passed CI `check`, merged with the GitHub MCP, then the new build was confirmed on nogginit.vercel.app)**
- PR #23 → 58e6ee2: the independent review's release (review branch at 9491e18) plus PR #22 docs. Migration 20260124 was applied to the live db first, through the Supabase connector's `execute_sql` (begin; file; insert schema_migrations; commit). Result: 4 forwarding addresses, 4 distinct tokens, `inbound_token` dropped.
- PR #24 → cea0dbb: small-bugs (resting brains, /join noindex). Migration 20260125 applied first, so the live db is at 20260125. Live build dpl_27Z2uW9XenjKUEgXFUtq2pwTLWvS serves the /join noindex.
- PR #25 → f809c44: filey-quality d65eb00 (one paragraph in TOOL_NOTES; 218/228 on the 9 failed scenarios, $17.58 of $20). Owner, ~06:00 UTC: "Keep it (Recommended)", so there's no 17-scenario rerun.
- PR #26 → ca65770: review round 015's fix 3a3ebbe (Try again on an already-retried item). Round 016 found nothing blocking, so the review series is finished. Live build dpl_2QX9SewcxmAPM81GyUgZP5Q5TSSv.

**Left to do, in order**
1. Plan session `session_01Ur1CJuZnzso5Spqd4JVFu6` was told at ~05:45 UTC that the release is on main. It runs phase 10: S43 and S44 side by side. Read its turn text for owner questions.
2. Owner answers 2026-11-27 ~05:50 UTC: Q5 visitor counts "Not now (Recommended)" (no analytics; plan session told). Owner step 4 "Yes, send me the steps (Recommended)": they're creating `nogginit-prod` in Vercel (Storage → Create Database → Supabase, East US, Pro, not connected to a project). When they say "created", start S45's database items, then hand over owner steps 5–15 in the plan's order, one at a time.
3. Docs-only pass: where PR #23's docs conflicted, main's wording was kept. Port the review's factual edits from 56eb05d..9491e18 (e.g. AUTOMATION "the member who", VARIABLES `lib/switched.ts`/`lib/page-html.ts`), and shift line refs for files the review changed (team.test.ts +16 after line 194). TESTS.md doesn't list the review's new tests yet.
4. Owner answers ~06:00 UTC, sent to the plan session: undo keeps original files and its confirmation says so (copy only, in S43's voice check). Tabs across a deploy: skip, with no Skew Protection.
5. After launch: the owner deletes the Supabase token `nogginit-release` (Default cloud environment).

**S45 progress (production setup), 2026-11-27**
- `nogginit-prod` = Supabase ref gzsvltvoaflumfnvfuij (us-east-1), created by the owner in Vercel and not connected to any project yet. The org went to Pro. `supabase-celeste-planet` belongs to Skoolit: keep it (owner).
- This session's environment now holds owner-pasted tokens for api.supabase.com and api.resend.com (proxy-injected). Use them with `curl -H 'Authorization: Bearer proxy-injected'`.
- Done: all 24 migrations applied in one transaction, with no seed. Schema fingerprint (columns, policies, functions, triggers, buckets) is identical to test. Daily backups are on. Security Advisor: no errors; warnings are ai_use with RLS but no policy (by design), 6 functions with a mutable search_path, and 5 SECURITY DEFINER functions callable via RPC (the same as on test). Auth: site URL https://getnogginit.com, allow-list https://getnogginit.com/**, confirm email on, OAuth server + dynamic registration at /oauth/consent, Google on with the test project's client (owner step 9 still adds the prod callback https://gzsvltvoaflumfnvfuij.supabase.co/auth/v1/callback and the getnogginit.com origin in Google Cloud). SMTP is Resend (key `nogginit-supabase-smtp`, sending only, getnogginit.com) from `NogginIT <hello@getnogginit.com>`, with rate_limit_email_sent 30 (Supabase's documented custom-SMTP default).
- Resend: the inbound webhook already points at https://nogginit.vercel.app/api/email/inbound (the production alias); kept as is.
- Vercel MCP has team access (owner approved). Production env: STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET, RESEND_*, CONTACT_EMAIL, CRON_SECRET, NANGO_SECRET_KEY and ANTHROPIC_API_KEY each have their own Production entry. The Supabase vars come from the test store store_JU9Vtfi4FaYiREri for preview+production.
- Stripe live is a new account, NogginIT acct_1UgKOtGyp2aNKazB (charges and payouts on). Do NOT use the owner's Platonic Ideal account acct_1UHepES3voFgEdiU. The Stripe MCP connector reaches only the sandbox acct_1UfYfuS0mCXvbRso; live calls go through curl to api.stripe.com with the owner-pasted NogginIT live key (proxy-injected). Created: prices solo_monthly 1900 / team_monthly 7900 / topup 1000 (one-time); coupon UwsdeJ2I "Founding member" (50%, 3 months, Solo+Team) with code FOUNDING (max 100); default portal bpc_1UgKgKGyp2aNKazBOPux2fUl (card, invoices, cancel immediately); webhook we_1UgKgKGyp2aNKazBzqUdFJ6u to https://getnogginit.com/api/stripe/webhook (4 events). Vercel Production STRIPE_WEBHOOK_SECRET = that endpoint's secret. The owner pastes the live key into Production STRIPE_SECRET_KEY (no redeploy).
- Owner, 2026-11-27: the Stripe account is an individual (Laurent Courtines, "Cup of Joe LLC", no EIN). "Fix it after launch (Recommended)": remind them after launch to switch it to Company / LLC "Cup of Joe Solutions LLC" with the EIN.
- No merge to main before the launch merge (staged Production env takes effect at the next deploy). The plan session agreed; phase-10 is at c02b38a.
- 2026-11-27 ~09:45 UTC: the owner saved the live STRIPE_SECRET_KEY (Production) and a Redeploy followed (dpl_BxG3PfQrueKYEyZPQXPkLKpuDW1w = live Stripe on the test db). Rolled back to dpl_2QX9SewcxmAPM81GyUgZP5Q5TSSv within ~10 minutes; live Stripe had 0 customers, checkouts or subscriptions. After an instant rollback Vercel stops auto-promoting production builds: on launch day, promote the launch build with request_promote (or undo the rollback) and check that the dpl on nogginit.vercel.app changes.
- Owner steps still open: 6 (Anthropic prod key, $300 cap), 7 (Nango prod), 9 (Google Cloud: prod callback, origin, publish), 11 (Resend limits). Launch day: connect nogginit-prod to Production only and the test DB to Preview/Development, check NEXT_PUBLIC_SUPABASE_URL/ANON_KEY and SUPABASE_SERVICE_ROLE_KEY per environment, then the launch merge with the owner's yes, then owner step 12 (Resend root receiving + MX).

**LAUNCHED 2026-11-27 ~09:45 UTC**
- PR #27 (phase-10 c02b38a) merged as 35776328 and promoted by hand (auto-promote was off after the rollback). Live build dpl_6Xn2b4FzFBs5FgggdkJAXKYKRk3s. The browser bundle points at gzsvltvoaflumfnvfuij (nogginit-prod).
- Vercel storage: test DB → Preview only (Sensitive on; Development left off, since ticking it turns Sensitive off); nogginit-prod → Production only, no prefix. Owner did it 2026-11-27.
- Owner step 12 done: Resend receiving on for getnogginit.com (by API) plus Namecheap MX @ → receive.forge.rmta.net 10; Resend verified at 09:47 UTC.
- Owner answers: keep one Nango environment; upgrade Resend to Pro when sharing the link widely (remind them); Jira sharing (Atlassian distribution) after launch; Google logo with step 14 (file sent); Stripe account switch to the LLC after launch.
- Open: the owner's go-live click-through (S47 items 1–9, 11b: Google and email sign-in, trial + FOUNDING, $10 top-up then the coordinator refunds it via the API, cancel, second account isolation, hello@ forward, MCP, connectors, export/delete). The plan session writes S47.md from the owner's results.

**After launch, 2026-11-27 (10:20 UTC)**
- PR #28 (c52e8c2): Checkout passes managed_payments enabled false (the live account had Managed Payments on by default). PR #29 (281c558): Manage billing only once there's a plan; "Delete your brain".
- Production RESEND_INBOUND_DOMAIN was still the test resend.app domain. It's now in.getnogginit.com, redeployed as dpl_CtfvauiC6G91qWNjgS9wWLvKA4dn (create_deployment from main 281c558, target production).
- Go-live results so far: email sign-in link pass; FOUNDING + Solo trial pass (sub_1UgM5RGyp2aNKazB5kEW6db6, trial to 2026-12-11, webhooks delivered); $10 top-up pass, refunded pyr_1UgMD8Gyp2aNKazBuAHjcQCt; contact form → the owner's personal inbox (CONTACT_EMAIL). Open: Google sign-in plus cancel on a second account; email to hello@; MCP, connectors, export/delete; console on /app.
- In progress with the plan session: word-style forwarding tokens (owner: "Just some words strung together?"). It needs a migration that I apply to test, then prod, before the merge.

- Owner's go-live checklist: https://claude.ai/artifact/SmjJgXX2BFky8JTzd4QwcQ (the page saves itself; Works/Problem marks and notes are in its <script id="state"> JSON; read it with Artifact action read). Sign out and word-style addresses are in progress with the plan session. Owner sign-in: email + google identities linked on prod.

- Filey animation prototype for the owner (not in the app): https://claude.ai/artifact/MBuH3Wkhop4oBWHF8K5QLj. Nine moments, each played only by a small ▶; reduced motion turns each into a blink; no new library. Owner request 2026-11-27: "Not automatically, but subtly, and fun moments, and with a little play button". Owner, 2026-11-27: "I love these they are great… the first time the image loads, it should play - just once. And then the small play arrow." Decided: once per screen per tab session (sessionStorage), no autoplay for reduced motion. Prototype v2 autoplays. Queued with the plan session after Sign out and word tokens; show the owner the preview before merging.

- 2026-11-27 ~18:00 UTC: the plan session was archived around 10:45 UTC, after doing S47d (word addresses). The coordinator now builds directly. PR #30 (word addresses) merged as 1527a6e; migration 20260126 applied to test (4) and prod (2) before the merge. Sign out is built on this branch (139985b) and goes out as its own PR. Filey moments come next, with a preview to the owner before merging.
- 2026-11-27 18:00 UTC: Sign out live (PR #31, d78c36b, dpl_F95QN6N5Cz8bXrByhAkvMhVHPd4f). Word addresses live (PR #30). Filey moments in PR #32 (branch filey-moments, CI green, preview https://nogginit-git-filey-moments-laurent1056-4779s-projects.vercel.app) waiting for the owner's OK to merge.

**Gotchas**
- This session runs on cloud environment `nogginit`: no Supabase token, and getnogginit.com and api.supabase.com are blocked. Use the Supabase connector (project `lsvmbqslppmmoinhwlmk`). Check builds on nogginit.vercel.app, which is the same production deployment as the domain.
- Sending messages to Mac sessions needed the owner's trust card (granted 2026-11-27). Use `gh` only for search; use the GitHub MCP for PRs.
- The worker restarts often. Read `git ls-remote` and the PR state before redoing anything.
~~~~~~
