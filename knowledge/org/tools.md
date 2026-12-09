# Tools

> The stack. What lives where. Used during retrieval to know where evidence comes from.

Sources: [source/adhoc/2026-11-28-nogginit-project-claude-md.md](../../source/adhoc/2026-11-28-nogginit-project-claude-md.md), [build plan](../../source/adhoc/2026-11-28-nogginit-build-plan.md) §10, [GOAL](../../source/adhoc/2026-11-28-nogginit-goal.md) §8, [coordinator notes](../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md).

## Analytics
<!-- Tool, what's in it, how to access. -->
None, by decision: no analytics, uptime or error service. See [2026-11-27 no visitor analytics](../../decisions/2026-11-27-no-visitor-analytics.md). The weekly numbers come from the production database (sign-ups, brains, `runs.cost_usd`), Vercel's logs and Stripe.

## CRM / customer data
<!--  -->
- **Supabase:** Auth (Google and email link), Postgres, Storage. Every workspace's brain lives here.
- **Stripe:** subscriptions, trials, promotion codes (FOUNDING), top-ups. Live account since launch.

## Ticketing / project management
<!--  -->
The NogginIT repo's `docs/BUILD-PLAN.md` Sessions table: one row per build, review or bug, with Done-when boxes. Handoff notes in `docs/work/`.

## Communication
<!-- Slack, email, async docs. Where conversations actually happen. -->
- The coordinator chat. The owner answers there as cards with options and a recommendation. [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)
- **Resend:** product email (Friday digest, forward-to-add, and since 2026-12-01 six sign-up and trial emails from "Laurent at NogginIT", sent by the app's cron; see [decision](../../decisions/2026-12-01-onboarding-emails.md)). Stripe sends the billing emails (trial ending, failed payment, expiring card, receipts); the owner switched them on in live mode on 2026-12-07. `hello@getnogginit.com` forwards to the owner's inbox.
- **Filey's accounts** (opened by the owner, 2026-12-08, @getnogginit except Instagram): [X](https://x.com/getnogginit), [Instagram](https://www.instagram.com/n0gginit/) (@n0gginit, with a zero; owner changed it 2026-12-09), [TikTok](https://www.tiktok.com/@getnogginit), [YouTube](https://www.youtube.com/channel/UCzWk6eYaZI2ru9jD0JEvcUQ) (2026-12-08), [Threads](https://www.threads.com/@getnogginit), [Bluesky](https://bsky.app/profile/nogginit.bsky.social) (nogginit.bsky.social), [LinkedIn page](https://www.linkedin.com/company/nogginit/) (2026-12-09). All seven open. Posting waits for the scheduler: Postiz Team, $39 a month for up to 10 channels with the API on every paid plan (owner, 2026-12-09, after comparing it with Publer Business at about $52 for seven accounts). 2026-12-09: the owner connected five channels in Postiz, the most this plan allows: X, LinkedIn page, Instagram, YouTube and TikTok (Threads swapped out for TikTok the same day). Threads (still @getnogginit) and Bluesky stay open but paused. Postiz API key saved 2026-12-09 on the Claude cloud environment's network secrets for api.postiz.com (never in a repo); `GET /public/v1/integrations` lists all five channels. Postiz's hosted service strips every link from X posts and replies (`STRIP_LINKS_FROM_X_POSTS` in its source, checked 2026-12-09); LinkedIn, Instagram, YouTube and TikTok keep them. The X bio link is `https://getnogginit.com/?src=x-bio` (owner set it 2026-12-09), so X sign-ups are still counted. API: header `Authorization: <key>`, upload `POST /public/v1/upload` (multipart `file`), create `POST /public/v1/posts` (type schedule/draft), list `GET /public/v1/posts?startDate&endDate`, delete `DELETE /public/v1/posts/{id}`.
- The contact form on the site lands in the same inbox.

## Documentation
<!-- Notion, Confluence, Drive, etc. Where pre-PM-Brain knowledge lives. -->
The NogginIT repo (GitHub): `docs/SPEC.md`, `docs/BUILD-PLAN.md`, `docs/GOAL.md`, `CLAUDE.md`, `docs/work/`. Copies as of 2026-11-28 are in `source/adhoc/`.

## Other services the product runs on
- **Vercel:** hosting, deploys from GitHub, logs, cron.
- **Anthropic:** the app's model calls (Haiku).
- **Nango:** connectors (Notion, Jira, Slack, Google Calendar).
- **Google Cloud:** OAuth sign-in and Calendar read scope; Search Console.
- **Namecheap:** the getnogginit.com domain and DNS.

## Cloud coding sessions
What a Claude cloud session on the NogginIT repo can and can't reach, learned 2026-12-01. (chat, no artifact)
- No Docker, so no local Supabase and no `pnpm test`. CI runs the tests on every push, starting a local database there.
- To test SQL against real tables without leaving data behind: run it on the test project inside a `do $$ … $$` block that ends with `raise exception` carrying the result. Everything rolls back.
- `curl` can't reach getnogginit.com or `*.vercel.app` previews. Vercel's `web_fetch_vercel_url` can (GET only), so a POST can't be checked from the container.
- Vercel Cron runs only on production, so a preview never sends the scheduled emails. Show new emails by running the real code with a stand-in database and capturing what it would send.

## Research
<!-- Where interview transcripts, survey results, and user research land. -->
TODO — no interviews or research yet.

## TODO
PM-fillable. Where interview notes and user research will live.
