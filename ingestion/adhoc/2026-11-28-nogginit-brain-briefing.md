# Ingestion — Brain briefing for a new project (Claude's snapshot of this brain)

- **Source:** [source/adhoc/2026-11-28-nogginit-brain-briefing.md](../../source/adhoc/2026-11-28-nogginit-brain-briefing.md)
- **Date of artifact:** written 2026-11-28 in a Claude chat session; a snapshot of this brain at commit `ad35cb8`
- **Kind:** adhoc (a summary of this brain, not new evidence)

## Summary
- **Observation:** The brief restates the brain for a new project: what NogginIT is, where launch stands, priorities and non-goals, the six decisions, the three hypotheses, tensions (a)–(e), the owner's open steps, how the owner wants work done, the brain's layout, gaps and off-limits. It says the brain wins when the two disagree.
- **Interpretation:** It brings no new evidence. Every claim comes from pages already here, so it must not raise any hypothesis's confidence or count as a second source for anything.
- **Observation:** It names one new tension, (f): owner step 14 is "Google logo" in [strategy](../../knowledge/strategy.md) priority 3, and Calendar verification in [first-100](../../knowledge/product/features/first-100.md) and [H-U2](../../hypotheses/first-100.md). It tells the reader to ask the owner and not pick one.

## Step 14: what the sources say
- **Observation:** The build plan's owner step 14 submits Google Calendar's read-only access for Google's review once Privacy is live. Its branding step says to leave the logo empty for now, because adding one makes Google review the screen first. [source/adhoc/2026-11-28-nogginit-build-plan.md](../../source/adhoc/2026-11-28-nogginit-build-plan.md)
- **Observation:** Among the owner's answers on 2026-11-27: "Google logo with step 14 (file sent)". [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)
- **Interpretation:** The two names may be one step. Step 14 is the Calendar verification, and the owner chose to add the Google logo at the same time, since a logo sends the screen to Google's review anyway. Strategy names only the logo; first-100 names only the verification.
- **Decision:** The owner confirmed the wording "Calendar verification, with the Google logo" on 2026-11-28, in this chat. Tension (f) is closed.

## Where the brief differs from the brain's rules
- **Observation:** Promotion bar. The brief (§9) requires an item to be "recurring, decision-relevant, seen in more than one source, and useful beyond one session." [CLAUDE.md § Memory promotion](../../CLAUDE.md) lists five criteria and doesn't say all must hold. The brief is stricter.
- **Observation:** Evidence order. The brief (§9) gives the five tiers from [rules/data.md](../../rules/data.md), plus "Recorded decisions also outweigh a single new anecdote." [CLAUDE.md § Evidence hierarchy](../../CLAUDE.md) puts the owner's decisions first and `knowledge/strategy.md` second, above customer evidence. The brief leaves strategy out.
- **Interpretation:** `rules/data.md` ranks kinds of evidence; CLAUDE.md gives the full order. A project working only from the brief would rank strategy lower than the brain does. The brief's own rule (the brain wins) covers both differences.

## Gaps
- **Observation:** Every gap in the brief's §10 is already a TODO here, so nothing new is added:
  - Discovery cadence and where transcripts go: [rules/discovery.md](../../rules/discovery.md)
  - The owner's review day and standing calls: [knowledge/org/rituals.md](../../knowledge/org/rituals.md)
  - Whether test accounts are left out of the counts: [rules/data.md](../../rules/data.md)
  - The rewrite's success metric: [knowledge/product/features/consumer-voice-rewrite.md](../../knowledge/product/features/consumer-voice-rewrite.md)
  - Activation, referral and weekly numbers: [knowledge/product/metrics.md](../../knowledge/product/metrics.md)
  - User evidence: [knowledge/users/insights.md](../../knowledge/users/insights.md) is empty

## Routed to
- Nothing promoted. The brief is built from the brain's own pages, so nothing in it meets the promotion bar.
- Step 14 reworded to "Calendar verification, with the Google logo" with the owner's OK: [knowledge/strategy.md](../../knowledge/strategy.md) priority 3 and [knowledge/product/features/first-100.md](../../knowledge/product/features/first-100.md) Dependencies.
