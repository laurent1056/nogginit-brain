- Source: NogginIT repo `docs/SPEC.md` at origin/main 244e37a
- Retrieved-at: 2026-11-28
- Ingestion: [ingestion/adhoc/2026-11-28-nogginit-spec.md](../../ingestion/adhoc/2026-11-28-nogginit-spec.md)

---

~~~~~~markdown
# NogginIT — product spec v0.2

A hosted PM Brain for non-git PMs. Status: decisions locked, ready to plan the build. Nothing built yet.
Inputs: [phuryn/pm-brain](https://github.com/phuryn/pm-brain) (structure, commands, schemas; MIT) and gbrain.io (product shape: hosted workspace, MCP address, connectors, skills, schedules, pricing page, /start onboarding).

## 1. One-line pitch

The second brain from pm-brain, without the terminal or git. Sign in, answer five questions, and your product's strategy, hypotheses, decisions and stakeholders live in one place that Claude (in our app, or in your own Claude/ChatGPT) reads before it answers and updates after.

## 2. Decisions already made

| Topic | Decision |
|---|---|
| What we build | A real working product, not a demo |
| Brand | Our own name and look; page structure and flows mirror gbrain.io. No GBrain name, logo, mascots, or Garry Tan claims |
| Look | Bold and playful: bright color, a mascot character, strong personality |
| Audience | PMs who don't use git. Public SaaS with Stripe |
| Memory | pm-brain markdown files are the source of truth; a rebuildable full-text index for search, plus query rewrite (Haiku) |
| AI runtime | Built-in chat (Claude) runs the commands; power users can also connect their own Claude/ChatGPT/Cursor through an MCP address |
| History | Git behind the scenes, shown as a friendly "what changed and why" timeline with one-click undo |
| Ingest v1 | Upload, paste, chat note; email forwarding; connectors for Notion, Jira, Slack (Slack hidden before launch, owner 2026-11-26) |
| Schedules | Auto Friday /review digest; pre-meeting /prep from Google Calendar; custom schedules |
| Skills | The pm-brain commands plus a library built from pm-skills (RICE, JTBD interview, PRD, experiments) |
| Teams | Each PM has a private brain, plus a shared product brain. Items copy across only when sent |
| Pricing | 14-day free trial, Solo $19/mo, Team $79/mo, Enterprise contact us |
| First step | This spec, before any code |
| Name | **NogginIT** at **getnogginit.com** (chosen 2026-11-21; nogginit.com is taken). Trademark not checked |
| History storage | Git-style history (blobs, trees, commits) in Postgres; real git generated on export or GitHub push |
| AI cost | Monthly AI credit cap with Stripe top-ups (about $8 on Solo, about $40 pooled on Team). Reading and searching from the customer's own AI (MCP) is free; adds and tools it asks Filey to run count toward the cap |
| Trial | Card required at signup through Stripe Checkout; auto-converts on day 14 |
| Credit to pm-brain / pm-skills | License file and open-source credits page only (both repos are MIT). No marketing mention |
| Visual theme and mascot | Sibling of Skoolit: a pencil bent into an N (brand/nogginit-mark.svg), the Skoolit pencil palette, a heavy soft serif for headlines. See section 3b and brand/brand-board.html |
| Auth and billing | Supabase Auth (Google + magic link) with Stripe used directly, not Clerk / Clerk Billing (decided 2026-11-21): native card-required trials and one-time credit top-ups, Supabase row security works as-is, users stay in our database. Revisit if team brains move earlier |
| Data region | US only at launch; publish a DPA and subprocessor list; add an EU region later if demand appears |

## 3. Name

**NogginIT.** Domain: **getnogginit.com** (chosen 2026-11-21). Run a USPTO trademark search before buying.

## 3b. Brand

| Token | Hex | Use |
|---|---|---|
| Pencil | #EFB143 | Primary buttons, highlights, "verbal" provenance tag |
| Wood | #FFDDA6 | Soft fills, empty states |
| Eraser | #EE8484 | Accent, "new", undo/delete, "hunch" tag |
| Ferrule | #A6ADB6 | Borders, muted UI, "industry" tag |
| Graphite | #574A37 | Secondary text |
| Ink | #232020 | Text, wordmark, "documented" tag |
| Paper | #FFFBF3 | Page background |

- **Mark:** the Skoolit construction (a faceted pencil with ferrule, eraser and sharpened tip) bent into an N.
- **Type:** Fraunces Black with the soft setting for headlines, Inter for body text. Use Skoolit's actual wordmark font instead if it has one.
- **Style:** thick ink outlines, pill buttons with a hard offset shadow, rounded cards on paper.
- **Provenance colors follow pm-brain's weighting:** ink (documented) > pencil (verbal) > eraser (hunch), with gray for industry knowledge.
- **Mascot:** Filey, a filing cabinet with a paper haircut, drawn in the pencil palette. Poses: hello (hero), filed it (ingest done), thinking (loading), Friday review, asleep (empty states), oops (errors). The app icon and favicon are Filey's head on ink (decided 2026-11-20). See brand/filey-sheet.html; regenerate with `python3 brand/filey.py`.

## 4. How pm-brain maps onto a hosted product

pm-brain is a Claude Code skill. It scaffolds a folder, and a `CLAUDE.md` operating manual plus `.claude/commands/*.md` drive everything. We keep that content almost verbatim and replace the terminal and file system around it.

| pm-brain piece | Hosted equivalent |
|---|---|
| `/pm-brain` bootstrap (mode detection, 5-batch interview, scaffold copy, self-test, commit) | /start onboarding: sign in → plan/trial → 5-step interview in a friendly form-and-chat UI → scaffold written to the workspace → first commit → "your next 24 hours" screen |
| Migration mode (absorb existing Notion export, Jira CSV, notes) | "Bring what you have" step: drop files or connect Notion/Jira; copied to `source/`, bulk-ingested |
| Folder tree: `knowledge/ hypotheses/ decisions/ stakeholders/ ingestion/ source/ rules/ maintenance/ docs/` | Same tree, stored per workspace. The app shows it as friendly sections (Strategy, Hypotheses, Decisions, People, Inbox, Originals) with a "show files" toggle for power users |
| `_SCHEMA.md` files + `validate_brain_file.py` hook | Ported to a TypeScript validator that runs on every write, from the app or MCP. Failures go back to the agent to fix, like the hook does today |
| Commands: ingest, prep, review, ideate, risk, plan, decide, hypothesize, strategy-check | Buttons and slash commands in chat, MCP tools, and schedulable jobs |
| Provenance tags (documented / verbal / intuition / industry) | Colored chips in the UI; hover shows the source link. Filter "claims resting only on hunches" |
| `git commit` after each operation, never push | Every operation is one commit with a plain-English message. Timeline view, diff view, undo. Export as zip or push to the user's GitHub |
| `maintenance/log/` | Activity page (every read, write, search, by which AI) |

## 5. Product surface

### Marketing site (mirrors gbrain.io page structure)
- **Home**: hero + one CTA; "When one PM learns, the whole team does" (brain sections with counts); "Connect a tool once and set what each AI may do" (connector card with permission toggles); "One click, and a tedious PM job runs itself" (skill cards with category chips); "We'll set it up with you" support block; closing CTA; footer mega-menu.
- **Pricing**: three columns + comparison table.
- **Skills**: library page with filters (Discovery, Strategy, Execution, Stakeholders, Launch).
- **How it works**: the ingest → propagate → tag → sweep loop as an animated walkthrough using the example-brain.
- **Docs**: Set up, Connect an AI (Claude, ChatGPT, Claude Code, Cursor), Standing instructions, Permissions, Export.
- **Trust**: terms, privacy, security, subprocessors.

### /start onboarding
1. "Come on in." Google sign-in or email magic link.
2. Trial starts (card collected at Stripe Checkout, or no card; see open question 3).
3. Interview, pm-brain's five batches as five short screens: (A) company, product, north star, priorities; (B) stakeholders, influence, friction, team; (C) active features, Now/Next; (D) rituals, tools, market; (E) autonomy and off-limits. Each screen also accepts "just paste or upload what you have."
4. Building screen (mascot animation, about 30 seconds) while the scaffold is written and the self-test runs.
5. "Your next 24 hours": ingest one thing today, prep your next 1:1 with a named stakeholder, /review on Friday. Contradictions found. Gaps worth filling.
6. Optional: connect your own AI (MCP address plus copy-paste standing instructions per AI).

### The app
- **Home**: what's new this week, decisions waiting on you, next meeting brief, review due.
- **Chat**: the built-in Claude with the command bar (/ingest, /prep, /review, /ideate, /risk, /plan, /decide, /hypothesize) and drag-and-drop upload. Each answer lists the files it read and changed.
- **Brain**: browse and edit by section. Markdown editor with schema-aware forms for decisions, hypotheses, stakeholders. Provenance chips. Backlinks.
- **People**: stakeholder cards with open asks, last concern, next meeting, Prep button.
- **Inbox**: everything ingested (uploads, emails, connector pulls), with status and the files each one touched.
- **Timeline**: commits as "Ingested Q3 churn interview with Dana → updated 5 files" with diff and undo.
- **Skills**: library, Set up, Run now, Schedule.
- **Schedules**: last run, next run, output.
- **Connections**: AIs (MCP) and tools (Notion, Jira, Google Calendar; Slack is built but hidden before launch), each with permission levels and a kill switch.
- **Activity**: every read, write, search, by source and AI, with cost.
- **Settings**: workspace, members, billing (Stripe portal), export, delete.

### Team brains
- Every member has a private brain. The team has a shared product brain.
- "Send to team brain" copies a file or claim across with its provenance intact (who said it, when).
- The shared brain's stakeholder files show which PM each observation came from.
- Roles: owner, editor, viewer.

## 6. Recommended architecture

TypeScript everywhere. You have Supabase, Vercel, Stripe and Anthropic accounts, so the stack uses them.

| Layer | Choice | Why |
|---|---|---|
| Web app + marketing + API | Next.js (App Router) on Vercel | One codebase; fast to ship |
| Auth | Supabase Auth (Google + magic link) | Matches gbrain's /start |
| Database | Supabase Postgres + full-text search | Full-text plus query rewrite (Haiku): one Haiku call adds related words to each search; no vector DB or embeddings |
| Brain file storage + "hidden git" | Git object model stored in Postgres (blobs, trees, commits per workspace); real git produced on export with isomorphic-git | Gives commits, diffs and undo without running servers with disks. See open question 1 |
| Originals (`source/`) | Supabase Storage | PDFs, audio, docx kept immutable |
| Agent | Plain Anthropic SDK tool loop run in-process by the web app's Vercel routes (`maxDuration` 800 s; adding things runs in `after()`), with custom tools (`read_file`, `write_file`, `list`, `search`, `grep`) bound to the workspace store. pm-brain's `CLAUDE.md` and command files load as the system prompt and commands | One hop, one auth check; runs fit Vercel Pro's 800 s; tools keep the agent inside one workspace |
| Background jobs + schedules | Inngest | Cron (Friday review), calendar-triggered prep, connector syncs, re-indexing, retries |
| Search index | Full-text plus query rewrite (Haiku), chunked by markdown section | Re-index only changed files on each commit |
| MCP endpoint | Streamable HTTP route at `/mcp` with OAuth (Claude, ChatGPT, Codex; at sign-in the user picks read only or read and make changes) plus API keys for apps that can't sign in (Cursor, Claude Code) | Tools: `search`, `read`, `ingest`, `prep`, `review`, `decide`, `hypothesize`, `list_people`, `recent_changes` |
| Connectors | Nango (managed OAuth + sync) for Notion, Jira, Slack, Google Calendar | Saves building four OAuth flows; permission levels enforced in our layer |
| Email in/out | Postmark inbound (one address per brain) and Resend for digests | Forward-to-ingest and Friday digest |
| Billing | Stripe Checkout, Customer Portal, webhooks; trial on subscription | Test mode first |
| Observability | Sentry + PostHog | Errors and activation funnel |

### Data model (core tables)
`users`, `workspaces` (type: personal | team), `memberships`, `blobs`, `trees`, `commits` (message, author: user or AI source, operation), `refs`, `files_current` (materialized view of HEAD for fast reads), `chunks` (tsvector, file path, section), `ingestions` (source type, status, files touched), `connections` (provider, permission level, nango id), `ai_clients` (MCP clients, scopes, last used, revoked), `schedules`, `runs`, `conversations` and `messages` (chat history), `activity`, `subscriptions`, `usage` (tokens, cost per run).

### Safety rules carried from pm-brain
- `source/` is write-once.
- Every load-bearing claim must carry a provenance tag; the validator rejects writes without one.
- Personal and team brains never mix unless a user sends an item.
- Connector writes (e.g. posting to Slack, editing Jira) are off by default; Read is the default level.

## 7. Pricing and AI cost

| | Trial | Solo $19 | Team $79 | Enterprise |
|---|---|---|---|---|
| Length | 14 days, card required | monthly | monthly | contract |
| Brains | 1 | 1 personal | personal brain per member + shared brain | many |
| Built-in chat | yes, capped | yes, capped monthly credit | yes, larger pooled credit | custom |
| Connect own AI via MCP | yes | yes | yes | yes |
| Schedules | Friday review | all | all | all |
| Connectors | 2 | all | all | all + SSO |

AI credit: Solo includes about $8/month and Team about $40/month (pooled). The app shows a usage meter, and users buy top-ups through Stripe when credit runs out. Reading and searching from the customer's own AI (MCP) never counts; adding through it, or asking it to run prep, review, decide, hypothesize or a skill, starts Filey and counts like any other use (`apps/web/lib/mcp.ts:16-17`). The trial requires a card and converts automatically on day 14.

## 8. Build phases

| Phase | Outcome |
|---|---|
| 0. Foundations | Repo, Next.js, Supabase schema, auth, workspace store with commits, validator ported from `validate_brain_file.py` |
| 1. Brain + chat | Onboarding interview → scaffold → self-test. Chat with commands. Brain browser and editor. Timeline with undo |
| 2. Ingest | Upload, paste, chat note; source/ storage; full-text search index |
| 3. MCP | `/mcp` with OAuth (read-only choice at sign-in) and API keys; standing-instructions page per AI; activity log; kill switch |
| 4. Schedules + email | Inngest; Friday review digest; inbound email; Google Calendar prep |
| 5. Connectors | Notion, Jira, Slack via Nango with permission levels |
| 6. Skills library | pm-skills packaged as runnable skills that read and write the brain |
| 7. Billing + marketing | Stripe trial and plans; marketing site, pricing, docs, trust pages |
| 8. Team brains | Shared brain, send-to-team, roles, invites |
| 9. Eval harness | Port pm-brain's 17 test scenarios to run against the hosted agent, so quality matches the original |

Phases 1–3 make a usable product for you alone. Phase 7 makes it sellable.

The detailed plan for phases 0–3 (tasks, repo layout, schema, acceptance criteria, setup you need to do) is in [BUILD-PLAN.md](BUILD-PLAN.md).

## 9. Still open

1. **Skoolit wordmark font.** If Skoolit uses a specific font, name it so both products share it.
2. **Mascot.** Decided: Filey (see 3b). The app icon and favicon are Filey's head on ink (brand/filey/filey-icon.svg); the pencil-N stays as the logo mark next to the wordmark.
3. **Domain.** Decided: getnogginit.com. Still to do: USPTO trademark search, then buy it.
~~~~~~
