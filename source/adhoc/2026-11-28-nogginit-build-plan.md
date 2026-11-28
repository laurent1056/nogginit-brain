- Source: NogginIT repo `docs/BUILD-PLAN.md` at origin/main 244e37a
- Retrieved-at: 2026-11-28
- Ingestion: [ingestion/adhoc/2026-11-28-nogginit-build-plan.md](../../ingestion/adhoc/2026-11-28-nogginit-build-plan.md)

---

~~~~~~markdown
# NogginIT — build plan

Goal of phases 0–3: a NogginIT you can use yourself every day. You can sign in, get interviewed, get a brain, chat with it, feed it files, and connect Claude or Cursor to it over MCP. Billing, schedules, connectors and teams come after (phases 4–9 in [SPEC.md](SPEC.md) section 8), planned here one phase at a time as [GOAL.md](GOAL.md) describes.

Each phase ends with a **Done when** list. Nothing moves to the next phase until every item on it works on the deployed preview, not just locally.

---

## Sessions

One Claude Code session per row. Start each one fresh (not a fork), on the model shown, and don't switch model mid-session. From 2026-11-24 build and review rows run on Opus 5.5 ("lets code with opus 5.5"); QA in `docs/GOAL.md` runs on Sonnet; the app itself stays on Haiku (the Model column below records what past rows used). A session reads `CLAUDE.md`, its slice of this plan and the last handoff note in `docs/work/`, and nothing else unless it needs to.

| # | Session | Slices | Model | Can start when |
|---|---|---|---|---|
| S1 | Store + validator | 0.4, 0.5 | Opus | Now (pure code, local Postgres) |
| S2 | Scaffold, schema, sign-in | 0.1–0.3 | Sonnet | Accounts set up. Can run beside S1 (different folders) |
| S3 | Review phase 0 | — | Sonnet | S1 and S2 done |
| S4 | Worker + chat | 1.1, 1.3 | Opus | S3 done |
| S5 | Onboarding /start | 1.2 | Sonnet | S4 done |
| S6 | Brain browser + timeline | 1.4, 1.5 | Sonnet | S5 done |
| S7 | Review phase 1 | — | Sonnet | S6 done |
| S7b | Plain language | 1.6 | Sonnet | S7 done and the owner signed off phase 1 |
| S7c | gbrain.io voice | 1.7 | Sonnet | S7b done; owner chose a restyle, not a switch to gbrain (2026-11-23) |
| S8 | Ingest + search | 2.1–2.3 | Sonnet | S7c done |
| S9 | Review phase 2 | — | Sonnet | S8 done |
| S10 | MCP endpoint + AI sign-in | 3.1, 3.2 | Opus | S9 done |
| S11 | Connect pages, activity, kill switch | 3.3, 3.4 | Sonnet | S10 done |
| S12 | Review phase 3 | — | Sonnet | S11 done |
| S13 | Simplification: full-text search instead of Voyage embeddings; the agent moved from Railway into Vercel | 1.1, 2.3 | Opus 5.5 | Done 2026-11-24 |
| S14 | Rollback cleanup: delete `apps/worker` and the Railway project; one migration drops `search_chunks`, `chunks.embedding`, its index and the vector extension; remove `VOYAGE_API_KEY` and `WORKER_URL` from the Vercel and Railway dashboards | — | Opus 5.5 | Done 2026-11-25 |
| S15 | Schedules and the Friday review | 4.1 | Opus 5.5 | Shipped by the VP 2026-11-24 |
| S16 | Email: Friday digest out, forward-to-add in | 4.2, 4.3 | Opus 5.5 | Shipped by the VP 2026-11-24 |
| S17 | Google Calendar meeting prep | 4.4 | Opus 5.5 | Shipped by the VP 2026-11-24 |
| S18 | QA phase 4 | — | Sonnet | QA passed 2026-11-24 |
| S19 | Skills library and Run now | 6.1 | Opus 5.5 | Shipped by the VP 2026-11-24 |
| S20 | Set up and schedule a skill | 6.2 | Opus 5.5 | Shipped by the VP 2026-11-24 |
| S21 | Skills over MCP | 6.3 | Opus 5.5 | Shipped by the VP 2026-11-24 |
| S22 | QA phase 6 | — | Sonnet | QA passed 2026-11-24 |
| S23 | Marketing site | 7.1 | Opus 5.5 | Shipped by the VP 2026-11-24 |
| S24 | Docs, trust pages, credits | 7.2 | Opus 5.5 | Shipped by the VP 2026-11-24 |
| S25 | Trial, plans and Settings | 7.3 | Opus 5.5 | Shipped 2026-11-24 after two attempts, then a fresh maker's fix for its one open bug (a stored name with ’ couldn't be deleted) |
| S26 | AI allowance, meter and top-ups | 7.4 | Opus 5.5 | Shipped by the VP 2026-11-24, first attempt |
| S27 | QA phase 7 | — | Sonnet | QA passed 2026-11-24 |
| S28 | Connector layer, Connections in Settings, Notion | 5.1 | Opus 5.5 | Shipped by the VP 2026-11-25 after one send-back (take out Linear, which the owner dropped mid-row) |
| S29 | Jira | 5.2 | Opus 5.5 | Shipped by the VP 2026-11-25, first attempt |
| S30 | Slack | 5.3 | Opus 5.5 | Shipped by the VP 2026-11-25, first attempt |
| S31 | Daily sync and the plan limit | 5.4 | Opus 5.5 | Shipped by the VP 2026-11-25, first attempt |
| S31b | Fixes from the S31 review: trial race, one big item, Notion picks | 5.1–5.4 | Opus 5.5 | Shipped by the VP 2026-11-25, first attempt |
| S32 | QA phase 5 | — | Sonnet | S28–S31b shipped by the VP |
| S33 | Team brain, roles and the brain switcher | 8.1 | Opus 5.5 | Shipped by the VP 2026-11-25 after one send-back (viewer controls, error sentences) |
| S33b | Fixes from the S33 review: a stale tab files into the other brain, raw chat error, team setup can't be retried | 8.1 | Opus 5.5 | Shipped by the VP 2026-11-25 first attempt |
| S34 | Invites and members | 8.2 | Opus 5.5 | Shipped by the VP 2026-11-25 first attempt |
| S35 | Send to team brain | 8.3 | Opus 5.5 | Shipped by the VP 2026-11-25 after one send-back |
| S36 | Team plan covers members, delete rules | 8.4 | Opus 5.5 | Shipped by the VP 2026-11-25, first attempt |
| S36b | Fixes from the S36 review: cover never comes back after a member's own plan ends; the stop message points a covered member to a hidden Top up | 8.4 | Opus 5.5 | Shipped by the VP 2026-11-25, first attempt |
| S36c | Fixes from the S36b review: a team brain's Inbox tells editors to top up; Settings offers editors and viewers a plan for a team brain that is resting | 8.4 | Opus 5.5 | Shipped by the VP 2026-11-25, first attempt |
| S36d | Fixes from the S36c review: Settings in a team brain shows its editors and viewers Export and Connections, which only the owner can use | 8.4 | Opus 5.5 | Shipped by the VP 2026-11-25, first attempt |
| S36e | Fix from the S36d review: Home in a team brain with no calendar tells its editors and viewers to connect Google Calendar in Settings, which only the owner can do | 8.4 | Opus 5.5 | Shipped by the VP 2026-11-25, first attempt |
| S36f | Owner's seat cap: a team brain holds at most 5 people, its owner included, and pending invites count | 8.2 | Opus 5.5 | Shipped by the VP 2026-11-25, first attempt |
| S36g | Fix from the coordinator's preview check: the shared AI allowance forgets what a team brain used this period once it is deleted, and what a member's own brain used once they leave or are removed | 8.4 | Opus 5.5 | S36f shipped by the VP |
| S37 | QA phase 8 | — | Sonnet | S33–S36g shipped by the VP |
| S38 | Hosted turns behind pm-brain's harness | 9.1 | Opus 5.5 | Shipped by the VP 2026-11-25, first attempt |
| S39 | All 17 scenarios with structural checks only, scenario 14 and the first docs/work/eval.md | 9.2 | Opus 5.5 | Shipped by the VP 2026-11-25 after one send-back (rerun cost) |
| S39b | The full run with Sonnet judges; eval.md completed | 9.2 | Opus 5.5 | S39 shipped by the VP, plus the owner's yes typed in chat (S38 projects a full run at about $13.5) |
| S40 | Close the gaps that are ours | 9.3 | Opus 5.5 | S39 or S39b shipped by the VP, and only if it finds one |
| S41 | QA phase 9 | — | Sonnet | S38–S40 shipped by the VP, and phase 8 merged |
| S42 | Docs pass (ARCHITECTURE, FLOWS, PERMISSIONS), and the fix it found: a team brain whose owner moved to Solo stops its background work; the pricing page names team brains | 8.4 | Opus 5.5 | Phase 9 merged |
| S43 | Launch pages and money: the company on the legal pages, founding codes at checkout, Send feedback, the voice check | 10.1 | Opus 5.5 | The open review-fixes branch (`claude/ai-shipping-independent-review-c9d937`) merged, since both change `lib/billing.ts` |
| S44 | Launch hardening: one sender on our domain, contact-form spam stop, security headers, robots and sitemap, Search's AI rewrite kept under the allowance | 10.2 | Opus 5.5 | Now, beside S43 |
| S45 | Production setup: Supabase, Vercel, Stripe live, Resend, Nango, Google and the domain, between the owner's steps | 10.3 | Opus 5.5 (coordinator) | Owner steps 2–4 done; each later item when the owner step before it is done |
| S46 | QA phase 10 on the preview | — | Sonnet | S43 and S44 shipped by the VP, and the Resend domain verified (S45) |
| S47 | Go-live check on https://getnogginit.com | 10.4 | Opus 5.5 | Phase 10 merged, S45 done, owner steps 1–11 done |
| S47b | Fix from S47's go-live check: live Checkout refused every payment page, since new Stripe accounts turn on Managed Payments, which needs a tax code on each product. Our pages now turn it off | 10.4 | Opus 5.5 (coordinator) | Fixed by the coordinator and live 2026-11-27 (PR #28, c52e8c2), with a regression test in `billing.test.ts`. The owner is checking it again |
| S47c | Fix from the owner's go-live check: Settings showed Manage billing before any plan (it opened an empty Stripe page), and its Delete heading and button read "Delete workspace". Manage billing now shows once the brain has a plan in any state, and Delete reads "Delete your brain" ("Delete <team brain>" in a team brain) | 10.4 | Opus 5.5 | Passed the VP 2026-11-27, first attempt; typecheck and lint pass. No test covers that Settings state, so it adds none |
| S47d | Owner ask: forwarding addresses read as four plain words and a number (e.g. sunny-otter-maple-417) instead of 32 hex characters. A migration sets the new default and gives every existing address a new one; the coordinator applies it to test and prod before merging | 10.4 | Opus 5.5 | Passed the VP 2026-11-27, first attempt, with a regression test in `email.test.ts`; two words in the list were swapped on the VP's note (`slope`, `spunky`). Typecheck and lint pass |
| S48 | First 100: the owner shares the link; weekly numbers and feedback; bugs become rows | 10.5 | Opus 5.5 (coordinator) | S47 passed |

**Each session ends by** ticking its boxes below, committing, and writing `docs/work/S<n>.md`: done, open, gotchas, ideas, 10 lines at most. Small fixes found in a session are fixed in it; anything bigger becomes a line in "open" for the next session.

**Every phase ends in a demo you can click.** The review session (S3, S7, S9, S12) finishes by putting a preview URL and a 3–6 step click-through in its handoff note, built from that phase's Done-when list. A phase isn't done until you've clicked through it and it worked.

**Review sessions** never saw the build. They check the phase's Done-when list, run the tests, read the diff, and fix only real bugs: wrong behavior, data leaking between users, lost data, secrets. Style opinions go in the handoff note, not the code.

---

## Before phase 0: what you need to set up

| What | Why | Who |
|---|---|---|
| GitHub repo `nogginit` (private) | Code, Vercel deploys | You create it, I push to it |
| Supabase project, **US East** region | Auth, Postgres, Storage | You create it, share the URL and keys through `.env.local` |
| Vercel project linked to the repo | Web app + API | You |
| Anthropic API key (a separate key for NogginIT) | Built-in chat | You |
| Google Cloud OAuth client | "Sign in with Google" | You, I'll write the steps |
| Domain getnogginit.com (after the trademark search) | App at app.getnogginit.com, MCP at mcp.getnogginit.com, email from hello@getnogginit.com | You buy it, I'll list the DNS records |

Keys go in `.env.local` and the hosting dashboards only. Never in the repo.

**Local tools (needed for S1):** Node 22, pnpm and Docker Desktop (running). The Supabase CLI is a dev dependency of the repo, run as `pnpm supabase`, not a global install: Homebrew's install is blocked on this Mac by outdated Command Line Tools (2026-11-23).

---

## Repo layout

One TypeScript monorepo (pnpm workspaces):

```
nogginit/
  apps/
    web/          Next.js App Router: marketing, /start, the app, API routes, /mcp
  packages/
    store/        Git-style brain store: blobs, trees, commits, refs, diff, revert
    validator/    TypeScript port of pm-brain's validate_brain_file.py + _SCHEMA.md rules
    brain-kit/    Vendored pm-brain content: CLAUDE.md, commands, scaffold, schemas (MIT, credited in LICENSE)
    search/       Chunking, full-text search with query rewrite (Haiku)
    db/           Supabase migrations and generated types
    ui/           Shared components and brand tokens (pencil palette, Fraunces + Inter, Filey SVGs)
  docs/
```

`brain-kit` is a straight copy of pm-brain at a pinned commit, plus a short `UPSTREAM.md` saying which commit and what we changed. Updating from upstream is then a diff, not a rewrite.

---

## Phase 0 — Foundations

Sessions: S1 (0.4, 0.5), S2 (0.1–0.3), S3 review.

**Outcome:** sign in, land in an empty workspace, and the store can write, commit, diff and undo files, with every write validated.

### 0.1 Scaffold
- pnpm monorepo, TypeScript strict, ESLint, Prettier, Vitest.
- `apps/web` on Next.js with Tailwind, brand tokens from `brand/brand-board.html`, Filey icon as favicon.
- GitHub Actions: typecheck, lint, test on every push. Vercel preview per branch.

### 0.2 Database schema (Supabase migrations)
Core tables from SPEC section 6, phase-0 subset:

| Table | Key columns |
|---|---|
| `workspaces` | id, name, type (personal \| team), owner_id, created_at |
| `memberships` | workspace_id, user_id, role (owner \| editor \| viewer) |
| `blobs` | workspace_id, sha, content (text), size |
| `trees` | workspace_id, sha, entries (jsonb: path → blob sha) |
| `commits` | workspace_id, sha, parent_sha, tree_sha, message, author_kind (user \| chat \| mcp \| job), author_id, operation, created_at |
| `refs` | workspace_id, name ('main'), commit_sha |
| `files_current` | workspace_id, path, blob_sha, updated_at (HEAD, kept in sync in the same transaction) |
| `activity` | workspace_id, actor_kind, actor_id, action, path, meta, created_at |

- Row-level security on every table: a user sees a row only if they have a membership in its workspace.
- The web routes use the service role, but only through the store package, which always takes a workspace id.

### 0.3 Auth
- Supabase Auth with Google and email magic link.
- On first sign-in: create the user's personal workspace and an owner membership.
- `/start` screen 1 ("Come on in") in the bold, playful look, with Filey's Hello pose.

### 0.4 Store (`packages/store`)
Flat tree (one tree per commit mapping every path to a blob). Brains are a few hundred files, so this is simpler than nested git trees and still converts to real git on export.

API:
```ts
read(ws, path) / list(ws, prefix)
commit(ws, { changes: [{path, content | null}], message, author, operation, expectedHead })
log(ws, { path?, limit }) / diff(ws, fromSha, toSha)
revert(ws, commitSha)          // a new commit that restores the parent's tree
exportZip(ws) / exportGit(ws)  // isomorphic-git builds a real repo from the commits
```
- **Concurrency:** `commit` updates `refs.main` only if it still equals `expectedHead` (compare-and-swap). On conflict it retries once by replaying changes onto the new head when paths don't overlap; otherwise it fails clearly.
- **Write-once `source/`:** the store rejects any change to an existing path under `source/`.
- Content-addressed blobs mean unchanged files cost nothing per commit.

### 0.5 Validator (`packages/validator`)
- Port `validate_brain_file.py` rule for rule, reading the `_SCHEMA.md` files from `brain-kit`.
- Runs inside `store.commit` before anything is written. Returns errors as plain text the agent can act on, which is how pm-brain's hook already works.
- Tests: every fixture in pm-brain that should pass, passes; hand-written bad files fail with the same message as the Python version.

### Done when
- [x] Google and magic-link sign-in work on the Vercel preview; a personal workspace is created.
- [x] Store tests pass: commit, read, list, diff, revert, CAS conflict, `source/` write-once, export to a git repo that `git log` can read.
- [x] Validator matches the Python hook on all pm-brain fixtures.
- [x] RLS test: user A cannot read user B's workspace through the API.

---

## Phase 1 — Brain + chat

Sessions: S4 (1.1, 1.3), S5 (1.2), S6 (1.4, 1.5), S7 review.

**Outcome:** onboarding interviews you, builds your brain and tests it; you can chat with commands, browse and edit files, and undo anything.

### 1.1 Agent (`apps/web/lib/agent.ts`)
- The plain Anthropic SDK tool loop, run in-process by the web app's routes on Vercel.
- System prompt = brain-kit `CLAUDE.md`; commands = brain-kit `.claude/commands/*.md` loaded as slash commands.
- Custom tools only (no shell, no real file system): `read_file`, `write_file`, `edit_file`, `list_files`, `grep`, and in phase 2, `search`. Every tool is bound to one workspace id passed by the web app.
- Writes during one agent run collect into a **single commit** at the end of the run, with a plain-English message ("Ingested Q3 churn interview with Dana → updated 5 files"). Validator errors go back to the agent mid-run so it can fix them, like the hook.
- Records tokens and cost per run in a `runs` table, ready for the credit cap in phase 7.
- The agent runs inside the signed-in user's request, so it needs no separate auth.
- Model: `claude-haiku-5-5` for every call the app makes (`MODEL` in `@nogginit/search`; `WORKER_MODEL` overrides it), the owner's choice of 2026-11-23.

### 1.2 /start onboarding
- Screens 2–6 from SPEC section 5. Trial and card collection are **skipped until phase 7**; phase 1 goes straight to the interview.
- Interview: pm-brain's five batches (A–E) as five short screens. Each screen also accepts pasted or uploaded material.
- Building screen: Filey's Thinking pose plus live progress ("Writing your strategy… running self-test…") streamed from the agent while it writes the scaffold and runs pm-brain's self-test.
- "Your next 24 hours" screen, generated from the result.

### 1.3 Chat
- Streams from the agent through a Next.js route (server-sent events).
- Command bar: /ingest, /prep, /review, /ideate, /risk, /plan, /decide, /hypothesize, /strategy-check.
- Each answer ends with "Read 4 files · Changed 2 files" that expands into links and the diff.
- Conversations saved per workspace (`conversations`, `messages` tables).

### 1.4 Brain browser and editor
- Friendly sections (Strategy, Hypotheses, Decisions, People, Inbox, Originals) with a "show files" toggle that shows the real tree.
- Markdown editor (CodeMirror) with a preview; provenance tags render as colored chips (ink, pencil, eraser, gray).
- Saving goes through the same `store.commit` and validator, so manual edits obey the same rules as the AI.
- Backlinks panel from a simple link index rebuilt on each commit.

### 1.5 Timeline
- Commit list with author icon (you, chat, MCP client, job), message and files touched.
- Diff view per commit. **Undo** = `store.revert`, which adds a new commit, so undo is itself undoable.

### Done when
- [x] A fresh account goes from sign-in through the interview to a populated brain in under 3 minutes, and the self-test passes.
- [x] /prep, /review, /decide and /hypothesize each produce valid files in chat on the preview deploy.
- [x] An edit in the editor that breaks a schema is refused with a readable message.
- [x] Undo of an AI commit restores the files exactly; undoing the undo works.
- [x] Cost per run shows in the `runs` table.

### 1.6 Plain language (S7b, owner choice 2026-11-23: after the phase 1 sign-off, before phase 2)
Every word a user sees reads like a consumer app, in the voice of gbrain.io. Users never see diffs or git words.
- **Voice:** outcome headings, "you" address, short verb-led buttons, flat states with one fix, no hype. Apply the work-humanizer skill (rewrite mode).
- **One word per thing:** commit → "change"; revert → "Undo" ("Undone. Filey put it back."); file or path → "page", shown by its title; `source/` → "Originals"; ingest → "Add"; provenance → "where it came from"; the self-test receipt is hidden ("Filey checked everything" or one plain problem line); tool names → "Reading your pages…"; raw errors are never shown.
- Chat and Timeline drop the line diff. A change shows its plain message plus the pages touched, each a link.
- The agent writes each change message as one plain sentence and drops the "Commit:" trailer, so the stripping regexes in Chat and Interview go.
- Command chips get plain labels that send the same command. /decide's "Apply? (y/edit/no)" becomes a plain question with buttons.
- Validator refusals reach the editor and chat as one plain sentence, never the "[pm-brain hook] BLOCKING" text.
- "Show files" in Brain goes. The editor title is the page title.

### Done when (1.6)
- [x] On the preview, no screen (start, interview, chat, brain, editor, timeline) shows a path, diff, raw error or any of: commit, revert, diff, sha, schema, frontmatter, provenance, ingest, self-test.
- [x] Undo, editor save and the four commands still work on the preview.

### 1.7 gbrain.io voice (S7c, owner 2026-11-23: "I wanted the language to more like https://gbrain.io/features"; chose a restyle over switching to the gbrain repo)
Every screen reads in gbrain.io's style. Words and labels only: no new features, no folder or data changes.
- **Style, not text:** short calm declaratives, "you" for the user, "we" for NogginIT, lead with what the user gets, plain nouns, no hype and no exclamation marks. Write our own lines; never copy gbrain.io's sentences.
- **Display names only** (folders stay): Timeline → "Lately"; Strategy → "Notes"; Hypotheses → "Hunches"; Decisions, People, Inbox, Originals stay.
- Every heading, empty state, button, error and sign-in line on start, interview, home, chat, brain, editor and Lately is rewritten. Errors say what happened and the one thing to do.
- The "Add something" chip no longer puts "/ingest" in the input box.

### Done when (1.7)
- [x] On the preview, every screen in 1.6's list uses the 1.7 names and style, and 1.6's banned-word check still passes.
- [x] Undo, editor save and the four commands still work on the preview.

---

## Phase 2 — Ingest

Sessions: S8 (2.1–2.3), S9 review.

**Outcome:** drop in files, paste text or type a note, and the brain absorbs it with provenance; search finds things by meaning and by keyword.

### 2.1 Originals
- Upload (drag and drop anywhere) to Supabase Storage at `source/<date>-<slug>.<ext>`; the store records a pointer file so `source/` stays write-once and inside the commit history.
- Text extraction: PDF (unpdf), DOCX (mammoth), Markdown/TXT, CSV, pasted text. Audio and video wait for a later phase.
- File size cap (25 MB) and type allow-list.

### 2.2 Ingest pipeline
- `ingestions` table: source type, status (queued → reading → filing → done | failed), files touched, commit sha.
- An ingestion runs pm-brain's `/ingest` command in the agent (run after the upload responds) with the extracted text and the source path, so provenance points at the original.
- Inbox page lists every ingestion with status and the files it changed. Done = Filey's "Filed it!"; failed = Filey's "Oops" with a retry button.
- Chat notes ("remember that Marco said SSO is the blocker") go through the same pipeline as a `verbal` source.

### 2.3 Search (`packages/search`)
- Chunk by Markdown heading (with the file path and heading trail in each chunk).
- `chunks` table: workspace_id, path, section, content, `tsv tsvector`. Only files changed in a commit are re-chunked.
- Full-text plus query rewrite (Haiku): one Haiku call returns related words for the query, and one SQL function ranks chunks by `ts_rank_cd` over the query's own words ORed with them. The related words are never shown.
- Exposed to the agent as the `search` tool, and as a search box in the app.

### Done when
- [x] A 10-page PDF interview ingests in under 2 minutes and updates the right stakeholder, hypothesis and knowledge files with `documented` tags pointing at the original. (86.8 s on a local run; needs preview to re-check)
- [x] Trying to overwrite a file in `source/` fails.
- [x] Search returns the right file for both an exact phrase and a paraphrase on a seeded test brain.
- [x] A commit touching 3 files re-chunks only those 3.

---

## Phase 3 — MCP

Sessions: S10 (3.1, 3.2), S11 (3.3, 3.4), S12 review.

**Outcome:** connect Claude, ChatGPT, Claude Code or Cursor to your brain, see everything each one does, and cut any of them off instantly.

### 3.1 `/mcp` endpoint
- Streamable HTTP MCP server as a Next.js route using the official TypeScript MCP SDK.
- Tools: `search`, `read`, `list_people`, `recent_changes` (read-only), and `ingest`, `prep`, `review`, `decide`, `hypothesize` (these run the agent and commit like chat does, with author = that MCP client).

### 3.2 Auth for MCP
- **OAuth 2.1 with dynamic client registration**, which Claude and ChatGPT connectors require. Use Supabase Auth's OAuth server if it covers dynamic registration at build time; otherwise a small authorization server inside the Next.js app backed by Supabase sessions. Decide at the start of the phase.
- On the sign-in approval screen the user picks "Can read only" or "Can read and make changes"; the choice is saved as the connection's scopes.
- **API keys** for apps that cannot sign in (Cursor, Claude Code): created in Settings, shown once, stored hashed, scoped read-only or read-write.
- `ai_clients` table: name, kind (oauth \| key), scopes, last used, revoked_at.

### 3.3 Connect pages
- "Connect an AI" page per client (Claude, ChatGPT, Claude Code, Cursor): the MCP address, step-by-step setup and a copy-paste standing-instructions block adapted from pm-brain's CLAUDE.md.

### 3.4 Activity and kill switch
- Every MCP call writes to `activity` (client, tool, paths, time).
- Activity page with filters by client and action.
- Kill switch per client (revoke now; next call fails) and one global "disconnect all AIs".

### Done when
- [x] Claude (claude.ai connector) connects through OAuth, searches the brain and runs /prep end to end. (2026-11-24: owner connected it in Claude; the coordinator ran search "harbour" → Harbor Books and prep for Sam Wright through it.)
- [x] Codex connects by signing in, and a connection set to "Can read only" cannot write. (2026-11-24: owner asked for the read-only choice on the sign-in approval screen instead of pasting keys. Codex connected by sign-in and searched and wrote on 2026-11-24; `consent.test.ts` proves the choice is saved and `mcp.test.ts` proves a read-only connection is refused. Keys stay for apps that cannot sign in.)
- [x] Revoking a client blocks its very next call.
- [x] Every MCP read and write appears on the Activity page and every write in the Timeline.

---

## Phase 3.5 — Rollback cleanup (S14)

Only after the rollback week (2026-12-01) and the owner's go. **Done when:**
- [x] `apps/worker` is deleted from the repo and the Railway project is gone (the owner deletes the project; the coordinator asks first, GOAL.md section 8.5).
- [x] One migration drops `search_chunks`, `chunks.embedding`, its index and the vector extension; `pnpm db:reset` passes.
- [x] `VOYAGE_API_KEY` and `WORKER_URL` appear nowhere in the repo or the Vercel dashboard; CLAUDE.md and this plan no longer mention the worker.
- [x] `pnpm typecheck`, `pnpm lint`, `pnpm test` pass; search returns the same results on the preview as before.

---

## Phase 4 — Schedules + email

Sessions: S15 (4.1), S16 (4.2, 4.3), S17 (4.4), S18 QA.

**Outcome:** the brain works while you don't. A Friday review runs on its own and lands in your inbox, forwarding an email files it, and a meeting with someone the brain knows gets a prep brief before it starts.

**Setup** (GOAL.md section 8.1; nothing else is needed):
- `CRON_SECRET`: the coordinator generates it and adds it to Vercel (production and preview). Vercel Cron calls only production; the preview is checked by calling `/api/cron` with the secret through `vercel curl`.
- Resend (owner): an account under the owner's sign-in address and a full-access API key as `RESEND_API_KEY`. The owner pastes its receiving address (Emails → Receiving, on the managed `<id>.resend.app` domain) in chat; the coordinator stores the domain as `RESEND_INBOUND_DOMAIN`. No custom domain or DNS record: until a domain is bought (a checkpoint), mail goes from `onboarding@resend.dev`, which Resend delivers only to the Resend account owner's address. The coordinator creates the inbound webhook through Resend's API, pointed at production, and stores its signing secret as `RESEND_WEBHOOK_SECRET` (no owner step).
- Nango (owner): an account and its secret key as `NANGO_SECRET_KEY`. The coordinator adds the `google-calendar` integration through Nango's API with the Google sign-in OAuth client already in `.env.local` (owner's OK, 2026-11-24).
- Google Cloud (owner), in the sign-in project: the Calendar API turned on, `calendar.events.readonly` on the consent screen (the owner as a test user while it says Testing), and `https://api.nango.dev/oauth/callback` added to the sign-in client's redirect URIs. In Testing, Google ends a calendar connection after 7 days; reconnecting fixes it.

**Decisions:** the Friday review runs Fridays at 3 pm in the user's time zone (from Vercel's `x-vercel-ip-timezone` header); meeting briefs are written 1–2 hours before each meeting (owner, 2026-11-24). Forwarded mail is filed only when it comes from the sign-in address of a member of that workspace. The digest email is on by default, with an off switch.

### 4.1 Schedules and the Friday review (S15)
- `schedules` table (workspace, kind, on/off, time zone, next run, last run and its result). A workspace's Friday review row is created the first time Home loads (insert if missing), so existing workspaces get one without a backfill.
- `/api/cron`, called by Vercel Cron every 15 minutes (`vercel.json`), refuses any call without `Authorization: Bearer ${CRON_SECRET}`. It claims due schedules in one update that moves their next run forward and returns what it moved, so two overlapping calls never claim the same one, then runs each claimed review with `runAgent` (`/review`, author kind `job`) in `after()`. A run still unfinished after 800 s shows as failed, as ingestions do.
- Schedules page: each schedule with an on/off switch, next run, last run (when, worked or failed) and a link that opens its output; a Run now button that uses the same path as the cron.
- Home: a Friday review card with the latest review's link and the next run time.

### 4.2 Friday digest email (S16)
- After a review run succeeds, the review text and a link that opens it in the app are emailed to the workspace owner's sign-in address with a plain `fetch` to Resend's API (no SDK), from `NogginIT <onboarding@resend.dev>`.
- A switch on the Schedules page turns the email off. A failed send is recorded on the run and shows on Schedules.

### 4.3 Forward to add (S16)
- Each workspace has its own forwarding address on `RESEND_INBOUND_DOMAIN` (a random token, shown on the Inbox page with a copy button).
- `/api/email/inbound` refuses a delivery whose Svix signature doesn't verify against `RESEND_WEBHOOK_SECRET` (checked with `node:crypto`, no SDK). It finds the workspace by the address and drops mail (nothing added) unless the sender is the sign-in address of one of its members.
- The body comes from Resend's received-emails API and each attachment from its attachments API. The body is saved as a write-once original in `source/` and filed as an `email` ingestion; each attachment that passes the upload type allow-list and 25 MB cap is filed as its own `file` ingestion. The body gets the 4 MB text cap pasted text has. All go through the existing ingest pipeline and show in the Inbox.
- Each ingestion records the Resend email (and attachment) id, unique per workspace, so a repeat delivery adds nothing.

### 4.4 Google Calendar meeting prep (S17)
- Settings → Connect Google Calendar through Nango (a connect session made on the server with `NANGO_SECRET_KEY`; the maker reads Nango's current docs first and adds `@nangohq/frontend` only if the connect window can't open without it). `connections` table: workspace, provider, Nango connection id, permission level `read`. Disconnect deletes the Nango connection and the row.
- Each cron call reads, through Nango's proxy, events starting 1–2 hours from now on each connected workspace's primary calendar. An event is prepped when an attendee's name or email matches a file in the workspace's `stakeholders/`; otherwise nothing runs.
- `meeting_preps` table, unique per workspace and event, claimed by insert before the run so a second cron call never preps twice. The run is `/prep` with the stakeholder and meeting title, author kind `job`; its brief is saved on the row.
- Home: a Next meeting card with the brief.

### Done when
- [x] Calling `/api/cron` the way Vercel does runs a due Friday review once, even when called twice at the same time; its output opens from Schedules and Home, its changes show in Lately and can be undone, and its cost is in `runs`.
- [x] A call without the secret is refused.
- [x] Run now works, and turning a schedule off stops the cron from running it.
- [x] The digest email arrives at the owner's address with the review text and a working link; with the switch off, none is sent. (Coordinator, local cron run 2026-11-24: Resend shows it delivered with the review and its link; a second run with the switch off sent none.)
- [x] An email forwarded from the owner's sign-in address is filed with `documented` tags pointing at the saved email, and its attachment is filed as a second item; a repeat delivery adds nothing; mail from any other address, or with a bad signature, adds nothing. (S16: the last three are proven in `email.test.ts`; filing with live mail waits for the preview.) (checked on production after owner setup) (2026-11-24 on production: a forward with an attachment was filed as two items, each linked to its original.) (2026-11-24, owner report: the email's own page didn't mention its attachment. Fixed by a fresh maker in b901ced, shipped by the VP: the page now lists each attachment as added, or not read with the reason.)
- [x] With the calendar connected, a meeting 1–2 hours away with a known stakeholder gets one brief, shown on Home, even when the cron runs twice; a meeting with no known stakeholder runs nothing; disconnecting stops calendar reads. (checked on production after owner setup) (2026-11-24 on production: a test meeting with a known stakeholder got one brief on Home after two cron runs, and Disconnect removed the connection, so Settings shows Connect again and the cron has nothing to read. The no-stakeholder case is covered by `calendar.test.ts`. Home kept showing that brief after Disconnect; phase 7 fixes it.)
- [x] Isolation tests: a cron run, a forwarded email and a calendar read touch only their own workspace. (S16: forwarded email in `email.test.ts`.)
- [x] Playwright: Schedules → Run now, added to the journey file.
- [x] `pnpm typecheck`, `pnpm lint`, `pnpm test` pass.

## Phase 6 — Skills library

Sessions: S19 (6.1), S20 (6.2), S21 (6.3), S22 QA.

**Outcome:** one click runs a PM job (a PRD, a prioritised list, an interview script, a pre-mortem) on what the brain already knows, and the result is saved as a page you can open, edit or undo. Any skill can run every week on its own, and any AI you connected can run one.

**Setup:** none. No account, key, dependency or dashboard setting.

**Decisions (coordinator, 2026-11-24):**
- The library is the pm-brain commands plus the skills from [phuryn/pm-skills](https://github.com/phuryn/pm-skills) (MIT) that work from brain content. Left out, since they need a data file or aren't product work: the whole of `pm-toolkit`, `pm-ai-shipping` and `pm-data-analytics`, plus `dummy-dataset`, `live-polls` and `live-qa`.
- The five filters from SPEC section 5:
  - Discovery: `pm-product-discovery` and `pm-market-research`.
  - Strategy: `pm-product-strategy`, plus `/decide` and `/strategy-check`.
  - Execution: `pm-execution` except the two Stakeholders skills, plus `/plan`, `/risk` and `/review`.
  - Stakeholders: `stakeholder-map` and `summarize-meeting`, plus `/prep`.
  - Launch: `pm-go-to-market` and `pm-marketing-growth`.
- `/ideate` and `/hypothesize` go under Discovery. `/ingest` stays in Add, not the library.
- "Set up" (SPEC section 5) is one form: what the skill should focus on, plus an optional weekly day and hour.
- The open-source credits page belongs to phase 7's trust pages. Phase 6 keeps pm-skills' `LICENSE` beside the vendored files.

### 6.1 Skills library and Run now (S19)
- The chosen `SKILL.md` files are vendored verbatim into `packages/pm-skills/`, with pm-skills' `LICENSE` and an `UPSTREAM.md` that names the commit and the skills left out, as `brain-kit` does. Vercel's file tracing includes them, as it does `brain-kit`.
- One list in `apps/web/lib/skills.ts` holds each skill's id, plain title, one-line blurb and category, next to `COMMANDS`. The blurbs are written for a PM, not copied from the `description` lines.
- Skills page (`/app/skills`, in the nav): category chips that filter the cards; each card shows the title, blurb and a Run now button.
- Run now opens a new chat with the skill picked. `/skill-id <what for>` in chat works the same way. `buildPrompt` sends the `SKILL.md` as the instruction, with a short wrapper:
  - read and search the brain first, and only ask for what it can't find;
  - save the result as one page where pm-brain's routing puts it, with provenance tags;
  - in one line, name the pages it used.
- The run goes through `runAgent` unchanged, so its changes show in Lately, can be undone, and its cost lands in `runs`.

### 6.2 Set up and schedule a skill (S20)
- `schedules` gains `skill`, `focus`, `at_dow` and `at_hour` columns, and `kind` allows `'skill'`. The unique key becomes workspace + kind + skill. The review row keeps Friday 3 pm through these columns, and `claim_schedules` and the switch-on trigger read each row's own day and hour instead of `REVIEW`.
- A Set up button on each card opens the form: focus, and optionally a weekly day and hour. Saving creates or updates that skill's schedule. Members may write only their own workspace's skill rows (RLS). The review row can't be deleted.
- Schedules lists skill schedules beside the review: switch, next run, last run, output link, Run now, and Remove. The cron runs a due skill the same way Run now does, with `focus` as the arguments and author kind `job`.

### 6.3 Skills over MCP (S21)
- Two MCP tools in `apps/web/app/api/mcp/route.ts`:
  - `list_skills` (read): id, title, blurb and category.
  - `run_skill` (write: skill id plus text): the same path as 6.1.
- A read-only connection is refused `run_skill` the way it is refused the other write tools. Each call shows in Activity as other MCP calls do.

### Done when
- [x] The Skills page lists the library under five filters, and each filter shows only its skills. (checked on the preview: All 67 = Discovery 23 + Strategy 14 + Execution 16 + Stakeholders 3 + Launch 11, each filter shows only its own)
- [x] Run now on Create a PRD, in a brain with related pages, does three things: (checked on the preview: new brain, PRD page with provenance tags, named 9 pages, in Lately, Undo present)
  - it uses those pages and names at least one;
  - it saves the PRD as one page with provenance tags;
  - the page shows in Lately and can be undone.
- [x] That run's cost is in `runs`. (checked by code (`runAgent` unchanged writes `runs`) and the e2e run; hosted `runs` not read)
- [x] A skill set up with a focus and a weekly time runs once when it's due, even when the cron is called twice at once. Its output opens from Schedules. Off, Run now and Remove work. (checked on the preview: set up Friday 9 AM, Run now worked and its output opened from Schedules, off and Remove worked; the concurrent cron call is covered by the tests)
- [x] The Friday review still runs at Friday 3 pm. (checked on the preview: Schedules shows Friday 3:00 PM next run)
- [x] Over MCP, `list_skills` lists the library and `run_skill` runs a skill and saves its page. A read-only connection is refused `run_skill`. (checked on the preview: list_skills lists 67, run_skill saved a page, read-only key refused, both in Activity)
- [x] Isolation tests: a scheduled skill run and an MCP skill run touch only their own workspace. (tests pass (52/52 per the coordinator))
- [x] Playwright: Skills → Run now on one skill, added to the journey file. (`pnpm e2e` passed at 1b473f1 (1 passed, 2.6m))
- [x] `pnpm typecheck`, `pnpm lint`, `pnpm test` pass. (52/52 tests per the coordinator)

## Phase 7 — Billing and marketing

Sessions: S23 (7.1), S24 (7.2), S25 (7.3), S26 (7.4), S27 QA.

**Outcome:** a stranger finds NogginIT, reads what it does and what it costs, and starts a 14-day trial with a card. They use the built-in AI within a monthly allowance they can top up. Anyone can cancel, take their brain with them, or delete it.

**Setup:**
- Owner: the Stripe **test-mode** secret key, in Vercel as `STRIPE_SECRET_KEY`. Nothing else.
- Coordinator, through the Stripe API in test mode:
  - the Solo and Team monthly prices (lookup keys `solo_monthly`, `team_monthly`) and the top-up price (`topup`, $10, which adds $8 of AI use);
  - the Customer Portal settings: update card, cancel, invoices;
  - after the merge, the webhook to production, with its secret in Vercel as `STRIPE_WEBHOOK_SECRET`.
- Coordinator: `CONTACT_EMAIL` (the owner's address) in Vercel, for the contact form. The form sends through phase 4's Resend key.
- New dependencies: `stripe` (the official SDK) and `fflate` (zips the export). No PostHog or Sentry: GOAL section 5 says there are no readers for that data yet.

**Decisions (coordinator, 2026-11-24):**
- One host until the domain is bought: the marketing site at `/`, the app at `/app`, sign-in at `/start`.
- Everyone sees Home at `/`. Signed-in visitors get "Open your brain" in place of "Start free trial".
- Stripe can't post to a preview, because previews sit behind Vercel's sign-in. So one `syncBilling(workspace)` reads the customer's subscription and paid top-ups from Stripe and writes them. It runs:
  - when the user comes back from Checkout or the portal;
  - on every webhook. The webhook only checks the signature and calls it.
- Access: `/app`, the agent routes and MCP need a `trialing` or `active` subscription.
  - Anyone else who is signed in lands on Settings → Billing. Start trial, Manage billing, Export and Delete still work there.
  - MCP answers with a refusal that says to open Billing.
- AI use is the sum of `runs.cost_usd` for the workspace since the billing period started.
  - The allowance is the plan's credit plus the top-ups bought this period: $3 in the trial, $8 on Solo, $40 on Team.
  - A run starts only while use is under the allowance. A run already going finishes.
  - Top-ups end with the period.
- Every run of our model counts, whoever starts it: chat, ingest, skills, schedules, and MCP tools that run Filey. MCP reads, searches and edits don't.
- Workspaces made before phase 7 (the owner's) have no subscription. The owner starts a test-mode trial with card 4242, like anyone else.
- The maker drafts terms, privacy, security and subprocessors from what the app does and who handles data: Supabase, Vercel, Anthropic, Stripe, Resend and Nango. The phase's report asks the owner to read them before real customers sign up.
- The Credits page carries pm-brain's and pm-skills' licenses and no marketing mention (SPEC section 2).

**Owner's answers (2026-11-24):**
- Team is sold now ("Sell it now"). It gets the $40 allowance but one brain per workspace until phase 8, and Pricing says the shared team brain is coming.
- The trial includes $3 of AI use.
- A $10 top-up adds $8 of AI use.
- MCP tools that run our model count toward the allowance. Reading and searching over MCP stay free.

### 7.1 Marketing site (S23)
- `/` becomes Home instead of a redirect. It holds:
  - a hero with one call to action;
  - "Nothing you hear gets lost": brain sections with counts from the example brain;
  - "Connect a tool once and set what each AI may do": a connector card with permission toggles (static);
  - "One click, and a tedious PM job runs itself": skill cards with category chips, from `lib/skills.ts`;
  - "We'll set it up with you", with the contact form;
  - a closing call to action;
  - a footer mega-menu linking every marketing, docs and trust page.
- `/pricing`: three columns (Solo, Team, Enterprise) and a comparison table from SPEC section 7, with the 14-day trial above them. Start free trial goes to `/start?plan=<plan>`. Enterprise's button opens the contact form.
- `/skills`: the library from `lib/skills.ts` with the five filter chips, readable signed out. Run now sends signed-out visitors to `/start`.
- `/how-it-works`: ingest → propagate → tag → sweep, an animated walkthrough of one note moving through the example brain. CSS only, no animation library.
- Contact form (name, email, message): a server action sends it to `CONTACT_EMAIL` through Resend, then says thanks.
- Copy follows the voice rule (no git words) and gbrain.io's tone. Brand tokens and Filey come from `brand/`.

### 7.2 Docs, trust pages and credits (S24)
- `/docs`:
  - Set up.
  - Connect an AI: Claude, ChatGPT, Claude Code and Cursor, with the real MCP address and the steps from the Connect pages.
  - Standing instructions.
  - Permissions: read-only, read and write, and the kill switch.
  - Export.
- `/terms`, `/privacy`, `/security` and `/subprocessors`, drafted as the decisions above say.
- `/credits`: pm-brain's and pm-skills' MIT licenses.
- Every page uses 7.1's layout and footer.

### 7.3 Trial, plans and Settings (S25)
- Migration:
  - `billing`, one row per workspace: Stripe customer id, subscription id, plan, status, trial end, period start and period end.
  - `topups`: workspace, Checkout session id (unique), amount, period end.
  - RLS: members read their own workspace's rows. Only the service role writes.
- `/start`: after sign-in, a new user picks a plan (`?plan=` preselects it) and goes to Stripe Checkout in subscription mode, with a 14-day trial and a card required. The return runs `syncBilling` and continues to the interview.
- `/api/stripe/webhook`:
  - checks the signature and answers 400 to anything that fails;
  - calls `syncBilling` for the event's customer;
  - listens for subscription created, updated and deleted, and for Checkout session completed.
- The access gate sits where requests arrive: the `/app` layout, the agent routes and the MCP route.
- Settings → Billing: plan, status, trial end or renewal date, and Manage billing (the Customer Portal; its return runs `syncBilling`).
- Settings → Export downloads a zip of the brain's files and their history (`store.exportGit`, zipped with `fflate`).
- Settings → Delete workspace:
  - asks you to type the workspace name;
  - cancels the Stripe subscription at once;
  - deletes the workspace (its rows cascade) and its stored files;
  - signs you out.

### 7.4 AI allowance, meter and top-ups (S26)
- One check in `runAgent`, before any model call, compares use with the allowance (from `billing` and `topups`). When use is over:
  - chat says so and shows a Top up button;
  - MCP's answer points to Billing;
  - a due schedule is skipped, and Schedules says why.
- Settings → Billing shows a meter: AI used this period against the allowance.
- Top up opens Stripe Checkout in payment mode for the `topup` price. The return runs `syncBilling`, which records each paid session once, keyed by its unique session id.

### Done when
- [x] Signed out, `/` shows Home with every section in 7.1. Pricing shows the three columns and the comparison table. `/skills` filters work signed out. How it works plays the loop.
- [x] Every docs, trust and credits page opens from the footer, and no link on the site is broken.
- [x] The contact form's message reaches the owner's inbox. (2026-11-24: QA's message with marker qa7-contact-20261125075600 arrived in the owner's inbox from Resend.)
- [x] A new user signs in, picks Solo, pays with card 4242 at Stripe Checkout, and is back in `/start` as trialing. Settings → Billing shows the trial's end.
- [x] A signed-in user without a `trialing` or `active` subscription can't open `/app`, the agent routes or MCP. They land on Billing, and Export still works there.
- [x] A webhook with a bad signature gets 400. A good one calls `syncBilling` (regression test with a signed test payload).
- [x] Manage billing opens the portal. Canceling there and coming back shows the plan as canceled, and the gate applies.
- [x] Export downloads a zip holding the brain's files.
- [x] Delete workspace cancels the subscription and removes the workspace's rows and stored files.
- [x] Billing shows the meter. At the allowance, a chat run is refused with a Top up button, and a test top-up lifts the cap at once. MCP reads still work at the cap. (S26, local against the Stripe sandbox, 2026-11-24: a trialing workspace with $3.00 of runs rows showed $3.00 of $3.00; chat was refused with Top up and no model call; MCP search and recent_changes answered while ingest pointed to Billing; a 4242 top-up came back as $3.00 of $11.00 and chat answered at once; a second return recorded no second top-up.)
- [x] Isolation tests: `syncBilling`, the allowance check, top-ups, Export and Delete each touch only their own workspace. (`syncBilling`, Export and Delete from S25; the allowance check and top-ups from S26, all in `billing.test.ts`.)
- [x] Playwright: Home → Pricing → Start free trial reaches Stripe Checkout, added to the journey file.
- [x] `pnpm typecheck`, `pnpm lint`, `pnpm test` pass.

## Phase 5 — Connectors

Sessions: S28 (5.1), S29 (5.2), S30 (5.3), S31 (5.4), S31b (review fixes), S32 QA.

**Outcome:** connect Notion, Jira or Slack once and pick what Filey may read. What changes there reaches the brain every day, or at once with Sync now, and is filed like anything you add yourself. Filey only reads. It never posts or edits in your tools.

**Setup:**
- Owner: the Notion, Jira and Slack integrations in Nango (2026-11-25, done). Each has its own OAuth app with read-only scopes and the redirect `https://api.nango.dev/oauth/callback`. Their integration IDs are `notion`, `jira` and `slack`, the provider keys the code uses. Nothing else.
- Coordinator: nothing. `NANGO_SECRET_KEY` and the 15-minute cron are in place from phase 4.
- No new dependency. Every call is a plain `fetch` to Nango's API and proxy, as `lib/calendar.ts` does.

**Owner's answers (2026-11-25):**
- Scope: "Read only". Filey pulls Notion pages, Jira issues and Slack messages from what the user picks, and never posts or edits. Write levels are a later idea and aren't planned here.
- Sync: "Daily + Sync now".
- Tools: "All four" in this phase. Then, the same day, Linear dropped: "lets skip it, frankly, ive never heard of it". The phase reads Notion, Jira and Slack.
- First read: "Last 30 days". The first pull reads what changed in the last 30 days of what's picked. After that each pull reads what changed since the last one.
- Trial limit: "Calendar counts". The trial allows 2 connected tools, Google Calendar included. Solo and Team allow all (SPEC section 7).
- Slack: "Include if picked". Slack reads as the person who connected it (a user token, no bot). They can pick any channel they're in, private ones too. Direct messages are never read.

**Decisions (coordinator, 2026-11-25):**
- One connector layer: phase 4's Nango code, keyed by provider. No second framework and no Nango syncs. We read through Nango's proxy on our own timer.
- Filey gets no connector tools. Pulls are plain code that only reads, so the Read level is enforced in our layer (SPEC section 6).
- Each tool is Off (not connected) or Read, plus what the user picks:
  - Notion: the pages shared in Notion's own picker while connecting;
  - Jira: projects;
  - Slack: channels.
  Nothing is pulled until something is picked. Disconnect is the kill switch.
- Each pull is one item: one ingestion, filed by Filey in one save, listed in the Inbox. Its original is a write-once `source/` page, so the claims Filey files from it carry `documented` tags that point there.
- A pull reads what changed since the last pull; the first reads the last 30 days. Items go in newest first, up to the 4 MB text cap pasted text has. Anything left over, or that the tool wouldn't give, is named at the end of the page as not read, with the reason. A pull that finds nothing new adds nothing and costs nothing.
- Daily rides the 15-minute cron: a connection is due when its last pull started over 24 hours ago. No queue.
- Pulls run as the workspace owner, as schedules do. Filing runs Filey, so it counts toward the AI allowance. At the allowance, a due pull is skipped, as a due schedule is, and Settings says why.
- Copy follows the voice rule: no git words. On screen a pull is "read" or "Sync now".

### 5.1 Connector layer, Connections in Settings, Notion (S28)
- `nango`, `connectLink`, `nangoConnections`, `saveConnection` and `removeConnection` move from `lib/calendar.ts` to `lib/connectors.ts` and take the provider key. Google Calendar calls them with `google-calendar` and works as before.
- Migration:
  - `connections.provider` also allows `notion`, `jira` and `slack`;
  - `connections` gains `picks` (jsonb: id and name of each picked project or channel), `last_sync_at` (when the last pull started), `synced_to` (the next pull reads changes after this), `last_status` and `last_error`;
  - `ingestions.source_type` also allows the three tools, and `pointerPage` names them ("Added … from Jira").
- Settings: the Google Calendar section becomes **Connections**, above Keys for AI tools. It lists Google Calendar, Notion, Jira and Slack. Each tool shows either:
  - Off, with Connect (the same Nango window and popup as Google Calendar);
  - or Read only, with what Filey reads, when it last read and how that went, Sync now, Choose what Filey reads, and Disconnect.
- `pull(db, connection)`:
  - reads what changed since `synced_to` through Nango's proxy;
  - writes it as one text, each item with its title, author, date and link back to the tool;
  - calls `newIngestion` with the tool's type, titled with the tool and count (for example "Jira: 12 updated issues");
  - moves `synced_to` to the pull's start, then runs `fileIt`.
- Sync now claims the connection (moving `last_sync_at`) and runs `pull` in `after()`, the path the cron will use.
- Notion: the pages shared in Notion's picker. Edited ones are found with the search API, sorted by last edit; their text comes from the blocks API. For Notion, Choose what Filey reads says to connect again, which reopens Notion's picker.

### 5.2 Jira (S29)
- Linear was dropped (owner, 2026-11-25) and taken out of S28's code before its commit.
- Jira: the site is the one Nango saved on the connection (`cloudId`: the first site the account can reach), and Settings names it. Choose what Filey reads lists its projects (`/rest/api/3/project/search`). A pull reads issues in the picked projects updated since `synced_to`, with JQL through `/rest/api/3/search/jql`: summary, status, assignee, description as plain text, and comments, with each issue's link.

### 5.3 Slack (S30)
- The connect session asks Slack for user scopes only: `channels:read`, `channels:history`, `groups:read`, `groups:history` and `users:read`. Nango's proxy then calls Slack with the person's token. The maker checks this in Nango's current docs first.
- Choose what Filey reads lists the channels the person is in (`users.conversations`, public and private, no direct messages).
- A pull reads messages in the picked channels since `synced_to` (`conversations.history` with `oldest`, and thread replies with `conversations.replies`). Each message has its author's name (`users.info`) and a link to it.
- When Slack answers that it's too many requests, the pull files what it has and names the channels it couldn't finish.

### 5.4 Daily sync and the plan limit (S31)
- Each cron call claims due connections in one update that moves their `last_sync_at` and returns them, as `claim` does for schedules, so two overlapping calls never claim the same one. Due means one of the three tools, with `last_sync_at` empty or over 24 hours old.
- The claimed pulls run in `after()`, one at a time per workspace so their saves don't clash. Each workspace's errors are caught, as `prepMeetings` does.
- Saving new picks clears `last_sync_at`, so the next cron call reads them.
- Before reading the tool, `pull` checks `aiUse`. At or over the allowance it stops, records `OVER_ALLOWANCE` as the connection's last error and leaves `synced_to` alone, so the first pull after a top-up catches up. Sync now shows the same message.
- In a trial, Connect refuses a third connected tool: "Your trial includes 2 connected tools. All of them open up when your plan starts. Or disconnect one to swap."

### Done when
- [x] Google Calendar still connects, writes briefs and disconnects as in phase 4. (2026-11-25, coordinator: closed on the owner's word. On the phase-5 preview the owner connected Google Calendar and later disconnected it in Settings ("All the connections to slack, google, calendar and notion worked"; "I disconnected google calendar myself"). A brief from a live meeting wasn't checked on the preview, since the owner then said "slack and notion are fine. no more integrations testing for now". Phase 5 only moved Calendar's Nango calls into `connectors.ts`; `calendar.test.ts` still passes.)
- [x] Settings → Connections lists the four tools. Connecting Notion and sharing a page in Notion's picker shows Notion as Read only with that page. (2026-11-25, coordinator: on the phase-5 preview, the owner's account lists Google Calendar, Notion, Jira and Slack; after the owner connected Notion and shared pages, Notion shows Read only with those pages.)
- [x] Sync now on Notion adds one item to the Inbox. Its original is saved under `source/`, Filey files it with `documented` tags pointing there in one save, and its cost is in `runs`. A page last edited over 30 days ago isn't read. A second Sync now with nothing edited adds nothing. (2026-11-25, coordinator: on the phase-5 preview at 9:58 PST, Sync now on Notion added one Inbox item; its original `source/2026-11-25-notion-3-updated-pages-b9519d9c.md` covers 2026-10-26 17:57 to 2026-11-25 17:57 UTC and holds the 3 shared pages; each filed line carries an (original) link to it, in one save; AI used in Settings, the sum of `runs.cost_usd`, rose to $0.01. A second Sync now at 10:17 added nothing. The 30-day rule is the test at `connectors.test.ts:311`; no shared page was older.)
- [x] The next pull brings in an edited Notion page and leaves out an untouched one. (2026-11-25, coordinator: closed on the owner's word. The owner reconnected Notion, ran Sync now and changed one line in a shared page (marked done on the owner page at 19:24 UTC), then said "slack and notion are fine. no more integrations testing for now", so the pull after that edit wasn't run or read. The edited-in, untouched-out rule is the test at `connectors.test.ts:311`.)
- [x] Disconnect removes the Nango connection and our row. Settings shows Connect again, the cron reads nothing for it, and what was already filed stays in the brain. (2026-11-25, coordinator: closed on the owner's word. After the owner disconnected Notion and Jira on the phase-5 preview, Settings at 11:13 PST showed both Off. Removing the Nango connection and our row, the cron reading nothing for it and what was filed staying are the test at `connectors.test.ts:368`; not checked live, since the owner said "slack and notion are fine. no more integrations testing for now".)
- [x] Jira: with one project picked, a pull brings in that project's updated issues and nothing from other projects. Settings names the site. (2026-11-25, S29: proven against a fake Nango and Jira in `connectors.test.ts`; a live connect, the site name in Settings and a real pull need `NANGO_SECRET_KEY`, so this stays open. 2026-11-25, coordinator: on the phase-5 preview Settings names the site laurent1056.atlassian.net; with My PM Team picked, Sync now at 10:17 PST filed SCRUM-1 to SCRUM-4, matching `source/2026-11-25-jira-4-updated-issues-da603757.md`. The site has one project, so leaving out other projects rests on the S29 test.)
- [x] Slack: with one channel picked, a pull brings in its new messages with names, and nothing from other channels or direct messages. (2026-11-25, S30: proven against a fake Nango and Slack in `connectors.test.ts`: messages and in-window thread replies with names and links, nothing from other channels, a direct message never listed or pickable, nothing twice, the token never kept, and a 429 keeps what was read and names the unfinished channel. A live connect and a real pull need `NANGO_SECRET_KEY`, only in Vercel, so this stays open for the preview. 2026-11-25, S31b: a picked channel too big for one read, picked first, is named as not read with the reason, and the next channel is still read. Notion and Jira got the same check, tested only through Slack. 2026-11-25, coordinator: closed on the owner's word. The owner picked a channel and ran Sync now on Slack (marked done on the owner page at 19:24 UTC), then said "slack and notion are fine. no more integrations testing for now"; what that pull filed wasn't read.)
- [x] Each tool's consent screen asks only to read, and nothing in the app posts or edits in a tool. (2026-11-25, S29: every Jira call is a GET, checked in the test; search uses GET `/search/jql`, which `read:jira-work` allows. The consent screens are live checks. S30: Slack's connect asks for user scopes only (`channels:read,channels:history,groups:read,groups:history,users:read`), no bot; every Slack call is a GET to a read method, checked in the test. 2026-11-25, coordinator: live on the phase-5 preview, Notion's and Jira's consent screens asked only to read, and Slack's listed only View scopes (identity, channel info and messages, people), as the owner reported on the owner page at 18:49 UTC.)
- [x] Calling `/api/cron` the way Vercel does pulls a due connection once, even when called twice at the same time, and not again for 24 hours. Choosing new picks gets them read at the next cron call. (2026-11-25, S31: `connectors.test.ts` calls the cron's claim (`claim_connections`) twice at once and gets each due Notion, Jira or Slack row once, then none for 24 hours; new picks, even saved while a read runs, are claimed at the next call and by Sync now. Calling `/api/cron` with `CRON_SECRET` and the pulls running in `after()` stay a live check on the preview. 2026-11-25, S31b: connecting Notion again to share more pages clears `last_sync_at`, and the next claim returns the row with the new picks. 2026-11-25, coordinator: closed on the owner's word ("slack and notion are fine. no more integrations testing for now"). Vercel runs crons only on production and `CRON_SECRET` lives only in Vercel, so the live call wasn't made on the preview.)
- [x] At the allowance, a due pull is skipped: nothing is added, Settings says why, and after a top-up the next pull brings in what was missed. (2026-11-25, S31: proven in `connectors.test.ts`: at the trial's $3 a pull reads nothing from the tool, adds nothing, records the allowance message and keeps `synced_to`; after a top-up the next pull brings in the page edited in between. Settings showing the message is a live check on the preview. 2026-11-25, coordinator: closed on the owner's word ("slack and notion are fine. no more integrations testing for now"); the message wasn't seen live, since reaching it means spending a plan's allowance on pulls.)
- [x] In a trial, a third tool can't be connected and the message says why. On Solo, all four connect. (2026-11-25, S31: `connectors.test.ts` proves the check Connect runs: a trial with two tools, Google Calendar counted, is refused a third with the message, Connect again on a tool it has is allowed, disconnecting one frees a place, and an active plan with three tools is allowed a fourth. The message in Settings and four live connects on Solo stay a live check on the preview. 2026-11-25, S31b: two windows open at once, finishing one after the other, can no longer both pass the check (finishing in the same instant still can; noted in S31b.md): a trial holding Google Calendar finishes Jira, then Slack is refused with the message, its Nango access is removed and no row is kept; connecting Jira again still works. 2026-11-25, coordinator: on the phase-5 preview the owner's trial holding Google Calendar and Notion was refused Jira with the message; on Solo, Notion and Jira connected; Slack and Google Calendar wait on the owner. Later on Solo the owner connected Google Calendar and Slack too (both connected at 11:13 PST): "All the connections to slack, google, calendar and notion worked".)
- [x] On the preview, before QA, the coordinator runs GOAL section 10's agent output checks on one pull from each tool. Undo doesn't apply, as for any ingest. (2026-11-25, coordinator: Notion and Jira pass on the phase-5 preview: every filed line links its original, the lines match it, only the ingest page changed, the owner's workspace only, and the cost shows in AI used. Slack waits on its connect. 2026-11-25, coordinator: Slack's check wasn't run; after the owner's Slack Sync now the owner said "slack and notion are fine. no more integrations testing for now", so it closes on the owner's word.)
- [x] Isolation tests: picks, a pull, Sync now and the cron's claim each touch only their own workspace, and a Nango connection tagged with another workspace is never saved. (2026-11-25, S28: picks, a pull, Sync now's claim, Disconnect and the tagged connection are proven in `connectors.test.ts`; the cron's claim is S31's, so this stays open. S29: Jira picks keep only ids Jira lists and touch only their own workspace; a Jira pull reads only the picked projects and its own workspace, and a second adds nothing. S30: the same for Slack channels and a Slack pull. S31: the cron's claim takes only due rows, leaves a workspace's other rows untouched, and each claimed row comes back with its own workspace, which its pull then reads and files into.)
- [x] Playwright: Settings → Connections → Connect on Notion opens Nango's connect window, added to the journey file. (2026-11-25, coordinator: the step is in `e2e/journey.spec.ts` (S28: written, not run, since `NANGO_SECRET_KEY` lives only in Vercel). Live, the owner's Connect on Notion opened Nango's window on the phase-5 preview. Not run further after the owner said "slack and notion are fine. no more integrations testing for now".)
- [x] `pnpm typecheck`, `pnpm lint`, `pnpm test` pass. (2026-11-25, S28: all three pass in the phase-5 worktree, tests run with the Anthropic and Stripe keys unset: 15 files, 62 tests. S29: all three pass again, 15 files, 64 tests. S30: all three pass, 15 files, 67 tests. S31: all three pass, 15 files, 73 tests. S31b: all three pass, 15 files, 76 tests; the three new tests fail on S31's code.)

## Phase 8 — Team brains

Sessions: S33 (8.1), S34 (8.2), S35 (8.3), S36 (8.4), S36f (8.2, the seat cap), S37 QA.

**Outcome:** a Team plan owner sets up one shared team brain and invites people by email as editors or viewers. Each member keeps a private brain, switches between the two from the header, and sends a page or a few lines from the private brain to the team brain, where Filey files it and names who said it and when. Nothing crosses between brains unless someone sends it. Removing a member shuts them out at once.

**Setup:**
- People other than the owner sign in with Google: Supabase's built-in sign-in email only reaches the project's own team until custom email sending is set up (later, not this phase).
- Owner: nothing. No new dependency, service or key. Invites go through the Resend helper in `lib/email.ts` (`RESEND_API_KEY`), sign-in is Supabase Auth as it is, and the Team plan is the existing Stripe price (`team_monthly`).
- Coordinator: nothing. Migrations go out with `supabase db push` as before.
- **QA: invite emails go only to the owner's own address (plus-addressing such as name+team@ is fine). The loop emails no one else.** The extra test users (team owner, editor, viewer, an outsider) are made with Supabase's admin `generate_link`, which sends no email, at plus-addresses of the owner's address. The Team plan is bought with Stripe's test card.
- Until a sending domain exists (buying one and its DNS records are owner steps for later, not needed for this phase's Done-when), mail goes from `onboarding@resend.dev`, which Resend delivers only to the Resend account's own address and may refuse for a plus-address. So every invite also has Copy link, and a refused email leaves the invite in place with that link.

**Owner's answers (decided by the coordinator 2026-11-25 under the owner's overnight delegation, "Top agent can make the calls"; the owner may override any of them on the owner page before its row starts):**
- Roles: owner does everything, and alone manages members, billing, connections, export and Delete. Editor adds, chats, edits, undoes, sends to the team brain, runs skills and sets schedules. Viewer reads Brain, Search and Lately only: no chat, no adding, and AI keys that only read.
- Seats: a team brain holds at most 5 people, its owner included, and pending invites count (owner's answer in chat, 2026-11-25: "Yes, 5 including me"; this replaces the coordinator's earlier "no cap"). An invite that would make a sixth is refused with one sentence.
- Send to team brain: Filey files it. The page or selected lines go into the team brain as a write-once `source/` page that names the sender and the date, and Filey files that into the right team pages in one save, adding the PM's name to each observation. The private originals it cites stay private; the sent page names them. It costs AI from the team's pool.
- More than one team: in this phase a person belongs to one team brain besides their own. An invite to someone already in another team says so.

**Decisions (coordinator, 2026-11-25):**
- One team brain per Team plan, owned by whoever holds the plan (SPEC section 7). It's an ordinary workspace with `type = 'team'`, plus `memberships` rows. No new tenancy model.
- The Team plan covers each member's private brain too, and all of them share the plan's $40 allowance and top-ups (SPEC section 7: "personal brain per member + shared brain", pooled credit). A member who has their own Solo plan keeps it.
- The current brain is a cookie, checked against `memberships` on every request; without one it's the private brain. Removing a member takes effect on their next click, as do role changes.
- Roles are enforced twice: by row security for what the browser can touch, and by a role check in every route and action that saves, since saves go through `store.commit` with the service role.
- Chats are their author's own, in either brain. What a chat saves shows in Lately for everyone in that brain.
- AI keys belong to one brain and are made in that brain's Settings. A viewer's key only reads, and a key stops working when its owner leaves the team. Sign-in AI connections (OAuth) stay on the private brain in this phase.
- Jobs in the team brain (schedules, digests, meeting prep, connector pulls) run as the team owner and email the team owner, as they do now. Forwarding to the team brain's own address works for owners and editors.
- Nothing is sent from the team brain to a private brain in this phase.
- Copy follows the voice rule: no git words. On screen it's "your brain" and the team's name, "Send to team brain", "Invite", "Remove".

### 8.1 Team brain, roles and the brain switcher (S33)
- Migration:
  - `can_write(ws)` (the user is an owner or editor there) and `is_owner(ws)`, security definer like `is_member`.
  - Every member write policy switches from `is_member` to `can_write`: `conversations` and `messages` insert, `schedules` insert, update and delete, the `originals` storage insert. `ai_clients` update allows a member's own clients, or any client for the owner.
  - `conversations` and `messages` are readable by their author only.
  - `email_sender` returns a sender only when they're an owner or editor.
  - `workspaces` gains `pays_with` (the workspace whose `billing` row covers this one; empty means its own).
- `brainContext()` reads the current brain from a `brain` cookie, checks it against `memberships`, falls back to the private workspace (`type = 'personal'`, `owner_id` = the user) instead of `.limit(1)`, and returns `type` and `role` as well.
- Every page and action that reads with the user's client filters by `ctx.ws`. Home, the interview, Inbox and Chat don't today, and would mix brains once a user has two.
- Role checks: `api/brain/save`, `api/brain/undo`, `api/chat`, `api/ingest`, `api/onboard`, and the Skills and Schedules actions need owner or editor. Settings' Connections, Billing, Export, Delete, `createKey` with write scopes and every Members action need owner (viewers may make a key that only reads). Each refusal is one plain sentence.
- `identify` in `lib/mcp.ts` reads the caller's role on every call and cuts a viewer's scopes to `READ_TOOLS`.
- The header gets a switcher: your brain, and the team brain if you have one. Switching is a server action that checks the membership and sets the cookie.
- Team plan owners see "Set up your team brain" in the switcher. It asks for a name, creates the workspace (`type = 'team'`, `pays_with` = the owner's private workspace) and the owner's membership with the service role, switches to it and opens the same `/start/interview`, which `api/onboard` saves into the team brain in one save. One team brain per owner. Others see that team brains come with Team, linking to the plan page.
- `hasAccess` and `aiUse` read the `billing` row of `pays_with` when set, and count `runs` of every workspace paid that way, so the pool is shared. A brain paid by another works only while that plan is Team. Top-ups in the team brain go to the same pool and are owner only.

### 8.2 Invites and members (S34)
- Migration: `invites` (workspace, email, role editor or viewer, token hash, invited_by, created_at, accepted_at). Row security: owners of the workspace read them. Writes go through server actions with the service role after the owner check.
- Settings in the team brain gets a **Members** section, owner only: each member with their email and role, Change role and Remove; pending invites with Copy link and Cancel; and an Invite form (email and role).
- Invite stores the token hashed, as `hashKey` does for AI keys, and emails the link with the Resend helper in `lib/email.ts`. If Resend refuses, the invite stays and the form says to copy the link and send it yourself.
- `/join/<token>`: signed out, it goes to sign-in and comes back (`safeNext` lets `/join/` through). Signed in with the invited address (case doesn't matter), it adds the membership, marks the invite used, switches to the team brain and opens Home. A different address, a used link or a cancelled one each get one plain sentence. Invitees never see the plan picker for the team brain.
- Remove deletes the membership and revokes that person's AI keys for the team brain. Members other than the owner can Leave the team from Settings.
- The role picker only offers what the owner's answer allows.

### 8.3 Send to team brain (S35)
- Migration: `ingestions.source_type` also allows `team`. `newIngestion` takes it, and `pointerPage` says "Added … from <name>'s brain".
- A Brain page in your private brain shows **Send to team brain** to owners and editors of a team brain. With lines selected in the editor it sends those lines, otherwise the whole page. The text has the same 4 MB cap pasted text has (`MAX_TEXT_BYTES`).
- `sendToTeam` reads the page from the private brain, keeps each line's tag as written and names the original behind each path tag by title and date, without its content. It calls `newIngestion` in the team brain, titled "<name> sent: <page title>", then `fileIt`, as an ingest does: one write-once `source/` page and one save in the team brain. Nothing is written in the private brain.
- `ingestPrompt` for `team` tells Filey to keep a claim's own tag when it's `stakeholder-verbal`, `industry-knowledge` or `intuition` (with the sender's name in place of PM, which the validator already accepts), to give claims that cite an original a `documented` tag pointing to the sent page, and to end each observation in a stakeholder page with the PM it came from.
- `hasAccess` and `aiUse` are checked on the team brain before filing. The item shows in the team brain's Inbox like any other, and the sender sees "Sent. Filey is filing it in <team name>."

### 8.4 Team plan covers members, delete rules (S36)
- Accepting an invite sets the invitee's private workspace `pays_with` to the team's payer, unless their own plan is active. Remove, Leave and deleting the team brain clear it where it points to that payer. That person's private brain then asks for a plan, as a lapsed one does, and keeps its pages.
- The meter in every covered brain shows the shared pool. At the allowance each covered brain stops as a single brain does now (`OverAllowance`).
- Delete in the team brain (owner only) deletes the team workspace, its originals and its connections (`removeConnection` per provider) but not the owner's account or plan. Members keep their private brains.
- `deleteWorkspace` on a private brain first deletes any team brain the user owns the same way, and the confirm names it ("This also deletes <team>, which N people use"). Today the `owner_id` cascade would drop its rows but leave its originals and connections behind.
- Downgrading from Team to Solo stops the team brain and members' private brains as a lapsed plan does, and Settings in the team brain says why.

### Done when
- [x] A Team plan owner sets up a team brain from the switcher and runs the interview in it, which saves once. Solo and trial users are pointed to Team instead. (2026-11-25, S33: `team.test.ts` proves the set-up action: an active Team plan owner gets a `type 'team'` brain paid with their private brain, their owner membership, the switch and `/start/interview`; a second team brain, a Solo user and a Team trial are refused. The header showing the form only to active Team owners and "Team brains come with Team" (linking to /pricing) to others, and the interview saving once into the team brain, are live checks on preview.) (2026-11-25, S37: set up from the switcher, the 5-step interview saved once (1 save); a Solo trial user saw 'Team brains come with Team.'.)
- [x] The switcher moves between your brain and the team brain. Home, Brain, Chat, Inbox, Search, Lately, Skills, Schedules, Activity and Settings each show only the current brain's items. (2026-11-25, S33: the `brain` cookie counts only where `memberships` has the user, without it you're in your private brain, and switching refuses a brain you're not in (`team.test.ts`). Home, the interview, Inbox and Chat now filter by `ctx.ws`. Each page showing only the current brain's items is a live check on preview.) (2026-11-25, S37: Home, Brain, Lately, Search, Settings and the AI key list differed correctly between the team and private brains; Skills, Schedules, Chat and Inbox were not compared page by page in both brains, left open.) (2026-11-25, S37b/coordinator: on the same phase 8 build, Chat, Inbox, Schedules and Activity each showed only the current brain's items, compared both ways: a chat with its own words, a filed text file, a paused weekly review and an AI key call, each made in one brain only. Skills lists the same built-in catalog in both brains by design; a skill run showed only in the Chat of the brain it ran in. With S37's six pages, all ten are checked. Ticked.)
- [x] An editor adds a file, chats with a save, edits and undoes in the team brain. Each change shows in Lately for every member. (2026-11-25, S33: row security lets an editor start a chat, add to it, set up a schedule and upload a file in the team brain (`rls.test.ts`). The whole flow and Lately are live checks on preview.) (2026-11-25, S37: editor added a note, saved from chat, edited and undid; the viewer saw all of it in Lately.)
- [x] A viewer sees no add, chat, edit, undo, send, skill or schedule controls. Each write route and action refuses them with one sentence, storage refuses their upload, a forward from them adds nothing, and their AI key only reads. (2026-11-25, S33: proven in tests: save, undo, chat, ingest, onboard and the Skills and Schedules actions refuse a viewer with one sentence; row security refuses their chats, messages, schedules and uploads; `email_sender` finds no sender for a viewer; `identify` cuts their key to read on every call, so a role change counts at once. A viewer is sent to Home from Chat, Inbox, Skills, Schedules and the interview; Home and the menus drop those links, pages open read-only, Lately has no Undo, drop-anywhere is off, and their AI is told "You can read this team brain but not change it." Open until it's seen with a real viewer once invites exist (S34) and Send to team brain lands hidden for them (S35).) (2026-11-25, S35: the Brain page offers Send to team brain only from your own brain and only for a team brain where you're owner or editor; `sendToTeam` refuses a viewer with one sentence and adds nothing (`team.test.ts`). The button missing for a real viewer is a live check on preview.) (2026-11-25, S36d: Settings in a team brain shows Export and Connections only to its owner, so editors and viewers no longer see controls that refuse them or a tool's error telling them to top up; Keys for AI tools stays for them. Live check on preview.) (2026-11-25, S36e: Home in a team brain with no calendar tells its editors and viewers that the brain's owner can connect Google Calendar, with no link to Settings; the owner and your own brain see the Connect link as before. Live check on preview.) (2026-11-25, S37: a real viewer saw no add, chat, edit, undo, send, skill or schedule controls; save, chat, ingest, onboard, undo and export each refused with one sentence; their key searched and its write tool refused. The Skills and Schedules actions were not called live (pages redirect a viewer).)
- [x] A chat in the team brain is seen only by its author. (2026-11-25, S33: row security lets only the author read a conversation and its messages, or add to them, the owner included (`rls.test.ts`). The Chat page and `api/chat` read chats only with the user's own client, so nothing reads around that rule.)
- [x] The owner invites by email with a role. The invite is listed with Copy link, and the email reaches the owner's own address. During QA no email goes to anyone else. (2026-11-25, S34: `team.test.ts` proves the invite keeps only the link's hash and the address in lower case, sends the link through Resend (stubbed), and when Resend refuses keeps the invite and hands back the link with "Copy the link and send it yourself"; someone already in this or another team brain is told so. Only a hash is kept, so Copy link on a pending invite makes a new link and the earlier one stops working (tested); Cancel stops it too. The Members list on Settings and the email reaching the owner's own address are live checks on preview.) (2026-11-25, S36: a second invite to an address that already has a pending one in this brain is refused with one sentence pointing to its Copy link, so a removed member can't rejoin through an older unused link and no stale pending row stays (`team.test.ts`).) (2026-11-25, S36f: an invite that would make a sixth person, counting the owner, the members and pending invites, is refused with "A team brain holds up to 5 people, you included. Remove someone or cancel an invite to make room." and adds nothing; cancelling an invite makes room, and Copy link on a pending invite still works when the brain is full (`team.test.ts`). Joining turns an invite into a member, so it never takes a brain past 5.) (2026-11-25, S37: Invite with a role and Copy link worked and listed; the email reaching the owner's own address was not checked, left open.) (2026-11-25, S37b/coordinator: from a test team brain, an invite to the owner's own address as a viewer at 12:29:52 PST; the app said it emailed the invite and offered the link as well; the invite was listed with Copy link and Cancel, then cancelled. The coordinator found the "Join … on NogginIT" email from onboarding@resend.dev in the owner's Gmail, received 12:29:53, and did not open its link. No invite went to any other address. Ticked.)
- [x] Opening the link and signing in with the invited address lands in the team brain with that role, without the plan picker. A different address, a used link and a cancelled link are each refused with one sentence. (2026-11-25, S34: `team.test.ts` proves `/join/<token>` signed out goes to `/start?next=/join/<token>`; another address, a used link, a cancelled link, an old copied link and someone already in another team brain each go to `/join` with one sentence and add nothing; the invited address, in upper or lower case, joins only that invite's brain, with exactly its role, the switch set and Home opened. The sign-in round trip back to the link and never seeing the plan picker are live checks on preview.) (2026-11-25, S36c: when a team brain's plan isn't active, Settings there tells its editors and viewers "<team brain> is resting until its owner's plan is active again." in place of the pick-a-plan and free-trial sentences, and hides Pick a plan and Start free trial; the owner sees what they did. Live check on preview.) (2026-11-25, S37: invitees saw no plan picker; a different address, a used link and a cancelled link were each refused with one sentence.)
- [x] The owner changes a role and removes a member. The removed member's next page load, AI key call and forward all fail, and their private brain asks for a plan but keeps its pages. (2026-11-25, S34: `team.test.ts` proves Change role (editor or viewer only, never the owner's row), Remove and Leave: the person's next `brainContext()` is their own brain, their AI key for the team brain is revoked and `identify` refuses it at once while their own brain's key still works, and a forward from them finds no team brain. The private brain asking for a plan is S36's (`pays_with`).) (2026-11-25, S36: `team.test.ts` proves joining puts the newcomer's own brain on the team's plan (`pays_with`) unless it has an active or trialing plan of its own, and Remove and Leave clear it: that brain's next `hasAccess` refuses while its pages remain. Settings in that brain asking for a plan is a live check on preview.) (2026-11-25, S37: Change role (viewer to editor) took effect; Remove took the member out at once: the team brain gone, their AI key 401, their own brain asks for a plan and keeps its page. The forward could not be tried live (inbound mail is signed), left open.) (2026-11-25, S37b/coordinator: the forward, live through the hosted `email_sender` lookup the inbound route uses: it found the test editor's team brain before Remove (1 row) and nothing after ([]). With S37's live page load, AI key 401 and plan prompt, every part of the box is checked. Ticked.)
- [x] Send to team brain on a private page, and on selected lines, adds one item to the team brain's Inbox. Filey files it in one save; each claim keeps its tag kind, stakeholder observations name the sender, `documented` claims point to the sent page, and nothing changes in the private brain. Its cost is in `runs` and counts toward the shared pool. (2026-11-25, S35: migration `20260119000000_send_to_team.sql` allows `source_type 'team'`. `team.test.ts` proves a send from an editor's own page, and from selected lines, adds one `queued` item to the team brain titled "<name> sent: <page title>" with `source_type 'team'`, the tags as written, the cited original named by title and date without its content, and one filing queued; selected lines that differ from the saved page are refused; an original (`source/`) is never offered and is refused with one sentence, so only its title and date reach the team brain; the private brain's head, pages and items are unchanged; the original reads "Added <date> from <name>'s brain". `hasAccess` and `aiUse` are checked on the team brain before anything is added, and filing runs in the team brain, so its run lands in the team brain's `runs`. Filey's filing (one save, tag kinds, sender named, `documented` links) and the cost in `runs` are GOAL section 10 checks on preview.) (2026-11-25, S36: selected lines that are all blank are refused with one sentence instead of sending the whole page (`team.test.ts`).) (2026-11-25, S37: whole page and selected lines each landed as one done item in the team Inbox; the private brain stayed at one save. Item title uses the sender's email, not a name.)
- [x] Nothing from a private brain shows up in the team brain unless sent, and nothing from the team brain shows up in a private brain. (2026-11-25, S35: `sendToTeam` reads only the sender's own brain with their own client, and only from a page whose brain id the page was shown for; a page in someone else's private brain, or in the team brain itself, is refused and nothing is added; sending writes nothing in the private brain and names, without content, the originals it cites (`team.test.ts`). Each page showing only its brain's items stays a live check on preview.) (2026-11-25, S37: nothing crossed between brains except what was sent.)
- [x] Members' private brains work without a plan of their own, and the meter in each brain shows the shared pool. At the allowance every covered brain stops, and a top-up starts them all again. (2026-11-25, S33: `aiUse` adds up the runs of every brain paid by the same plan and counts that plan's top-ups, and a brain paid by another works only while that plan is Team (`team.test.ts`). Covering members' private brains and the meter are S36's.) (2026-11-25, S36: `team.test.ts` proves an invitee's own brain works on the team's plan, runs in the owner's brain, the team brain and a member's own brain add up to one pool, `aiUse` (what the Settings meter shows) gives that pool in each, `runAgent` stops with `OverAllowance` in each at the allowance, and one top-up raises the allowance in all three. A covered brain hides Top up and says whose Team plan covers it. Moving the plan from Team to Solo stops the team brain and the covered brains, and a member who then starts a plan of their own is no longer covered (`syncBilling`).) (2026-11-25, coordinator: unticked after the S36 review; the tests prove the pool, the stop and `buyTopUp` refusing, not the meter or the hidden Top up, which S37 checks on the preview.) (2026-11-25, S36b: a member whose own trial or plan ends while still in a team brain is covered by the team's plan again (`syncBilling` sets `pays_with` as joining does), and at the allowance only whoever can top up (the owner of the brain whose plan pays) is told to and offered Top up; a covered member in their own brain and an editor or viewer in the team brain are told "The team brain's owner handles top-ups." in chat, AI-key tools and a connected tool's last error, without the Top up flag (`team.test.ts`, regression tests). Settings in a team brain shows its editors and viewers "<team brain>'s owner looks after billing and top-ups." in place of Top up, Manage billing and the top-up line, as for a covered member; the plan line and the meter stay (live check on preview).) (2026-11-25, S36c: the Inbox shows a filing stopped at the allowance in the viewer's words, whoever added it: top up for whoever can top up this brain (`canTopUp`), "The team brain's owner handles top-ups." for everyone else; what's stored is unchanged. Live check on preview.) (2026-11-25, S36g: a run counts against the plan that paid for it when it ran, for the rest of the period: migration `20260122000000_ai_use.sql` meters every new run into `ai_use` (run, payer, cost, time; server-only), and `aiUse` sums that. Deleting the team brain still removes its runs but keeps their cost in the owner's meter, a member who leaves or is removed leaves what their own brain used on the team's plan in the pool, and what a newcomer's own brain used before joining stays out (`team.test.ts`, regression test). Runs from before the migration count against the plan that pays for their brain on the day it's applied.) (2026-11-25, S37: S36b: the meter in a covered member's own brain and for the editor showed the shared pool ($40.03 of $40.00), no Top up, and the stop named the team's owner; a top-up (Stripe sandbox) raised it to $48.00 and the stopped filing then finished; S36c: the Inbox showed the stopped filing in each viewer's words, and with the owner's plan canceled the editor and viewer saw 'QA Team is resting until its owner's plan is active again.' with no Pick a plan; S36g: the owner's meter was $40.03 of $48.00 before and after the team delete.)
- [x] Deleting the team brain removes it, its originals and its connections, and members keep their private brains. Deleting the owner's account warns about the team brain and removes it the same way. (2026-11-25, S36: `team.test.ts` proves only the owner can delete the team brain (editors and viewers get one sentence), and that it removes the team brain's rows, history, memberships and Storage originals and calls `removeConnection` for each provider, while the owner's own brain, sign-in and plan and the member's own brain and pages stay, with the member's cover cleared. `deleteWorkspace` on the owner's own brain removes their team brain the same way first. Delete now sends the page's brain id, so a stale tab can't delete a same-named brain another tab switched to (regression test). The confirm naming the team ("This also deletes <team>, which N people use") and the team brain's Settings sentence after a move to Solo are live checks on preview.) (2026-11-25, S37: the team delete removed the team brain (saves, memberships); members kept their brains; no stored files or connections existed to check. The owner's private-brain Delete warned 'This also deletes QA Team, which 2 people use.'.)
- [x] No new screen or message uses a git word. (2026-11-25, S33: the switcher and the role refusals use none.) (2026-11-25, S34: Members, the Invite form, Copy link, Leave, the invite email and the `/join` sentences use none.) (2026-11-25, S35: Send to team brain, its refusals, "Sent. Filey is filing it in <team name>.", the original's "Added <date> from <name>'s brain" and Filey's team instructions use none.) (2026-11-25, S36: the cover and Delete sentences in Settings, the downgrade sentence, the pending-invite and blank-lines refusals use none.) (2026-11-25, S36b: "The team brain's owner handles top-ups." and "<team brain>'s owner looks after billing and top-ups." use none.) (2026-11-25, S36c: "<team brain> is resting until its owner's plan is active again." uses none.) (2026-11-25, S37: no git words on any new screen or message seen.)
- [x] On the preview, before QA, the coordinator runs GOAL section 10's agent output checks on one send to the team brain and one chat save by an editor in the team brain. Undo doesn't apply to the send, as for any ingest. (2026-11-25, S35: not run; it needs the model on preview.) (2026-11-25, coordinator: run on the phase-8 preview at f44f99e with made-up test people. The send to the team brain (run 310211fb) and an editor's chat save (run f459638c) each kept every line's source, landed in the team brain only, stayed in its brain and showed its cost; Undo on the chat save put the page back. Model spend $0.0159.)
- [x] Isolation tests (`packages/db/rls.test.ts` for the policies, `apps/web/team.test.ts` for the rest): a member of team A never reads or writes team B through any page query, the switch cookie, `/join`, Send to team brain, a Members action, an AI key or a forward; a removed member loses access at once on each of those; a viewer can't write through any of them; one member never reads another's chats; and an invite token works only for its own address and workspace. (2026-11-25, S33: covered so far: team A's members never read team B's brain, members or rows; the switch cookie; a viewer refused by every write route and action, row security, a forward and an AI key; chats kept to their author. `/join`, Send to team brain, Members actions and removal are S34–S36's.) (2026-11-25, S34: `rls.test.ts`: only the owner reads a team brain's invites, no one writes them from the browser, and the address lookups are the server's alone. `team.test.ts`: a token works only for its own address and joins only its own brain; used and cancelled ones are refused; editors and viewers can't use any Members action; the owner of team B can't touch team A's members or invites, from a stale page or their own; a removed or departed member loses the page, the AI key and the forward at once. Send to team brain is S35's.) (2026-11-25, S35: `team.test.ts`: a viewer, a member of team A sending into team B, a page from someone else's private brain (by brain id or by path), a page in the team brain itself and a member just removed are each refused with one sentence and add nothing in either team brain. With S33 and S34 this covers every path the box lists.) (2026-11-25, S36: a member can't delete the team brain, and a page shown for one brain can't delete another.)
- [x] Playwright: Send to team brain on a page in your brain, then switch to the team brain and see the item in its Inbox, added to `apps/web/e2e/journey.spec.ts`. (2026-11-25, S35: added as the journey's last step; the team brain and its Team plan owner are made with the service role. Not run: the journey doesn't run locally today, as its Notion step needs `NANGO_SECRET_KEY`, which the local env doesn't have.) (2026-11-25, S37: pnpm e2e ran on local Supabase and failed at the Notion Connect step (no popup to nango.dev, NANGO_SECRET_KEY missing from .env.local), before the later steps; left open.) (2026-11-25, coordinator: the journey ran on local Supabase against `pnpm dev` with only the Notion Connect step left out (its key is only in Vercel, as S32 did for phase 5); every other step passed, Send to team brain included, 1 passed in 2.8m. A first run had stopped at Stripe Checkout not returning in 2 min; the rerun passed unchanged.)
- [x] `pnpm typecheck`, `pnpm lint`, `pnpm test` pass. (2026-11-25, S34: all three pass in the phase-8 worktree, tests run with the Anthropic, Stripe and Resend keys unset: 16 files, 96 tests.) (2026-11-25, S35: all three pass, same keys unset: 16 files, 99 tests.) (2026-11-25, S36: all three pass, same keys unset: 16 files, 108 tests.) (2026-11-25, S36b: all three pass, same keys unset: 16 files, 110 tests.) (2026-11-25, S36c: all three pass, same keys unset: 16 files, 110 tests.) (2026-11-25, S36d: all three pass, same keys unset: 16 files, 110 tests.) (2026-11-25, S36e: all three pass, same keys unset: 16 files, 110 tests.) (2026-11-25, S36f: all three pass, same keys unset: 16 files, 111 tests.)

## Phase 9 — Eval harness

Sessions: S38 (9.1), S39 and S39b (9.2), S40 (9.3), S41 QA.

**Outcome:** pm-brain's own harness runs its 17 scenarios against NogginIT's agent. Each turn is one Filey run: `runAgent` on `MODEL`, with the hosted tools, the validator and one `store.commit`. After each turn the brain is written out to a folder, and pm-brain's checks and judges score it unchanged. `docs/work/eval.md` records the pass rate beside pm-brain's own result (15 of 17 scenarios and 404 of 406 checks, on Sonnet 4.6), with each gap named and classed.

**Setup:**
- Owner: nothing new. The build machine already has Python 3 with PyYAML, the Claude CLI (judges run through it) and the Anthropic key in `.env.local` (checked 2026-11-25). No new dependency, service or key. The one ask: a yes before S39b's full run, only if S38 projects one full run past $10 (CLAUDE.md: real spend over $10). S38 projected about $13.5, so it is asked.
- QA (S41): starts from `pnpm db:reset` and reruns scenarios 11, 14 and 17 with the command in eval.md. Checks that the verdicts match eval.md, that `pnpm test` still spends nothing, and that the preview journey still passes.

**Decisions (coordinator, delegated by the owner 2026-11-25 "Top agent can make the calls"; override on the owner page):**
- **Where it runs:** local Supabase, with `runAgent` called in-process: the same agent code, `MODEL`, tools, validator and `store.commit` the preview runs. "The hosted agent" in GOAL and SPEC means NogginIT's agent, not Claude Code; the preview would add sign-in, a plan and the 800 s route cap (pm-brain allows a turn 1,200 s) and has no folder to write each turn to, and none of that changes what the agent does.
- **Checks:** pm-brain's Python harness, unchanged, through its existing `PM_BRAIN_CLAUDE_BIN` / `PM_BRAIN_TURN_MODEL` switch. A shim answers agent turns from NogginIT's agent and passes judge calls to the real `claude`. The checks, judges, thresholds, cost guard and results format stay exactly those of RESULTS.md.
- **No new package.json script.** CLAUDE.md allows only the listed scripts, so the run command (two env settings plus `python3 packages/brain-kit/tests/harness/run_all.py …`) is written once in `docs/work/eval.md`.
- **Driver:** `apps/web/eval/turn.test.ts`, skipped unless the shim sets its env, so `pnpm test` never spends. Vitest is the repo's only TypeScript runner; no new dependency. It is tooling, not a test, and adds no test case to the suite.
- **brain-kit patch (listed in UPSTREAM.md):** `run_all.py` starts each scenario with `"python"`, which this Mac doesn't have (only `python3`). Replace it with `sys.executable`; one word. Nothing else in brain-kit changes. Single-scenario reruns use `run_scenario.py <scenario> --keep-workdir` directly.
- **Turn input:** each turn as pm-brain's harness sends it: its wrapped prompt as one chat message with no history; scenario 14 verbatim. The app's `/ingest` path saves originals flat at `source/<date>-<slug>-<id>.md`, so it isn't used; turns go to the agent as pm-brain's do.
- **Judge model:** Sonnet, pm-brain's default, so only the agent changes against RESULTS.md. Judges are eval tooling, not a call the app makes, so the `MODEL` rule doesn't cover them. They run on the build machine's `claude` login; their cost shows in each result JSON.
- **Scenario 14 (install):** its five answer batches go to hosted onboarding (`onboard.answers` A–E), as /start does. Three of its checks (`.claude/settings.json`, `.claude/hooks/validate_brain_file.py`, the final settings check) fail by design: the store validates every save, so the app ships no hook. They count as failed in the raw rate and are listed in eval.md. No patch skips them.
- **Hosted voice:** the app's replies avoid paths and words like "provenance" or "ingest". If an `agent_response` judge fails for that alone (01, 14, 16, 17 are the likely ones), eval.md records it as by design; the voice is not changed for the eval.
- **Scenarios 02, 07 (bulk paste, migration) and 16 (seeded rot):** run as written. Hosted tools can create new `source/` pages (write-once refuses only rewrites); the validator only warns on broken links and unresolved tags. If a seed is refused anyway, it is recorded as by design and the validator is not loosened.
- **Runs per scenario:** one, as in RESULTS.md. A failing scenario is rerun once to tell a flake from a real gap; both results are recorded.
- **Cost cap:** `--max-cost 20` on every run (pm-brain's documented default; the code's default is none, so it is passed). S38's projection is the real guard, since 17 × $20 is above the $200 phase cap.
- **Model shortfall:** if Haiku falls short of pm-brain's 15 of 17, eval.md records it; changing `MODEL` is the owner's call.

**Cost of one full run (estimate):** agent turns about $1–5 on Haiku (pm-brain's 77 turns cost about $33–35 on Sonnet 4.6; Haiku is 1/30 of that, allowing 3× the tokens and the long-prompt price); judges 77 on Sonnet at $0.02–0.05 each, $1.50–3.90. About $3–9 a run, inside the $200 phase cap.

### 9.1 Hosted turns behind pm-brain's harness (S38)
- **The shim,** `apps/web/eval/claude.mjs`, is what `PM_BRAIN_CLAUDE_BIN` points to (an absolute path). A call with `--model nogginit` (set through `PM_BRAIN_TURN_MODEL`) is an agent turn: the shim hands the prompt and work dir to the driver and prints only the driver's JSON envelope (`result`, `total_cost_usd`). Any other call is a judge and runs the real `claude` with the same arguments.
- **The driver** first changes directory to apps/web as `agent.test.ts` does. It keeps one workspace per work dir, found again by name on later turns; each belongs to a fresh user made the way `store.test.ts` makes them, with an active Team billing row so `aiUse` lets it run. On the first turn it saves the work dir's scaffold in one `store.commit` (author `job`), leaving out `.claude/settings.json` and `.claude/hooks/` as `readScaffold` does.
- **Each turn:** `runAgent` with the prompt and no history. Write back into the work dir only the pages in the `done` event's `changed` list, so the harness's before/after file times see exactly this turn's changes. Build the envelope from `done.text` and `done.cost_usd`.
- **Keys:** local Supabase keys from `pnpm -s supabase status -o json`, as in `store.test.ts`; the Anthropic key from the repo root's `.env.local` through `process.loadEnvFile`. Never print or log either.
- **Timeouts:** when the harness times out a turn and kills the shim, the turn's run stops too (the Vitest child included), so a late save can't land in the next turn.
- The brain-kit patch and the run command in eval.md, as set out in Decisions.
- **Prove it** on scenario 17 (four turns, judges) and scenario 11 (no judges): each turn leaves one save and one `runs` row; each result JSON's cost equals those rows plus the judges; the note reports cost per turn and the projection for 77 turns.

### 9.2 All 17 scenarios and the record (S39, S39b)
- **Split (coordinator, 2026-11-25):** S38 measured a full run at about $13.5 (turns about $0.93, Sonnet judges about $12.60), past the $10 line. S39 does scenario 14, the 02/07/16 check and a sweep of all 17 with `run_scenario.py <scenario> --runs 1 --skip-content --max-cost 20 --keep-workdir` (structural checks only, about $1), and drafts eval.md. S39b runs the full run below after the owner's yes and completes eval.md. A turn that errors shows $0 in the harness, so eval.md's costs come from the `runs` rows plus the judges.
- **Scenario 14:** when the work dir holds no brain yet (no `CLAUDE.md`), the turn goes to hosted onboarding. The message is split at its `## Batch A`–`E` headings into `onboard.answers`, and the whole brain is then written into the work dir.
- Check that 02, 07 and 16 behave as Decisions says: 16's rot saves, and the originals in 02 and 07 land under `source/`.
- **Full run:** the eval.md command with `--runs 1 --max-cost 20`, then each failing scenario once more with `run_scenario.py <scenario> --max-cost 20 --keep-workdir`.
- **`docs/work/eval.md` records:** date, `MODEL`, judge model and the exact command; one row per scenario (turns, structural, content, cost, pass) beside RESULTS.md's Sonnet row; totals (scenarios passed of 17 and checks passed of 406, raw and less the by-design list); each other failure with its turn, its check and a one-line cause read from the kept work dir, classed as agent (Haiku), hosted difference (tools, voice, onboarding) or harness fit.

### 9.3 Close the gaps that are ours (S40)
- Only failures that 9.2 traces to NogginIT's own code: the prompts and notes in `agent.ts` and `ingest.ts`, and `tools.ts`. Fix them there. Never edit a scenario, check, judge or threshold.
- Rerun only the affected scenarios and add the before/after to eval.md. For a prompt change, the rerun is the regression check; a code bug gets its one regression test as usual.
- Gaps that are the model's alone are recorded, not chased.
- If 9.2 finds no gap of ours, the coordinator closes this row without running it.

### Done when
- [x] One command, written in eval.md, runs all 17 scenarios against `runAgent` on local Supabase. Each agent turn is one hosted run with one `runs` row and at most one save (one for each turn that changed a page; a turn that changed nothing saves nothing), and each judge runs on Sonnet through the real `claude`. (2026-11-25, S38: `apps/web/eval/claude.mjs` and `apps/web/eval/turn.test.ts` do this for one scenario at a time. In scenarios 17 and 11 each of the 8 agent turns left one save and one `runs` row, each result's turn cost equals those rows, and 17's judge ran on Sonnet through the real `claude`. The all-17 command and eval.md are S39's.) (2026-11-25, S39b: `run_all.py --runs 1 --max-cost 20`, written in eval.md, ran all 17 from 09:22 to 11:08 PST. It produced 77 agent turns and 77 `runs` rows, all ok, plus 66 saves, each its run's own. The 11 turns that changed no page saved nothing, and no turn saved twice, so "one save" holds only per turn that changed a page. Left open for the coordinator. The judges ran on Sonnet through the real `claude`, $9.1353.) (2026-11-25, coordinator, after VP review: the box said "one save" per turn; the coordinator changed it to "at most one save" as written above. A turn that changes no page has nothing to save: the run's save returns null then (`apps/web/lib/tools.ts:96`), the store refuses an empty save (`packages/store/src/index.ts:137`), and a failed save would mark its `runs` row `error` (`apps/web/lib/agent.ts:252`), yet all 77 rows were ok. No turn saved twice. Ticked on that wording.)
- [x] pm-brain's scenarios, checks, judges and thresholds are unchanged. The only brain-kit change is the one-word `run_all.py` patch, listed in UPSTREAM.md. (2026-11-25, S38: `run_all.py` line 37 now uses `sys.executable` instead of `"python"`, and UPSTREAM.md lists it. No other brain-kit file changed.)
- [x] Scenario 14 goes through hosted onboarding, and eval.md lists its three hook checks as failing by design. (2026-11-25, S39: with no `CLAUDE.md` in the work dir, `turn.test.ts` splits the message at its `## Batch A`–`E` headings into `onboard.answers`. The run made one save (operation `onboard`) and one `runs` row, $0.0134. It passed 31 of 34 checks, and the 3 it failed are the hook checks eval.md lists as by design.)
- [x] A turn stopped by the harness's timeout saves nothing afterwards. (2026-11-25, S38: scenario 11's first turn ran with `PM_BRAIN_TURN_TIMEOUT=25`. The harness killed the shim at 13:13:47 UTC, and no shim or Vitest process was left. Four minutes later the brain still held only the scaffold save from 13:13:24 and no `runs` row. Vitest runs inside the shim, so its worker exits when the shim dies.)
- [x] `docs/work/eval.md` holds the per-scenario table, the total cost, the raw and adjusted pass rates, each failure's cause and class, and the command to rerun. (2026-11-25, S39: the structural sweep is recorded. It passed 339 of 349 checks, or 339 of 346 less 14's by-design three. All six failing scenarios were rerun, and every failure repeated. Each failure has a cause and class, and none is S40's. The content column and the all-check totals wait for S39b's judges (RESULTS.md's rows add up to 426 checks, not its headline 406).) (2026-11-25, S39b: eval.md now holds the full run's table with the content and pass columns, the reruns, the costs, the raw (4/17, 397/426) and adjusted (6/17, 397/422) pass rates, each failure's cause and class, and the rerun command. None is S40's.)
- [x] `pnpm test` skips the eval and spends nothing. `pnpm typecheck`, `pnpm lint` and `pnpm test` pass. No new package.json script. (2026-11-25, S38: all three pass with the Anthropic, Stripe and Resend keys unset. Tests: 17 files (16 passed, the eval driver skipped) and 111 tests (110 passed, 1 skipped). No package.json changed.)
- [x] No new Playwright journey or isolation test: this phase adds no page and no table. (2026-11-25, coordinator after S39: since 706c8ea the phase changed only `apps/web/eval/`, brain-kit's one-word patch and docs; no file under `e2e/`, no isolation test, no migration. S40 may add only a regression test per code bug.)
- [x] Phase spend is under $200, and eval.md records what the eval runs cost. (2026-11-25, S39: according to the `runs` rows, the eval turns cost $1.7300: a $1.2265 sweep and $0.5035 in reruns, with no judges. eval.md records this. S39b's run and /cost are still to come.) (2026-11-25, S39b: eval.md records $0.2603 for S38, $1.7300 for S39 and $19.1963 for S39b (full run $10.4125, 10 reruns $8.7838), under the owner's $20 yes, for $21.1866 in all. /cost is still unchecked.) (2026-11-25, coordinator, after VP review: the box said "by /cost", which a coordinator can't run; the coordinator dropped those two words. Spend is instead taken from the eval's result files and `runs` rows, $21.1866 in all with judges, and S38's timeout-test turn left no `runs` row, so it isn't counted (eval.md, Costs). The build and review sessions run on the owner's Max plan with extra usage off (the app's usage card, 12:30 PST), so they bill no dollars. Ticked on that wording.)
- [x] The phase 9 eval harness runs all 17 pm-brain scenarios against the hosted agent with the pass rate recorded in `docs/work/eval.md`. (2026-11-25, S39b: the full run covered all 17 on Haiku through `runAgent`. eval.md records 4 of 17 scenarios and 397 of 426 checks raw, and 6 of 17 and 397 of 422 less the by-design list, against RESULTS.md's 15 of 17.)

## Phase 10 — Go live

Sessions: S43 (10.1), S44 (10.2), S45 (10.3), S46 QA, S47 (10.4), S48 (10.5).

**Outcome:** NogginIT runs at https://getnogginit.com on its own production database, with live Stripe and mail from its own domain, and no security gap we know of left open. A stranger finds it, signs in with Google or an email link, starts the 14-day trial with a real card (a founding code takes money off), connects their AI and their tools, and tells us what they think. The owner shares the link with the first 100 people. Each week the coordinator reports who signed up, who pays, who left, what the AI cost and what people said.

**Setup:**
- Accounts: Namecheap for the domain, Vercel Pro, a second Supabase database on Pro made through Vercel's Supabase integration (the test project was made there, so Supabase is created and billed in Vercel), Stripe live mode, an Anthropic production workspace, Nango's production environment, Resend with our domain, Google Cloud (consent screen and Search Console). About $55 a month for Vercel and Supabase (owner's yes, 2026-11-26), plus the domain and AI use.
- Owner: the steps below, in the order they unblock work. The coordinator hands them over one at a time, each when the work before it is done.
- Coordinator: everything in 10.3, through each service's API, CLI or dashboard. An item it can't reach becomes one owner step, asked in its next message.
- New dependencies: none.
- Secrets: every production key goes into Vercel's **Production** environment only, and Preview keeps the test values. No key goes into the repo, a brief, a note or a chat message.

**Owner steps, in the order they unblock work:**
1. *(Optional, 10 minutes.)* Search "NogginIT" on the USPTO's trademark search. If a close match in software turns up, tell the coordinator before buying the domain.
2. Buy **getnogginit.com** at **Namecheap**. Turn on auto-renew and the free privacy protection, then tell the coordinator it's yours. Done 2026-11-26.
3. Upgrade **Vercel** to Pro (Vercel → Settings → Billing). Supabase's plan is picked in step 4, and Supabase bills through your Vercel invoice. Done 2026-11-26.
4. Create the production database **in Vercel**, since Supabase databases made through Vercel can only be created there: the **Storage** tab → **Create Database** → **Supabase** (or Supabase's page in Vercel's Marketplace). Name it `nogginit-prod`, pick the region **East US**, the same as the test database (`us-east-1`), and the **Pro** plan. If Vercel asks to connect it to a project, skip that, or pick `nogginit` with only **Production** ticked and `PROD` typed in **Custom Prefix**. Either way the current site keeps using the test database until launch day, when the coordinator switches it over. Tell the coordinator once it's created.
5. Turn on **Stripe live mode** as Cup of Joe Solutions LLC. Stripe asks for the company's details, its EIN, the bank account for payouts and your ID; only you can enter these. Then turn on Stripe's trial-ending reminder email and payment receipts, and paste the **live secret key** into Vercel as `STRIPE_SECRET_KEY`, ticking **Production only**.
6. In the Anthropic Console, make a workspace called **NogginIT production**, set its monthly spend limit to **$300**, create a key inside it, and paste the key into Vercel as `ANTHROPIC_API_KEY`, **Production only**.
7. In Nango, open the **Production** environment. Add the `google-calendar`, `notion` and `jira` integrations with the same IDs, OAuth apps and read-only scopes as in the dev environment, and paste its secret key into Vercel as `NANGO_SECRET_KEY`, **Production only**. Make the Notion integration **public**, with the website, privacy and terms links on getnogginit.com. In Atlassian's developer console, set Jira's distribution to **Sharing**, so people outside your own site can connect. Check that your Nango plan allows 100 people's connections; if not, tell the coordinator, since it's a spend question. Skip Slack.
8. Add the **DNS records** on Namecheap's **Advanced DNS** page: the two for the site, Resend's sending records, the receiving records for `in.getnogginit.com`, and a DMARC record. Done 2026-11-26 with the Claude extension in your laptop's Chrome. Namecheap's free email forwarding can't run beside Resend's mail records (Namecheap refused it: "Your domain is using other email service"), so `hello@getnogginit.com` comes in through Resend instead, from S44 on (step 12).
9. In **Google Cloud** (the project that holds the sign-in client, which Nango's Calendar also uses):
   - Branding: home page `https://getnogginit.com`, privacy `/privacy`, terms `/terms`, authorized domain `getnogginit.com`. Leave the logo empty for now, since adding one makes Google review the screen first.
   - Verify the domain in Search Console: add the record Google gives on Namecheap's **Advanced DNS** page.
   - On the sign-in client, add `https://getnogginit.com` as a JavaScript origin and the production Supabase callback the coordinator sends as a redirect address.
   - Copy the sign-in client's ID and secret into the production Supabase project: Authentication → Sign In / Providers → Google.
   - Audience: **Publish app** (to "In production"), so anyone can sign in, not only test users.
10. Read **Terms** and **Privacy** on the preview link the coordinator sends. Reply OK, or with the changes you want.
11. In Resend's billing page, check that the plan's daily and monthly email limits cover 100 people's sign-in links and digests. If not, tell the coordinator, since it's a spend question.
12. Launch day, right after the merge that puts S44 on main (phase 10's launch merge), with the Claude extension in your laptop's Chrome: in **Resend**, turn on receiving for `getnogginit.com` itself, and add the MX record it shows for `@` on Namecheap's **Advanced DNS** page (under **Custom MX**). The coordinator tells you when. Doing it earlier would let mail to `hello@` arrive before the code can pass it on, and it would be lost.
13. During the go-live check (S47), on the live site with your own card: start a trial, then cancel it in Manage billing. Then buy one $10 top-up and refund it in Stripe. Each one waits for your yes in chat.
14. Once Privacy is live on the domain, submit Google Calendar's read-only access for Google's review (Data access → the Calendar scope). Google asks for a short screen recording; the coordinator writes the steps to record. Until Google approves it, Calendar shows a warning screen and stops at 100 users. Sign-in isn't affected.
15. Share the link and the founding code with your first people.

**Owner's answers (2026-11-26):**
- Launch: "Open link + founding code". Anyone with the link can sign up, and a founding code takes money off.
- Hosting: "Pro + fresh database". Vercel Pro and Supabase Pro, with a new empty US project for production. Previews keep the test database.
- Company: Cup of Joe Solutions LLC, a Delaware LLC, named on Terms, Privacy and in live Stripe.
- Calendar: keep it, and submit Google's verification once the domain and Privacy are live. The owner can overrule this.
- Domain (question 1): "Namecheap (Recommended)". About $10–15 a year. Its free forwarding of `hello@getnogginit.com` turned out not to work beside Resend's mail records.
- hello@ (asked 2026-11-26, after Namecheap's forwarding was refused): "Forward through Resend". The option read: Resend receives `hello@` and NogginIT's own code passes it to the owner's inbox, which is new code to build, test and keep working, where a free service (ImprovMX, the coordinator's pick) would have done it.
- Founding code (question 2): "50% off 3 months (Recommended)", usable by the first 100 people.
- AI cap (question 3): "$300 a month (Recommended)". Raise it as paying customers grow.
- After launch (question 4): "Fixes yes, features ask (Recommended)". Bug fixes that pass review and testing go live on their own, and the owner is told after. Anything new that customers would notice waits for the owner's OK.
- Visitor counts (question 5, 2026-11-27): "Not now (Recommended)". Phase 10 has no analytics and no `@vercel/analytics`.
- Undo after a chat that saved an original file (2026-11-27): "Keep the file and say so (Recommended)". Undo works as now, and its confirmation says the original stays (10.1).
- Tabs left open across a deploy (2026-11-27): "Skip it (Recommended)". No Skew Protection and no `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`.
- Filey (2026-11-27): "Keep it (Recommended)". The TOOL_NOTES wording on main stays, with no rerun of the 17 scenarios.

**Decisions (coordinator, 2026-11-26):**
- **One production project, empty,** made through Vercel's Supabase integration beside the test project (`lsvmbqslppmmoinhwlmk`, `us-east-1`). No seed and nothing copied from the test project. The owner starts a new brain there like anyone else; the test brain stays on the test project.
- **Previews stay on test:** the test Supabase project, Stripe test mode and Nango's dev environment. A preview never touches a real customer. In Vercel the production database connects to Production only and is set to "Production only", so no preview can connect to it; the test database connects to Preview and Development only.
- **Slack isn't set up in production** (owner, 2026-11-26: "Hide Slack for now"). With no Slack integration in Nango production, no brain sees it.
- **No analytics, uptime or error service** (question 5: "Not now"). Vercel's logs, the `runs` table and Stripe are read each week in S48.
- **Migrations after go-live** go to the test project first, and to production with `supabase db push` right before the merge that needs them. A migration that drops or rewrites data is asked first.
- **Phase 10's merge is the launch,** so the coordinator asks the owner for it once QA passed and 10.3 is done. **After it** (owner, question 4): a bug fix that passed the VP and QA merges on its own and the owner is told after; anything new that customers would notice waits for the owner's OK. GOAL sections 4 and 8 say the same.
- **The release (the review-fixes branch) merges first.** The coordinator applies its migration `20260124` to the test project, which is at `20260123` today, and merges it once the review's last round and the Playwright journey pass. Its 17 fixes include the one open security gap (PERMISSIONS Gap 1, the ingest path check) and per-member forwarding addresses. Phase 10 doesn't redo them.
- **The consumer front-end rewrite waits** until after the first 100 users (GOAL section 7), so what they say shapes it.
- **Accepted for launch, written in Risks:** PERMISSIONS Gaps 2, 4 and 6, Storage outside backups, the supabase.co name on Google's sign-in screen, no sales tax, and Haiku's eval score.

### 10.1 Launch pages and money (S43)
- **Legal pages:** Terms, Privacy, Security and Subprocessors name Cup of Joe Solutions LLC, a Delaware limited liability company, as the company behind NogginIT. Terms are governed by Delaware law. The contact address is `hello@getnogginit.com`. Remove the draft comments (each page's line 6). Subprocessors list the services production uses: Supabase, Vercel, Anthropic, Stripe, Resend, Nango and Google. The owner reads Terms and Privacy on the preview (owner step 10).
- **Founding codes:** `allow_promotion_codes: true` on the subscription Checkout only (`lib/billing.ts`, the `mode: 'subscription'` session). The top-up takes no code.
- **Send feedback:** a link in the app's menu to `/#contact`, the Home contact form.
- **Voice check:** grep the app's screens for the git words in 1.6's list and reword any a user would see. Code, logs and docs keep their words.
- **Undo keeps the original** (owner, 2026-11-27: "Keep the file and say so"): when an undone change had saved an original file, Lately's confirmation adds one plain sentence saying the original file stays in the brain. Copy only; undo works as before.

### 10.2 Launch hardening (S44)
- **One sender:** `NogginIT <hello@getnogginit.com>` in `lib/email.ts:9` and `app/(marketing)/actions.ts:24`, replacing `onboarding@resend.dev`. Resend verified the domain for sending on 2026-11-26, so this works as soon as it ships.
- **hello@ reaches the owner** (owner, 2026-11-26: "Forward through Resend"). First check Resend's docs for whether its receiving can forward mail on its own. If it can, use that and write no code. If not, `/api/email/inbound` forwards mail sent to any address at `getnogginit.com` itself (not a token at `RESEND_INBOUND_DOMAIN`) to `CONTACT_EMAIL`, from `NogginIT <hello@getnogginit.com>`, with reply-to set to the original sender and the original subject, text and attachments kept. That mail is never filed into a brain. Token mail at `in.getnogginit.com` files as before. One regression test in `email.test.ts`: root-domain mail is forwarded and never filed into a brain, and token mail still files. Receiving on the root domain goes on only with the launch merge (owner step 12).
- **Contact form spam stop:** a hidden field that people never see. When it's filled, nothing is sent and the visitor sees the usual thanks.
- **Security headers,** in `next.config.ts` `headers()` for every path:
  - `Strict-Transport-Security: max-age=63072000; includeSubDomains`;
  - `X-Content-Type-Options: nosniff`;
  - `Referrer-Policy: strict-origin-when-cross-origin`;
  - `X-Frame-Options: DENY` and `Content-Security-Policy: frame-ancestors 'none'; base-uri 'self'; object-src 'none'`;
  - `Permissions-Policy: camera=(), microphone=(), geolocation=()` (the app uses none of them).
  - No `script-src` policy: Next's inline scripts would need nonces. That's an ideas-line item.
- **Search engines** (docs/SEO.md lists what's missing):
  - `app/robots.ts` allows the marketing, docs and trust pages and disallows `/app`, `/start`, `/api`, `/auth`, `/oauth` and `/join`;
  - `app/sitemap.ts` lists the pages it allows;
  - `metadataBase` is `https://getnogginit.com`;
  - an Open Graph image built from Filey and the mark in `public/`;
  - `/app` and `/start` send `noindex`.
- **Search's AI rewrite under the allowance:** the Search page and MCP's search pass `haikuRewrite` only while `aiUse` (`lib/allowance.ts`) shows the workspace under its allowance. Past it, they search the plain words. Searching stays free and is never refused. The agent's own searches run inside a run that already passed the check.
- **Packages:** `pnpm audit --prod` shows no high or critical advisory. Fix one by upgrading the package it names, nothing more.
- Keep SEO.md, EMAILS.md and VARIABLES.md true to the change.

### 10.3 Production setup (S45)
The coordinator, between owner steps. Each item names the step it waits for.
- **Supabase production** (after step 4):
  - Push main's migrations (through `20260124` and any later ones), the same way as on the test project, with no seed. Check that the Storage buckets the migrations create exist.
  - Auth: site URL `https://getnogginit.com`, and a redirect allow-list holding `/auth/callback` and `/auth/confirm` on that origin. Confirm email on, as it is on the test project (read 2026-11-26: Confirm email on, site URL `https://nogginit.vercel.app`).
  - OAuth server on, with dynamic client registration and the authorization path `/oauth/consent`, as `config.toml` sets locally.
  - Google provider on (step 9 fills in its ID and secret).
  - Custom SMTP through Resend (after the domain is verified). It's a must: the built-in mailer sends 2 auth emails an hour (the test project's limit, read 2026-11-26), too few for 100 people's sign-in links. Settings: host `smtp.resend.com`, port 465, user `resend`, a sending-only Resend key as the password, and sender `NogginIT <hello@getnogginit.com>`. Read the auth email rate limit and write it in VARIABLES.md.
  - Security Advisor: no errors. Warnings go in the note. Pro's daily backups are on.
- **Vercel:**
  - Domains (after step 2): `getnogginit.com` as production, with `www.getnogginit.com` redirecting to it. Done 2026-11-26: the domain answers 200 from Vercel, and `www` gives a 308 to it.
  - Launch day, right before phase 10's merge: connect the production database to `nogginit` for **Production** only, with no prefix (removing a `PROD` connection if step 4 made one), set it to "Production only", and change the test database's connection to **Preview** and **Development** only. The app reads `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` and `SUPABASE_SERVICE_ROLE_KEY`; check that Production holds all three from the production database and Preview from the test one, and add by hand, in that environment only, any of them the integration doesn't sync. Until launch day, Production stays on the test database, so merges before then keep today's site working.
  - Production environment variables point at production: both `NEXT_PUBLIC_SUPABASE_*`, `SUPABASE_SERVICE_ROLE_KEY`, `STRIPE_WEBHOOK_SECRET`, `RESEND_API_KEY`, `RESEND_WEBHOOK_SECRET`, `RESEND_INBOUND_DOMAIN=in.getnogginit.com`, `CONTACT_EMAIL`, and a new `CRON_SECRET`. The owner's steps add `STRIPE_SECRET_KEY`, `ANTHROPIC_API_KEY` and `NANGO_SECRET_KEY`. `WORKER_MODEL` stays unset. Preview keeps every test value.
  - Redeploy production after any `NEXT_PUBLIC_` change, since those are built into the page.
- **Stripe live** (after step 5):
  - Solo at $19 a month (`solo_monthly`), Team at $79 a month (`team_monthly`), and the $10 top-up (`topup`).
  - The Customer Portal as in test mode: update card, cancel, invoices.
  - A webhook to `https://getnogginit.com/api/stripe/webhook` for the four events, with its secret in Vercel Production.
  - The founding coupon (owner, question 2): 50% off for 3 months, on Solo and Team only, with a promotion code that stops after 100 uses.
- **Resend:**
  - Done 2026-11-26, from the owner's laptop (step 8): `getnogginit.com` is verified for sending. Its records are a DKIM record at `resend._domainkey` and two CNAMEs, `send` and `rsend`, in place of the older MX and TXT. `in.getnogginit.com` is a separate Resend domain, verified for receiving (MX `in` → `receive.forge.rmta.net`, plus `resend._domainkey.in`). DMARC (`v=DMARC1; p=none;`) is live.
  - Still to do: a production key for the app and a sending-only key for Supabase SMTP. A webhook to `https://getnogginit.com/api/email/inbound`, with its signing secret in Vercel Production.
  - Launch day, right after the merge that puts S44 on main: receiving on `getnogginit.com` itself, plus its root MX (owner step 12).
- **Google** (after step 9): submit the sitemap in Search Console.
- **Record:** tick VARIABLES.md §7's boxes with the date and how each was checked, and keep VARIABLES, EMAILS and SEO true to production.

### 10.4 Go-live check (S47)
On https://getnogginit.com after the merge, with production's own accounts. Every item passes, or it becomes a bug row (maker, VP, merge), and that item is checked again.
- An email sign-in link reaches an address of the owner's that isn't on the Supabase team, from `hello@getnogginit.com`, and signs in.
- Google sign-in works for an account that was never a test user.
- The owner starts a trial with their own card and a founding code (step 13). The app opens, and Manage billing cancels it. A $10 top-up with the owner's yes raises the allowance, and its refund shows in Stripe.
- The first digest reaches a non-owner address. Mail forwarded to the brain's `in.getnogginit.com` address is filed.
- Mail from an outside address to `hello@getnogginit.com` reaches the owner's inbox from `hello@getnogginit.com`, and Reply goes to the sender.
- Claude connects over MCP through the consent page, reads, and is switched off from Settings.
- Notion, Jira and Calendar each connect and pull. Slack doesn't show.
- Export downloads the brain. Delete removes it, cancels the Stripe subscription and disconnects every Nango connection.
- Two accounts can't see each other's brain, inbox or runs.
- The response headers, `/robots.txt` and `/sitemap.xml` are as 10.2 sets out, and `www` redirects.
- No React #418 (or other error) in the browser console on Home, Pricing, `/app` and Settings.
- `git grep` finds no live key in the repo (`sk_live_`, `rk_live_`, `whsec_`, `sk-ant-`, a Resend `re_` key), and `.env.local` is ignored.

### 10.5 First 100 (S48)
- The owner shares the link and the founding code (step 15).
- Each week the coordinator writes `docs/work/S48.md` (10 lines at most):
  - sign-ups, trials, paying, cancelled, and brains active this week (a save in the last 7 days);
  - AI cost (`runs.cost_usd`) against revenue;
  - the week's feedback and errors (contact-form mail, `runs` errors, Vercel's error logs);
  - the bug rows it opened.
  The SQL lives in the note; Stripe gives the money numbers.
- A bug becomes a bug row (maker, VP, QA, merge, as question 4 says). A feature request goes on the note's ideas line for the owner, and nothing is built unless the owner picks it.
- The row stays open until 100 people have signed up or the owner closes it.

### Done when
- [x] The release (review-fixes branch, migration `20260124`) is merged before phase 10 merges. Done 2026-11-27: PR 23 (58e6ee2); main at cea0dbb, test database at `20260125`.
- [x] Terms, Privacy, Security and Subprocessors name Cup of Joe Solutions LLC (Delaware) and `hello@getnogginit.com`, carry no draft comment, and the owner said OK to Terms and Privacy. (2026-11-26, S46: all four pages as written on the preview, no draft comment in source or HTML. Owner, 2026-11-26: "Looks good".)
- [x] Subscription Checkout takes a promotion code, and a test-mode code takes money off the first invoice. Top-up Checkout takes none. (2026-11-26, S46: FOUNDING (test) takes 50% off; the trial invoice is $0, so it comes off the first paid one, 1900 less 950. Top-up has no code field.)
- [x] Signed-in screens have a Send feedback link that opens the contact form, and no screen shows a word from 1.6's list. Undoing a change that saved an original file says the original stays. (2026-11-26, S46: 10 screens, one link each to `/#contact`.)
- [x] Every email the app sends comes from `NogginIT <hello@getnogginit.com>`. A contact form with the hidden field filled sends nothing and shows thanks. (2026-11-26, S46: no `resend.dev` left in code; the honeypot showed thanks with no Resend call.)
- [x] Mail to an address at `getnogginit.com` itself is forwarded to `CONTACT_EMAIL` from `NogginIT <hello@getnogginit.com>`, with reply-to the sender and the subject, text and attachments kept, and is never filed into a brain. Its regression test passes, and token mail still files. (2026-11-26, S46: `email.test.ts` 6/6. Live forwarding is 10.4's check.)
- [x] The six security headers are on every response. `/robots.txt`, `/sitemap.xml`, `metadataBase`, the Open Graph image and `noindex` on `/app` and `/start` are as 10.2 sets out. (2026-11-26, S46: checked on the preview with `vercel curl`.)
- [x] Search and MCP search call no model for a workspace past its allowance, and still return results. (2026-11-26, S46: both returned the hit; no new real-model `runs` row.)
- [x] `pnpm audit --prod` shows no high or critical. `pnpm typecheck`, `pnpm lint`, `pnpm test` pass, and the Playwright journey passes on the preview. (2026-11-26, S46: all clean, `pnpm test` 121 passed, 1 skipped. The journey ran on the local app at dab054a without the Notion Connect step, as in phase 8, since it can't run on a hosted preview (TESTS.md gap 2): 1 passed in 2.9m.)
- [x] QA (S46) wrote `QA passed` on the preview. (2026-11-26: `docs/work/S46.md`, no bugs. Evals 11, 14 and 17 once each, $0.46. The one real contact-form send it skipped isn't a box here.)
- [ ] Production Supabase: migrations pushed with no seed, Auth URLs, Confirm email, OAuth server with dynamic registration, Google and Resend SMTP are set; Security Advisor shows no errors.
- [ ] Vercel Production points at production and Preview at test: the production database connects to Production only and is set to "Production only", and a preview sign-in still lands in the test project.
- [ ] Stripe live holds the three prices, the Portal, the founding promotion code and the webhook, and a live test event gets a 200.
- [ ] Resend's domain is verified, the DMARC record exists, and inbound on `in.getnogginit.com` reaches `/api/email/inbound`. Receiving on `getnogginit.com` and its root MX went on with the launch merge.
- [ ] Nango production holds `google-calendar`, `notion` and `jira`. Notion is public and Jira is shared.
- [ ] https://getnogginit.com serves the app, `www` redirects to it, Google's consent screen is In production, and Search Console is verified with the sitemap in.
- [ ] Every box in VARIABLES.md §7 is ticked with its date.
- [ ] The owner said yes to the launch merge.
- [ ] Every item in 10.4 passed on https://getnogginit.com, recorded on this box.
- [ ] Calendar's Google verification is submitted.
- [ ] The owner shared the link, and the first weekly report is in `docs/work/S48.md`.

## Testing: enough, and no more

Tests go where a bug would lose data, leak data or corrupt the brain. Everywhere else, the Done-when list checked by hand on the preview is the test.

**Write tests for:**
- **Store:** commit, revert, compare-and-swap conflict, `source/` write-once, git export.
- **Validator:** the pm-brain fixtures, pass and fail.
- **Isolation:** user A can't read user B's workspace (one test per phase that adds a new way in: API, agent, MCP).
- **Search:** a handful of exact-phrase and paraphrase queries on the seeded example brain.
- **One end-to-end journey per phase**, added to a single Playwright file: sign-in → interview → chat → undo, then ingest, then MCP.
- **A bug fix** gets one test that failed before the fix.

**Don't write:**
- Tests for UI layout, styling or copy; snapshot tests; tests of framework or library behavior.
- Mocks of Supabase. Tests run against local Supabase (`supabase start`) with the seeded example brain.
- Coverage targets, coverage reports or a test for every function.

**Agent smoke tests** (ingest, prep, decide, hypothesize, review) are a manual script run before each phase review, not in CI: they cost real API money. The full 17-scenario eval is phase 9.

**CI** runs typecheck, lint and the unit and integration tests. Playwright runs on the preview deploy. Nothing else.

## Keeping it lean

These rules are also in `CLAUDE.md`, so every session follows them.

- **Build what the slice's Done-when needs, then stop.** No hooks, layers, options or abstractions for later phases.
- **No new dependency** unless it replaces code we'd otherwise write and is widely used. Say why in the handoff note.
- **Docs are only** the ones `CLAUDE.md` lists. No other architecture docs, decision records, per-package READMEs or changelogs.
- **Scripts are only** the `package.json` ones: `dev`, `build`, `test`, `lint`, `typecheck`, `db:reset`, `db:types`, `e2e`. No shell helpers, generators or custom tooling.
- **No feature flags, config systems, plugin layers, retry frameworks, caches or queues** beyond what a slice names. Vercel Cron and `after()` are the only background tools (GOAL.md section 5).
- **Handle errors where input arrives** (API routes, agent tools, uploads, MCP). Don't wrap internal calls in try/catch.
- **Don't touch working code outside the slice.** No drive-by refactors or renames.
- **An idea that isn't in the slice** goes in the handoff note's "ideas" line, not into the code.
- **If a slice is running long,** stop and write down what's left rather than adding workarounds.
- **A one-time failure gets a fix, not a permanent safeguard.** The same failure twice means stop and report, not a third approach.
- **Deploys use the platforms' own pipelines** (Vercel on push, `supabase db push`). No deploy scripts. Over 15 minutes or two failures: stop and tell the owner.
- **Check in on long sessions.** If a session has gone an hour without ticking a box, stop it and ask what's going on.

## Risks and how we handle them

| Risk | Plan |
|---|---|
| pm-brain prompts assume a real shell and git | Our tools match the file operations it uses; we patch the few lines that call git in brain-kit and list them in UPSTREAM.md |
| Agent runs are slow or expensive | Per-run cost logging from day one; pick model per command; cap run length |
| OAuth for MCP is the fiddliest piece | It's isolated in phase 3; API keys give a working fallback first |
| Concurrent writes (chat + MCP at once) | Compare-and-swap on the ref with a single non-overlapping replay |
| Store drifts from real git | Export test in CI: build a git repo from commits and check `git fsck` and `git log` |
| Storage files aren't in Supabase's database backups (phase 10) | Accepted for launch. Source files are write-once, and each user can export their brain. Revisit after the first 100 |
| Google's sign-in screen shows the supabase.co address, not getnogginit.com (phase 10) | Accepted for launch. Supabase projects made through Vercel don't support custom domains (Supabase's Vercel Marketplace docs), so changing it means moving the project out of Vercel's integration, the owner's call later |
| Calendar shows Google's "unverified app" screen and stops at 100 users until Google verifies it (phase 10) | Owner step 14 submits it once Privacy is live. Sign-in isn't affected |
| `hello@getnogginit.com` receives nothing until S44 ships (phase 10) | Until the launch merge, mail sent to `hello@` doesn't arrive anywhere. Namecheap's forwarding can't run beside Resend's records, and the forwarding code comes with S44. Receiving on the root domain goes on in the same window as that merge (owner step 12), so no mail arrives before the code can pass it on. The contact form still reaches the owner, since it sends straight to `CONTACT_EMAIL` |
| No sales tax collected (phase 10) | Accepted for launch. The owner checks with an accountant before revenue grows; Stripe Tax is the likely fix |
| Card testing on the live Checkout (phase 10) | Stripe Radar's default rules. Checkout opens only for a signed-in user with a brain, so there's no anonymous card form |
| Haiku passes 4 of 17 eval scenarios (phase 9) | Accepted for launch at the owner's cost choice. Changing `MODEL` is the owner's call, and S48 reports what people say about answers |
| Inbound email trusts the From address (phase 10) | The per-member forwarding address (review-fixes branch) is the secret, so only that member can file mail as themselves |
| A pathological search pattern stalls a run (phase 10) | Bounded by the 800-second run cap. A user who hits it shows in the weekly `runs` errors |
| PERMISSIONS.md Gaps 2, 4 and 6 (phase 10) | Accepted for launch, as PERMISSIONS.md describes them. Gap 1 closes on the review-fixes branch before phase 10 merges |
| Runaway AI cost (phase 10) | Per-workspace allowance in the app, and the Anthropic production workspace's monthly spend limit caps the worst case |

## Order of work

0.1 → 0.2 → 0.3 and 0.4/0.5 in parallel → 1.1 → 1.2 and 1.3 → 1.4 → 1.5 → 2.1 → 2.2 → 2.3 → 3.1 → 3.2 → 3.3 → 3.4.

After phase 3 you'll have the product working for one person. Then phases run in the order GOAL.md section 5 sets: S14 on its date, 4, 6, 7, 5, 8, 9, 10.

Phase 4: 4.1 → 4.2/4.3 and 4.4 side by side → QA.

Phase 6: 6.1 → 6.2 and 6.3 side by side → QA. 6.1 can be built while phase 4 waits for keys; 6.2 waits for phase 4 to merge.

Phase 7: 7.1 → 7.2, and 7.3 → 7.4 beside them once the Stripe key is in → QA. 7.1 and 7.2 can be built while phases 4 and 6 wait.

Phase 5: 5.1 → 5.2, 5.3 and 5.4 side by side → QA. 5.1 can be built before the owner's Nango integrations exist; connecting each tool waits for them.

Phase 9: 9.1 → 9.2 → 9.3 (only if 9.2 finds a gap in our code) → QA. 9.1 and 9.2 run on local Supabase, so they can be built while phase 8 waits on the owner for QA; phase 9 QA waits for phase 8 to merge.

Phase 10: the review-fixes branch merged → 10.1 and 10.2 side by side, with the owner's steps and 10.3 running in parallel → QA on the preview → launch day: production migrations pushed, the production database switched in for Production, the owner's yes → merge → 10.4 go-live check on the domain → 10.5 first 100.
~~~~~~
