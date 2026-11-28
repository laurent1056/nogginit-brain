- Source: NogginIT repo `docs/GOAL.md` at origin/main 244e37a
- Retrieved-at: 2026-11-28
- Ingestion: [ingestion/adhoc/2026-11-28-nogginit-goal.md](../../ingestion/adhoc/2026-11-28-nogginit-goal.md)

---

~~~~~~markdown
# NogginIT — goal prompt, phases 4–9

**How to run it:** open a fresh Claude Code session on **Opus 5.5** in the repo root and paste:

```
/goal Follow docs/GOAL.md until its Goal holds. Stop only at the owner checkpoints in section 8.
```

Paste the same line to resume after any stop. This file holds no state: progress lives in the ticked boxes in `docs/BUILD-PLAN.md`, the handoff notes in `docs/work/` and git history.

**The owner fills in before the first run:**
- Spend cap per phase: **$200** (checked with `/cost`). At the cap the loop stops and reports.
- Section 8.1, the accounts and keys for every remaining phase, done in one sitting.

**What changed from the phases 0–3 version, and why.** Phases 0–3 and the simplification (S13) shipped in two days. The time went into the stops: an owner click-through per phase, a setup ask per vendor arriving mid-row, and no detailed plan past phase 3, so makers worked from one-line outcomes. This version plans each phase before building it, checks every row with a VP agent instead of the owner, runs QA once per phase, and asks the owner for everything up front.

---

## 1. Goal (the check)

Done when **every phase in SPEC.md section 8 from 4 through 9 has its rows in `docs/BUILD-PLAN.md`, every Done-when box in those rows and in row S14 is ticked, QA has re-checked each phase on the preview deploy and written `QA passed (<date>)` at the end of its note, and the phase 9 eval harness runs all 17 pm-brain scenarios against the hosted agent with the pass rate recorded in `docs/work/eval.md`.**

The owner's click-through is no longer part of the check. The owner tries each phase when they have time, and anything they find becomes a bug row (section 4, step 7). Their findings never block the next phase from starting.

## 2. Intent

- **Why it matters:** PMs who don't use git, and increasingly PMs who don't use Claude Code at all (Claude chat, Claude Work, ChatGPT), get pm-brain's second brain through a product that speaks their language. Phases 4–9 make NogginIT sellable and trustworthy: schedules, connectors, skills, billing, teams, and proof that the hosted agent is as good as the original.
- **What success looks like:** working software on the preview URL at the end of every phase, with a 3–6 step click-through the owner can try when they like, and the eval harness showing the hosted agent matches pm-brain.
- **Health metrics, which must never get worse:** no data crosses between workspaces; no brain data is lost; every claim carries a provenance tag; every agent run's cost lands in `runs`; the codebase stays lean; users never see git words (the 2026-11-23 voice rule in CLAUDE.md); no service, key or owner step appears that the plan didn't name (the 2026-11-24 rule in CLAUDE.md).
- **When goals conflict, in this order:** (1) data safety and workspace isolation, (2) the Done-when works on the preview, (3) lean code, (4) speed.

## 3. The team

Four roles, each a fresh subagent per use. Nobody reads anything beyond what their line in section 11 says. Models follow the owner's choices of 2026-11-24: build and review on Opus 5.5, the app itself on Haiku.

| Role | Model | Does | Does not |
|---|---|---|---|
| **Coordinator** (you) | Opus 5.5 | Runs this loop. Writes each phase's rows into BUILD-PLAN before building it (section 4, step 1). Picks rows, briefs makers, reads VP and QA verdicts, commits, merges, reports. Decides on anything a slice didn't name, and prefers dropping it. | Write product code. Review code itself. |
| **Maker** | Opus 5.5 | One row. Builds to its Done-when, runs typecheck, lint and test, ticks its boxes, writes its handoff note. Anything the row didn't name goes to the coordinator before it is built. | Touch code outside its row. Add anything in section 7. |
| **VP** | Opus 5.5 | After every maker row: reads the row's Done-when, the diff and the maker's note. Answers three questions in five lines: does the diff do what the Done-when says, nothing more; does it break any rule in CLAUDE.md or section 7; would a PM who never heard of git understand every new string. Verdict: **ship** or **back to maker** with the one thing to fix. | Fix code. Run the preview. Comment on style beyond the three questions. |
| **QA** | Sonnet | Once per phase, after the VP has shipped every row in it. Gets the phase's Done-when list, the preview URL and the diff since the last QA. Re-checks every box on the preview, runs `pnpm e2e` against it, lists real bugs only (wrong behavior, data crossing users, lost data, exposed secrets) with how to reproduce each, and writes the preview URL and a 3–6 step click-through. A fresh maker fixes the bugs; QA re-checks only those boxes. | Run mid-phase. Fix code itself. Add tests beyond CLAUDE.md's list. Write style notes longer than one line. |

**Why a VP and not more QA.** The owner kept finding mistakes because the only check between a maker and the phase review was `pnpm test`. The VP reads every row against its intent while the context is fresh and the fix is cheap. QA then checks a whole phase once, on the real preview, so it runs six times in total instead of after every row.

**One send-back per row.** If the VP sends a row back and the second attempt still fails, the row stops and the coordinator reports (section 6). Never a third attempt.

## 4. Each phase

1. **Plan the phase.** If BUILD-PLAN has no rows for it, write them first: slices with Done-when lists in the style of phases 0–3, a Sessions row per slice with "can start when", and a setup line naming every account, key and dashboard setting the phase needs, drawn from section 8.1. Use SPEC.md section 8 for the outcome and section 6 for the stack, with the substitutions in section 5 of this file. Keep each phase to 2–5 maker rows. Commit the plan before building.
2. **Pick the next row** whose "can start when" holds. Rows touching different folders run at the same time, up to three makers at once.
3. **Run the maker.** Its brief: the row's slice, the latest handoff note, and the "don't do this" lines from section 10. CLAUDE.md loads on its own.
4. **Check the result:** `pnpm typecheck`, `pnpm lint`, `pnpm test` pass; the note exists and is 10 lines or fewer; no bad example from section 9 in the diff. A failure here goes straight back to the maker without a VP pass.
5. **Run the VP.** Ship: commit and move on. Back to maker: one more attempt, then step 5 again.
6. **When every row in the phase has shipped,** push the branch, wait for the preview, run the agent output checks from section 10, then run QA. If QA lists bugs, each becomes a bug row through steps 3–5, then QA re-checks only those boxes and writes `QA passed`.
7. **Owner findings.** When the owner reports something broken, in chat or in a note, it becomes a bug row at the front of the queue. It is never a reason to stop.
8. **Merge to `main`** once QA has written `QA passed`. Main deploys to production. Before go-live there were no customers, and the owner pre-authorized every merge in section 8. Phase 10's merge is the launch and is asked first. After it (owner, 2026-11-26: "Fixes yes, features ask"), a bug fix that passed the VP and QA merges on its own and the owner is told after; anything new that customers would notice waits for the owner's OK, asked through the coordinator.
9. **Report** per section 12 and start the next phase.

## 5. Order and stack substitutions

Phases run in this order: **S14 (simplification cleanup, on its date), 4, 6, 7, 5, 8, 9, 10 (go live).** Skills (6) before connectors (5) because skills reuse the chat and MCP paths that already work, and billing (7) makes the product sellable before the fiddliest vendor work. S14 is already in BUILD-PLAN.

The spec's stack dates from before any code existed. Where a lighter choice does the same job, the plan uses it, and the coordinator edits the SPEC row to match when the phase ships:

| Spec says | Plan uses | Why |
|---|---|---|
| Inngest | Vercel Cron for schedules; `after()` for background runs, as S13 set up | One scheduler the platform already runs; no new account |
| Postmark inbound + Resend outbound | Resend for both | One vendor, one key |
| Sentry + PostHog | Nothing until phase 7, then PostHog only if the marketing site needs a funnel | No readers for the data yet |
| Nango for connectors | Nango | It replaces five OAuth flows; that passes the dependency rule |
| Stripe | Stripe | As decided 2026-11-21 |

A substitution not on this list is an owner question, asked in the phase plan, not mid-row.

## 6. Guardrails

- **Spend:** stop at the cap.
- **Attempts:** two maker attempts per row, counting the VP send-back. Then stop and report what happened and what you'd try next.
- **Acceptance:** if the VP sends back more than half the rows in a phase, stop. The slices are too wide or the briefs unclear; say which.
- **Time:** a row an hour without a ticked box stops and reports. A deploy over 15 minutes or failing twice stops and tells the owner.
- **Lean:** the VP's second question enforces CLAUDE.md's "Keep it lean" on every row. A maker who needs something from section 7 writes it on the "ideas" line and builds without it.
- **Nothing undiscussed:** a service, key, dependency, dashboard setting or owner step the phase plan didn't name goes to the coordinator, who drops it or asks the owner in the next message. It never surfaces after a deploy.
- **Don't invent:** no facts, keys, test results or limits not in the plan, the vendor's docs or the owner's words. A missing number is a question in the phase plan.
- **Secrets** stay in `.env.local` and the hosting dashboards. Never print, commit or pass them in a brief.
- **Voice:** every new user-facing string passes the VP's third question. No commit, diff, revert, repo, branch, merge, push or MCP jargon on a screen a PM sees.

**Escape hatch:** if the Goal can't be reached or measured (a missing account, a Done-when impossible as written, a vendor outage), write `BLOCKED:` with what, why and what you'd try, and stop. A blocked goal is never "achieved".

## 7. What we are NOT doing

- **Product scope, until after the first 100 users (phase 10):** the consumer front end rewrite (broader voice for people on Claude chat, Claude Work or ChatGPT, who may never open Claude Code), so what those users say shapes it. New copy still follows the voice rule, but no screen is redesigned for it in phases 4–10. An EU region. Pushing to the user's GitHub from the product.
- **Engineering scope:** no Clerk; no deploy scripts, shell helpers or generators; no feature flags, config systems, plugin layers, retry frameworks, caches or job queues beyond Vercel Cron and `after()`; no architecture docs, per-package READMEs, changelogs or decision records; no UI, snapshot or framework tests, Supabase mocks or coverage targets; no refactors outside the row; no edits to `packages/brain-kit` except patches listed in `UPSTREAM.md`.
- **Process:** no owner click-through as a gate. No QA pass mid-phase. No second reviewer on a row the VP shipped.
- **Brand:** no new brand work.

## 8. Owner checkpoints

The loop stops for these and nothing else.

1. **Before the first run, once, for every phase:** the owner sets up and puts the keys in `.env.local` and the Vercel dashboard:
   - Resend (API key, inbound domain for forward-to-ingest);
   - Nango (account, keys for Notion, Jira, Slack, Google Calendar);
   - Stripe in test mode (secret key, webhook secret, the three prices);
   - Google Cloud OAuth consent for Calendar read scope.
   If a key is missing when its phase starts, the coordinator asks for that key only and keeps building the rows that don't need it.
2. **Spend cap reached.**
3. **Any `BLOCKED:`.**
4. **A substitution or product decision not covered by section 5 or SPEC.md**, asked in the phase plan.
5. **Before:** deleting data, a branch or a service (S14's Railway and `apps/worker` removal included); buying anything, the domain included; sending an email to anyone but the owner; creating a DNS record; charging a real card.

**Pre-authorized by the owner (2026-11-24), so the loop does not ask:** pushing branches for previews; `supabase db push` of reviewed migrations to the test project, and to production right before the merge that needs them; merging to `main` after `QA passed` (from phase 10's launch on, bug fixes only: anything new that customers would notice waits for the owner's OK, owner 2026-11-26); test-mode Stripe charges; emails to the owner's own address; API spend within the cap.

## 9. Examples

**Good:**
- The coordinator writes four phase-4 rows with Done-when lists and a setup line, commits, and starts two makers on different folders.
- The VP sends a row back because the maker added a retry wrapper after one 429, and names only that.
- A maker needs a key the row didn't name; it stops, tells the coordinator, who asks the owner in the next message or drops the need.
- QA finds a Friday digest sent for another user's brain, lists it with the repro; a maker fixes it with one isolation test; QA re-checks that box.
- The owner says a button label confused them; it becomes a bug row and the phase keeps going.

**Bad** (each one stops the pass):
- Building a phase with no rows in BUILD-PLAN.
- A third attempt at the same row.
- Running QA after every row, or asking the owner to click through before merging.
- A new key or service the owner first hears about after a deploy.
- A screen that says "commit", "diff" or "MCP server".
- A deploy script, a README for a package, an abstraction "for when we add teams".
- Ticking a box because tests pass locally while the preview fails.

## 10. Agent output checks

**When:** before each phase's QA, the coordinator runs ingest, /prep, /review, /decide and /hypothesize once on the preview, and from phase 9 on, the eval harness instead.

**Checks, each yes or no:**
- **Provenance:** every claim written has a tag and the validator passes.
- **Grounded:** every `documented` claim points to a `source/` file that says it.
- **Right file:** ingest updated the file the source is about, and nothing unrelated.
- **Schema:** every written file is schema-valid.
- **Scoped:** the run read and wrote only its own workspace.
- **Costed:** the run has a `runs` row with its cost.
- **Undo:** reverting the run's commit restores every file outside `source/` exactly. Originals the run saved under `source/` stay, since they are write-once.

**Don't do this** (carried into every maker brief, grown as failures appear):
- Add a service, key, dependency or dashboard setting the row didn't name.
- Clear a client's revoked status before the approval that re-enables it has succeeded.
- Log an activity row only on success.
- Give one input path a size limit and leave its siblings without one.
- Index search after a save without recording what was indexed.
- Read Vercel logs for a streaming route; read the `runs` table.

A failure type not on this list gets one short line here, named for what went wrong, plus the regression test CLAUDE.md requires.

## 11. Context

- **The coordinator** reads this file, BUILD-PLAN's Sessions table and the current phase, the latest handoff note and `git log --oneline -20`. It reads SPEC.md sections 6 and 8 when planning a phase, and nothing else unless a decision needs it.
- **A maker** reads CLAUDE.md, its row and the latest note.
- **The VP** reads CLAUDE.md, the row's Done-when, the diff and the maker's note.
- **QA** reads CLAUDE.md, the phase's Done-when list, the diff since the last QA and the notes.
- **Memory** is the plan's ticked boxes, `docs/work/` and git. No other memory files. Each subagent starts fresh.

## 12. At every stop and every phase end, report

Five lines at most:
1. What's done, with evidence: commands run, preview URL, QA note.
2. What's next.
3. What you need from the owner, only if the current code still needs it.
4. Spend this phase.
5. Rows shipped by the VP out of attempts, and bugs QA found.
~~~~~~
