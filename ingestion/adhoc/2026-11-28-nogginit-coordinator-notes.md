# Ingestion — NogginIT coordinator notes (launch week)

- **Source:** [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)
- **Date of artifact:** true as of 2026-11-27 about 18:00 UTC, retrieved 2026-11-28
- **Kind:** adhoc (the coordinator's running notes)

## Summary
- **Observation:** NogginIT launched on 2026-11-27 about 09:45 UTC when PR #27 merged.
- **Observation:** Owner, 2026-11-27: "keep everything simple and ship."
- **Observation:** The owner answers only in the coordinator chat, as cards with a recommended option.
- **Observation:** Production runs on its own Supabase project (us-east-1, Pro, daily backups) and a new live Stripe account for NogginIT. The notes warn never to use the owner's other Stripe account.
- **Decision (owner, 2026-11-27):** The live Stripe account is set up as an individual. "Fix it after launch (Recommended)": switch it to the company, Cup of Joe Solutions LLC, with its EIN.
- **Decision (owner):** Keep one Nango environment; upgrade Resend to Pro when sharing the link widely; Jira sharing after launch; visitor counts "Not now".
- **Observation:** Changes after launch: #28 managed payments off, #29 billing screens and "Delete your brain", #30 word-based forwarding addresses, #31 Sign out, #32 Filey moments (waiting on the owner's OK when the notes were written).
- **Observation:** Go-live check so far: email sign-in, founding code plus Solo trial, a $10 top-up (refunded) and the contact form passed. Still open: Google sign-in and cancel on a second account, hello@ forwarding, MCP, connectors, export and delete.
- **Observation:** Owner steps still open: 6 (Anthropic production key with the $300 cap), 7 (Nango production), 9 (Google Cloud), 11 (Resend limits), 14 (Calendar verification).

## Routed to
- [knowledge/product/roadmap.md](../../knowledge/product/roadmap.md)
- [knowledge/product/features/go-live-check.md](../../knowledge/product/features/go-live-check.md)
- [knowledge/org/tools.md](../../knowledge/org/tools.md)
- [decisions/2026-11-27-stripe-company-switch-after-launch.md](../../decisions/2026-11-27-stripe-company-switch-after-launch.md)
- [stakeholders/laurent-courtines.md](../../stakeholders/laurent-courtines.md)
