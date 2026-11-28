- Source: Briefing written by Claude in a chat session on 2026-11-28 to bring a new project up to speed on NogginIT. A snapshot of this brain (nogginit-brain repo, commit `ad35cb8`). Received as `~/Downloads/nogginit-brain-briefing.md`.
- Retrieved-at: 2026-11-28
- Ingestion: [ingestion/adhoc/2026-11-28-nogginit-brain-briefing.md](../../ingestion/adhoc/2026-11-28-nogginit-brain-briefing.md)

---

~~~~~~markdown
# NogginIT brain: briefing for a new project

**Snapshot:** 2026-11-28. Taken from the nogginit-brain repo at commit `ad35cb8` ("feat: initialize PM brain"). The repo is committed locally and has not been pushed to GitHub.
**Purpose:** gets a new project up to speed on NogginIT: where it stands, what the owner has decided, what's still being tested, and how the brain is kept.
**Source of truth:** the brain itself. If this snapshot and a newer brain page disagree, go with the brain and tell the owner the two differ.

## How to read this

- Every section names the brain page it comes from, as a path inside the nogginit-brain repo.
- Each claim carries one of these labels:
  - **Decision:** the owner decided it. The date and the owner's own words are given where the brain records them.
  - **Observation:** a recorded fact, such as a count, a date or a shipped change.
  - **Inference:** Claude's reading of the sources. Nobody stated it.
  - **Proposal:** Claude suggested it and the owner has **not** accepted it.
- Quotes in "double quotes" are the owner's exact words as the brain records them. Don't paraphrase them into new quotes.
- Where the brain has nothing on a topic, this brief says so. Don't fill those gaps with guesses.

---

## 1. NogginIT in brief

*Pages: `knowledge/market/landscape.md`, `knowledge/users/personas.md`, `knowledge/users/segments.md`, `knowledge/org/tools.md`*

### What it is

NogginIT is a hosted "second brain" for product managers, at getnogginit.com.
- It is built on phuryn/pm-brain (MIT) and modeled on GBrain (gbrain.io).
- It keeps a product's strategy, hypotheses, decisions and stakeholders in one place. Claude reads that before it answers and updates it afterward.
- Users can also connect their own Claude, ChatGPT or Cursor to it over MCP.

The SPEC's positioning line (**Decision**): "The second brain from pm-brain, without the terminal or git."

### Who it's for

- **Now (Decision):** "PMs who don't use git" (SPEC §2).
- **Later (Decision):** people on Claude chat, Claude Work or ChatGPT who may never open Claude Code. They come after the first 100 users (GOAL §7).
- **No observed user behavior yet.** Both personas are the audience the spec chose, plus inference.

### Plans and prices (Decision, SPEC)

| Plan | Price | AI cost per month |
| --- | --- | --- |
| Trial | 14 days, card required | — |
| Solo | $19/mo | about $8 |
| Team | $79/mo, a shared team brain | about $40, pooled |
| Enterprise | by contact | — |

The **FOUNDING code** gives 50% off for 3 months, on Solo and Team only. It stops after 100 uses.

### What it runs on (Observation)

| Service | What it does |
| --- | --- |
| Vercel | Next.js hosting, deploys, logs, cron |
| Supabase | Auth (Google and email link), Postgres, Storage. Every brain lives here. |
| Stripe | Subscriptions, trials, promotion codes, top-ups. Used directly, not through Clerk. |
| Resend | Product email: the Friday digest and forward-to-add |
| Anthropic | The app's model calls, on Haiku |
| Nango | Connectors: Notion, Jira, Slack, Google Calendar |
| Google Cloud | OAuth sign-in and Calendar read access |
| Namecheap | Domain and DNS |

There is no analytics, uptime or error service. That was a decision.

### Who builds it (Decision)

*Page: `knowledge/org/team.md`*

- **The owner is Laurent Courtines.** They decide product, spend, launch, and anything customers would notice.
- **Claude roles,** each a fresh session:
  - Coordinator (Opus 5.5)
  - Maker (Opus 5.5)
  - VP reviewer (Opus 5.5)
  - QA once per phase (Sonnet)
- **The app itself runs on Haiku.**
- The brain records no one else working on NogginIT.

---

## 2. Where things stand

*Pages: `knowledge/product/metrics.md`, `knowledge/product/roadmap.md`, `knowledge/product/features/go-live-check.md`*

### Launch (Observation)

- NogginIT launched on 2026-11-27 at about 09:45 UTC, with PR 27 in the NogginIT code repo.
- Shipped since launch:
  - PR 28: checkout with managed payments off
  - PR 29: "Manage billing" shows only once there's a plan, plus "Delete your brain"
  - PR 30: word addresses
  - PR 31: sign out
  - PR 32: Filey moments

### Launch-day numbers, 2026-11-27 (Observation)

- 4 sign-ins and 4 brains. **Inference:** all four are the owner and go-live test accounts.
- 0 AI tools connected, 0 tool connections, 0 files added.
- 1 Solo trial using FOUNDING, ending 2026-12-11.
- 0 paying.
- The north-star value is **unknown**. No weekly report has been written yet.

### Go-live check on production (Observation)

- **Passed:**
  - email sign-in
  - founding code plus a Solo trial
  - a $10 top-up (refunded)
  - the contact form
- **Still open:**
  - Google sign-in, and cancel on a second account
  - hello@ forwarding
  - MCP
  - connectors (these also wait on owner step 7)
  - export and delete

### Owner steps still open (Observation)

- **6:** Anthropic production key with the $300 cap
- **7:** Nango production
- **9:** Google Cloud production callback, origin, publish
- **11:** Resend limits
- **14:** see the next point

**The brain describes step 14 two ways** (found while writing this brief; nobody has resolved it):
- `knowledge/strategy.md` calls it "Google logo".
- `knowledge/product/features/first-100.md` and `hypotheses/first-100.md` (H-U2) call it Calendar verification, meaning Google approving Calendar's read-only access.

Ask the owner which it is. Don't pick one.

---

## 3. Priorities and non-goals

*Page: `knowledge/strategy.md`*

### North star (Decision)

**Brains active this week:** a brain with a save in the last 7 days. The coordinator reports it weekly in the NogginIT repo's `docs/work/S48.md`, alongside sign-ups, trials, paying and cancelled.

### Priorities for the next 1–2 quarters

1. **First 100 users.** The owner shares the link and the FOUNDING code. Weekly numbers and feedback are collected, and bugs become plan rows. Success is 100 sign-ups.
2. **Finish the go-live check.** Every open path passes once on production.
3. **Close the open owner steps:** 6, 7, 9, 11 and 14.

### Not doing (Decision)

- **Before the first 100 users:** the consumer front-end rewrite, an EU region, or pushing to the user's GitHub from the product.
- **Engineering:** no Clerk, and no deploy scripts, shell helpers or generators. No feature flags, config systems, plugin layers, retry frameworks, caches, or job queues beyond Vercel Cron and `after()`.
- **Brand:** no new brand work.
- **Services:** no visitor analytics, uptime or error service for now (owner: "Not now").
- **Slack** stays hidden.
- **Features** wait for the owner's pick. Fixes go ahead.

---

## 4. Decisions on record

*Folder: `decisions/`. Each file has its context, the options, the evidence, and what would reverse it.*

| Date | Decision | Owner's words | What would reverse it |
| --- | --- | --- | --- |
| 2026-11-21 | Supabase Auth (Google and magic link) plus Stripe used directly. Not Clerk. | (the spec's reasons: card-required trials and one-time top-ups, row security, users stay in NogginIT's own database) | Team brains moving earlier in the plan |
| 2026-11-23 | The app's AI (chat, filing, AI tools) runs on `claude-haiku-5-5`. A setting can override it; changing it is the owner's call. | "not for coding, just for the api costs"; on 2026-11-24, "lowest cost and fastest for the end user" | Users say Filey's answers are weak, and a larger model passes clearly more of the 17 eval scenarios at a cost the AI cap can carry |
| 2026-11-24 | Opus 5.5 builds, reviews and coordinates. QA runs on Sonnet. The app stays on Haiku. Build cap is $200 per phase. | "lets code with opus 5.5" | The owner names another coding model, or a phase goes over $200 |
| 2026-11-26 | **Launch shape.** See the list below this table. | "Hide Slack for now."; "Fixes yes, features ask" | — |
| 2026-11-27 | No visitor analytics | "Not now (Recommended)" | The owner wants to measure where sign-ups come from, for example before a paid test or a Product Hunt launch |
| 2026-11-27 | Launch on the individual Stripe account; switch it to the company, Cup of Joe Solutions LLC, after launch. No date is set. | "Fix it after launch (Recommended)" | Nothing reverses it. It ends when the switch is done, and it becomes urgent if Stripe asks for business details before payouts. |

**What the 2026-11-26 launch shape set:**
- Anyone with the link can sign up. FOUNDING is the offer for the first 100.
- AI spend is capped at $300 a month, to be raised as paying customers grow.
- After launch, fixes that pass review and testing go live on their own. Anything new customers would notice waits for the owner's OK.
- There is one empty production project. Previews use the test database, Stripe test mode and Nango dev.
- Slack is hidden.

**Accepted risk (Decision, 2026-11-23):** Haiku passes 4 of 17 eval scenarios. No one has measured yet whether that matters to real users.

---

## 5. Hunches being tested

*Folder: `hypotheses/`. All are active and none is resolved.*

### `hypotheses/first-100.md`

Every item here comes from Claude's growth draft of 2026-11-28. **They are Proposals to test, not agreed bets.**

- **H-V1** (low confidence): a useful give-back inside the 14-day trial turns trials into paid plans.
  - Test: after 20 trials end, compare what payers did in week 1 with what leavers did.
- **H-U1** (low): done-with-you setup lifts week-1 activation and trial-to-paid.
  - Test: offer setup to the first 20 people, and let the next 20 set up on their own.
- **H-U2** (low): Google's warning screen on Calendar puts some people off connecting it.
- **H-B1** (medium): the $300 AI cap could be reached if many trials start in one month. A trial includes about $3 of AI, so 100 trials at full use is $300 on its own.
- **H-B2** (medium): founding members barely cover their AI cost. Founding Solo brings in $9.50 a month against up to $8 of AI, which leaves about $0.85 after Stripe fees.
- **H-O1** (low): active founding members will pass the code to a PM friend.
- **H-O2** (low): one positioning line pulls more trials than the other. The two lines are "Evidence, not hunches" and "Make the AI you already use know your product".

### `hypotheses/go-live-check.md`

- **H-F1** (medium, Inference): the paths still open work on production as they did on the preview.

### `hypotheses/consumer-voice-rewrite.md`

- **H-V1** (medium): what the first 100 users say should shape the rewrite. This is the owner's stated reason for waiting.
- **H-U1** (medium): git words in the product confuse PMs who don't use git.
  - Owner, 2026-11-23: "I don't want to show people diff files… more consumer language and style."
  - No user has said this yet.

---

## 6. Open tensions

*Page: `knowledge/strategy.md` § Tensions. All are open as of 2026-11-28. Bring them to the owner; don't settle them yourself.*

**(a) Launched, but 11 of Phase 10's Done-when boxes are unticked.**
- The unticked boxes include "The owner said yes to the launch merge" and the first weekly report.

**(b) The SPEC's stack is older than the GOAL's.**
- The SPEC still names Inngest, Postmark, Sentry and PostHog.
- The GOAL replaced them with Vercel Cron and `after()`, Resend only, and no analytics.

**(c) Trial with or without a card.**
- SPEC line 92 leaves the card optional.
- SPEC lines 37 and 150, and the live product, require a card.

**(d) Growth-draft ideas vs. "features ask".**
- The draft proposes a viral loop through shared outputs and an "invite your team" nudge.
- Both would be new features, so they need the owner's pick. The GOAL names neither.

**(e) Two definitions of an active brain.**
- **Decision (S48):** a save in the last 7 days.
- **Proposal (growth draft):** "weekly active brains", meaning something went in **and** something useful came out.

**(f) Step 14's wording.** New in this brief; see §2.

---

## 7. Waiting on the owner

*Pages: `stakeholders/laurent-courtines.md` § Open asks, `knowledge/product/features/first-100.md`*

### Unanswered asks

- **"first-100 outreach or referral program?"** This is the growth draft's first ask. Nothing has started on either.
- **The open owner steps:** 6, 7, 9, 11 and 14, plus the rest of the go-live click-through.

### Proposals not accepted (Claude's growth draft and positioning pass)

- **Success target:** by 28 Feb 2027, all 100 founding codes are used, at least half of those people pay after their trial, and they're active in a normal week.
- **Draft window:** 30 Nov 2026 – 28 Feb 2027.
- **Referral tracking:** one promotion code per channel, marked "needs your OK".
- **Positioning:** five ideas, led by "Evidence, not hunches".
- **Activation definition:** "weekly active brains". This is tension (e).

---

## 8. How the owner wants work done

*Pages: `stakeholders/laurent-courtines.md`, `rules/prioritization.md`, `rules/shipping.md`, `rules/writing.md`, the brain's `CLAUDE.md` § Operating preferences*

### In the owner's words

| Date | Quote | What it means for this project |
| --- | --- | --- |
| 2026-11-23 | "I want you to keep moving." | Act, then tell them. |
| 2026-11-23 | "don't give me instructions that I don't need to do." | Ask only for steps that are still needed. If a step stops being needed, say so right away. |
| 2026-11-24 | "You keep adding new things that we did not discuss." | Nothing new gets added without asking first. |
| 2026-11-26 | "Fixes yes, features ask" | Bug fixes ship on their own; features wait for the owner's pick. |
| 2026-11-27 | "keep everything simple and ship." | Keep it simple and ship. |
| 2026-11-23 | "I don't want to show people diff files… more consumer language and style." | Customers never see git words. |

### Autonomy (Decision)

The default is act and tell. Ask first only for:
- anything that goes outward (publish, send, post, push)
- real spend over $10
- anything that can't be undone

Asks go as cards with options, recommended option first.

### Always ask first (Decision, GOAL §8)

- deleting data, a branch or a service
- buying anything
- emailing anyone but the owner
- creating a DNS record
- charging a real card

### When goals conflict, in this order (GOAL §2)

1. Data safety and workspace isolation
2. The Done-when works on the preview
3. Lean code
4. Speed

### Words users see

- No git words such as commit, revert or diff. Use consumer language.
- The tone to match is gbrain.io.
- Skills for the later rewrite come only from phuryn/pm-brain, phuryn/product-engineering and phuryn/work-humanizer.

### Feature requests

- They go on the weekly note's ideas line.
- Nothing is built unless the owner picks it.

---

## 9. How the brain is organized

*Pages: the brain's `CLAUDE.md` and `INDEX.md`*

### Folder layout

```
source/adhoc/        verbatim copies of what came in. Write-once, never edited.
ingestion/adhoc/     one record per source: what it says, what was taken from it
knowledge/
  strategy.md        north star, priorities, non-goals, tensions
  product/           roadmap.md, metrics.md, features/<slug>.md
  users/             personas.md, segments.md, insights.md
  market/            landscape.md, trends.md
  org/               team.md, rituals.md, tools.md
decisions/           one file per decision (see _SCHEMA.md)
hypotheses/          one file per feature, hunches grouped by risk area
stakeholders/        one page per person
rules/               prioritization, data, shipping, writing, discovery
.claude/commands/    ingest, prep, review, decide, hypothesize, ideate, risk, plan, strategy-check
```

### Sources ingested so far

All six were ingested on 2026-11-28:
- NogginIT SPEC
- BUILD-PLAN
- GOAL
- the project `CLAUDE.md`
- the coordinator notes
- Claude's growth-strategy draft

There are no interviews, user feedback or usage data yet.

### Rules for writing to the brain

- **Everything new enters through `source/`.**
  - Add a verbatim copy there.
  - Write an `ingestion/` record for it.
  - Only then update `knowledge/` pages.
  - Never edit a file in `source/`.
- **Every claim carries a provenance tag.** Use one of:
  - `[source/adhoc/<file>](<link>)`
  - `(stakeholder-verbal, <name>, <date>)`
  - `(chat, no artifact)`
  - `(industry-knowledge)`
  - `(intuition, PM, <date>)`
- **Keep the labels apart:** Observation, Interpretation, Hypothesis, Decision, Assumption and Proposal.
- **Promote to `knowledge/` only when an item meets the bar.** It has to be recurring, decision-relevant, seen in more than one source, and useful beyond one session. One-off notes stay in `ingestion/`.
- **Weigh evidence in this order** (`rules/data.md`):
  1. Direct customer evidence
  2. Product analytics
  3. Stakeholder opinions
  4. Market signals
  5. Speculation
- Recorded decisions also outweigh a single new anecdote.
- **Ask the owner** before changing a recorded decision or rewriting what someone else thinks.
- A hook in the brain checks the schema on every write.

### What to send back into the brain

Write these down with the date and the exact words, so they can be ingested:
- anything the owner decides in this project
- meeting or interview notes
- feedback from the first 100 users

---

## 10. Gaps: things the brain doesn't know yet

- **User evidence:** none yet. `knowledge/users/insights.md` is empty, and persona behaviors and pain points are TODO.
- **Activation:** not defined. See tension (e).
- **Referral:** nothing tracks it yet.
- **Weekly numbers:** no weekly report has been written, so retention and the north star have no values.
- **Discovery:** `rules/discovery.md` has no cadence and no place for transcripts.
- **Owner's routine:** the brain records no review day or standing calls.
- **Counts:** whether the test accounts are left out of them isn't decided.
- **The rewrite:** it has no success metric beyond "a tone that matches gbrain.io".
- **Owner step 14:** what it is. See tension (f).

---

## 11. Off-limits

*Page: the brain's `CLAUDE.md` § Off-limits*

- No API keys, tokens, passwords or secrets in the brain, even when a source says where they live.
- Don't copy account ids, tax ids or bank details out of `source/` into `knowledge/`.
- Don't store sensitive personal details such as addresses, phone numbers, financial details, government IDs or medical information.
- Don't summarize documents marked `confidential` into `knowledge/`.
- Stakeholder names, work emails and organizational context are fine when the work needs them.
~~~~~~
