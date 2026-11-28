# Ingestion — NogginIT SPEC v0.2

- **Source:** [source/adhoc/2026-11-28-nogginit-spec.md](../../source/adhoc/2026-11-28-nogginit-spec.md)
- **Date of artifact:** as of NogginIT `origin/main` 244e37a, retrieved 2026-11-28
- **Kind:** adhoc (product spec, written by the owner's build sessions)

## Summary
- **Observation:** The spec's own status line says decisions are locked and nothing was built yet. It was written before the build began.
- **Observation:** The pitch is a hosted second brain built on pm-brain for product managers, without the terminal or git.
- **Decision:** Audience is PMs who don't use git; a public SaaS with Stripe.
- **Decision:** Markdown files are the source of truth; search is full-text plus a Haiku query rewrite, with no vector database.
- **Decision:** Built-in chat plus MCP so Claude, ChatGPT and Cursor can read the brain.
- **Decision:** History is kept git-style in Postgres and shown as a friendly timeline with one-click undo.
- **Decision:** Ingest in v1: upload, paste, chat, email, Notion, Jira, Slack. The Slack row carries a later note that Slack is hidden before launch (owner, 2026-11-26).
- **Decision:** Pricing: 14-day trial with a card required at signup that converts on day 14; Solo $19/mo; Team $79/mo; Enterprise by contact.
- **Decision:** Included AI use of about $8 on Solo and about $40 pooled on Team, with paid top-ups; MCP reads are free.
- **Decision:** Auth and billing are Supabase Auth plus Stripe directly, not Clerk (2026-11-21), with "Revisit if team brains move earlier".
- **Decision:** Name NogginIT at getnogginit.com (2026-11-21). Look: bold and playful, a pencil bent into an N, the Filey mascot.
- **Decision:** Data stays in the US; an EU region only if demand appears.
- **Assumption:** The name's trademark has not been checked. The spec says to run a USPTO search before buying.
- **Observation:** The signup flow text in the spec still says "or no card; see open question 3".

## Routed to
- [knowledge/strategy.md](../../knowledge/strategy.md)
- [knowledge/users/personas.md](../../knowledge/users/personas.md)
- [knowledge/org/tools.md](../../knowledge/org/tools.md)
- [decisions/2026-11-21-supabase-auth-stripe-direct.md](../../decisions/2026-11-21-supabase-auth-stripe-direct.md)
