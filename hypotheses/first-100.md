# Hypotheses — First 100

## Meta
- Feature: [../knowledge/product/features/first-100.md](../knowledge/product/features/first-100.md)
- Status: active
- Created: 2026-11-28
- Last updated: 2026-12-05

> H-V1, H-U1, H-U2, H-B1, H-B2, H-O1 and H-O2 come from Claude's growth draft of 2026-11-28, which the owner has not accepted: treat them as proposals to test. H-V2, H-U3 and H-O3 (2026-12-01) belong to work the owner picked and is now live. H-O4 and H-B3 (2026-12-05) come from the marketing machine plan, which the owner is reviewing: proposals, not agreed bets.
>
> The weekly First-100 note was dropped on 2026-12-01 ([decision](../decisions/2026-12-01-no-weekly-report.md)). Tests below that read "the weekly note" get their numbers when the owner asks.

## Value risk

### H-V1 — A useful give-back inside the 14-day trial turns trials into paid plans
- **Origin:** Claude's growth draft, 2026-11-28 (proposal)
- **Confidence:** low
- **Evidence for:**
  - Every trial spans two Fridays, so the Friday review can land inside it (an inference in the draft)  [source/adhoc/2026-11-28-growth-strategy-draft.md](../source/adhoc/2026-11-28-growth-strategy-draft.md)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** Meeting prep only fires if Calendar is connected and the person is already in the brain. No trial has ended yet.
- **Test:** After 20 trials end, compare what payers did in week 1 with what leavers did.
- **Decision trigger:** If payers clearly had a give-back in week 1 and leavers didn't, keep that as the activation definition and fix the biggest week-1 drop-off.
- **Status:** active
- **Resolution:**

### H-V2 — Founder-signed emails get replies that say why people stall
- **Origin:** proactive (coordinator, 2026-12-01), with the six sign-up and trial emails
- **Confidence:** low
- **Evidence for:**
  - Every email is plain text from "Laurent at NogginIT" and asks for a reply that reaches the owner  [ingestion/adhoc/2026-12-01-phase-11-plan.md](../ingestion/adhoc/2026-12-01-phase-11-plan.md)
  - Plain, personal notes from a founder draw more replies than branded campaign mail  (industry-knowledge)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** Replies land in the owner's inbox through hello@; nothing counts them.
- **Test:** Replies to these emails per 20 people who got one, counted from the owner's inbox.
- **Decision trigger:** At least 2 replies per 20 people: keep asking a question in each email. None after 40 people: shorten the emails and drop the ask.
- **Status:** active
- **Resolution:**

## Usability risk

### H-U1 — Done-with-you setup lifts week-1 activation and trial-to-paid
- **Origin:** Claude's growth draft, 2026-11-28, experiment 1 (proposal)
- **Confidence:** low
- **Evidence for:**
  - The setup offer already exists on the site, so testing it costs only the owner's time  [source/adhoc/2026-11-28-growth-strategy-draft.md](../source/adhoc/2026-11-28-growth-strategy-draft.md)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** The draft guesses about 30 minutes of the owner's time per person. That is an estimate, not a measurement.
- **Test:** Offer setup to the first 20 people; let the next 20 set up on their own.
- **Decision trigger:** If the helped group activates and pays clearly more, build the help into the product (a feature, so it needs the owner's OK).
- **Status:** active
- **Resolution:**

### H-U2 — Google's warning screen on Calendar puts some people off connecting it
- **Origin:** Claude's growth draft, 2026-11-28 (inference)
- **Confidence:** low
- **Evidence for:**
  - Until Google approves Calendar's read-only access (owner step 14), Calendar shows a warning screen and stops at 100 users  [source/adhoc/2026-11-28-growth-strategy-draft.md](../source/adhoc/2026-11-28-growth-strategy-draft.md)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** The 100-user stop is fine for the first 100. Only the warning screen is the risk.
- **Test:** Share of trials with Calendar connected, from the weekly note.
- **Decision trigger:** If few trials connect Calendar, finish owner step 14 sooner.
- **Status:** active
- **Resolution:**

### H-U3 — Asking for a card loses people between sign-in and trial, and a next-day nudge with FOUNDING wins some back
- **Origin:** proactive (coordinator, 2026-12-01), with the "finish sign-up" email
- **Confidence:** low
- **Evidence for:**
  - The trial asks for a card at Checkout before the brain is built  [source/adhoc/2026-11-28-nogginit-spec.md](../source/adhoc/2026-11-28-nogginit-spec.md)
  - Asking for a card up front cuts trial starts compared with no card  (industry-knowledge)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** No one has signed up since launch, so the drop between sign-in and trial is unmeasured. The nudge goes 1–3 days after sign-in, only to confirmed addresses.
- **Test:** Of people sent the `finish` email (`email_sends`), how many start a trial within 3 days after it (`billing`).
- **Decision trigger:** Fewer than 1 in 10 after 20 nudges: try a different offer or ask the owner about a no-card trial. More than half of sign-ins never start a trial: raise the card question with the owner.
- **Status:** active
- **Resolution:**

## Feasibility risk
_(none yet)_

## Viability risk

### H-B1 — The $300 AI cap could be reached if many trials start in one month
- **Origin:** Claude's growth draft, 2026-11-28 (inference)
- **Confidence:** medium
- **Evidence for:**
  - The owner set the AI cap at $300 a month, to be raised as paying customers grow  [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)
  - A trial includes about $3 of AI, so 100 trials at full use is $300 on its own  [source/adhoc/2026-11-28-growth-strategy-draft.md](../source/adhoc/2026-11-28-growth-strategy-draft.md)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** $3 is an allowance ceiling. Real use per trial is unknown until the weekly note shows AI cost.
- **Test:** AI cost per week in the weekly note.
- **Decision trigger:** If monthly AI spend heads toward $300, ask the owner to raise the cap before a big share such as Product Hunt.
- **Status:** active
- **Resolution:**

### H-B2 — Founding members barely cover their AI cost for the first 3 months
- **Origin:** Claude's growth draft, 2026-11-28 (inference)
- **Confidence:** medium
- **Evidence for:**
  - Founding Solo brings in $9.50 a month against up to $8 of AI, leaving about $0.85 after Stripe fees  [source/adhoc/2026-11-28-growth-strategy-draft.md](../source/adhoc/2026-11-28-growth-strategy-draft.md)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** That assumes full use of the AI allowance. Actual cost per user is unknown.
- **Test:** AI cost against revenue per paying brain, from the weekly note.
- **Decision trigger:** If founding members use most of their allowance, the month-4 move to full price is the real test of the business.
- **Status:** active
- **Resolution:**

### H-B3 — AI-made ad creatives, cut and scaled by fixed rules, find a channel under $40 a trial within a $600 test month
- **Origin:** proposal (marketing machine plan, 2026-12-04), pending the owner's review
- **Confidence:** low
- **Evidence for:**
  - The plan's rules: $15 to prove a creative, cut under 1% click-through, double the budget every 3 days under $40 a trial, a weekly cut of the bottom 80%  [ingestion/adhoc/2026-12-05-marketing-machine-plan.md](../ingestion/adhoc/2026-12-05-marketing-machine-plan.md)
  - AI avatar ads cost about $1 to $12 each against $300 to $500 for a human creator's video  [ingestion/market/2026-12-04-ai-distribution-research.md](../ingestion/market/2026-12-04-ai-distribution-research.md)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** On hold: no ad money until the free posts bring 20 trials within 30 days ([decision](../decisions/2026-12-05-no-paid-until-proof.md)). The $40 ceiling is the growth draft's estimate, not data. Trials will be tied to ads through the sign-up source tag ([decision](../decisions/2026-12-05-signup-source-tag.md)). LinkedIn clicks for PM job titles are typically expensive.
- **Test:** After the proof, a paid test at an amount the owner approves, read per ad and per channel from the ad platforms and the sign-up tag.
- **Decision trigger:** A channel under $40 a trial after $40 spent: scale it within the cap. None by day 30: stop paid and keep organic.
- **Status:** active
- **Resolution:**

## Other risk

### H-O1 — Active founding members will pass the code to a PM friend
- **Origin:** Claude's growth draft, 2026-11-28, experiment 8 (proposal)
- **Confidence:** low
- **Evidence for:**
  - FOUNDING is one shared code that stops after 100 uses, so "100 codes, N left" makes the ask real (inference in the draft)  [source/adhoc/2026-11-28-growth-strategy-draft.md](../source/adhoc/2026-11-28-growth-strategy-draft.md)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** No referral ask has been sent. The owner hasn't chosen between outreach and referral.
- **Test:** Ask active founding members after their second Friday review; count codes used per week and how referred trials activate.
- **Decision trigger:** If almost no one refers, drop referral and rely on the owner's own outreach.
- **Status:** active
- **Resolution:**

### H-O3 — The skill pages bring sign-ups from search within three months
- **Origin:** proactive (coordinator, 2026-12-01), with the 67 skill pages
- **Confidence:** low
- **Evidence for:**
  - 67 public skill pages went live on 2026-12-01, each with its own title and description and listed in the sitemap  [ingestion/adhoc/2026-12-01-phase-11-plan.md](../ingestion/adhoc/2026-12-01-phase-11-plan.md)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** There are no visitor counts, so the only measure is Search Console's clicks and impressions. Whether the sitemap was submitted there is unrecorded.
- **Test:** Search Console clicks to `/skills/*` at one and three months.
- **Decision trigger:** Under 50 clicks at three months: stop adding search pages. Over 500: write more pages like the ones that get clicks.
- **Status:** active
- **Resolution:**

### H-O4 — An openly-AI Filey that runs its own accounts and reports real numbers earns more attention than a disguised account would
- **Origin:** proposal (marketing machine plan, 2026-12-04), pending the owner's review
- **Confidence:** low
- **Evidence for:**
  - The plan's bet: Filey's bio says it is the AI inside NogginIT and runs the account; "Filey's diary" posts NogginIT's real sign-ups and flops weekly  [ingestion/adhoc/2026-12-05-marketing-machine-plan.md](../ingestion/adhoc/2026-12-05-marketing-machine-plan.md)
  - Fake reviews and unlabelled bot accounts carry FTC penalties and platform bans, so a disguised account isn't a lasting option  [ingestion/market/2026-12-04-ai-distribution-research.md](../ingestion/market/2026-12-04-ai-distribution-research.md)
- **Evidence against:**
  - People buy from people: one playbook argues faceless, AI-run volume hits a ceiling  (industry-knowledge)
- **Open questions / caveats:** "More attention" has no baseline; the first month sets one.
- **Test:** Followers, views and site clicks per series on Filey's accounts in the first 30 days, and any press, newsletter or podcast mentions of the diary.
- **Decision trigger:** The diary or Source? series in the top quarter of views: double its cadence. All series in the bottom quarter after 10 posts each: rethink the character before spending on video.
- **Status:** active
- **Resolution:**

### H-O2 — One positioning line pulls more trials than the other
- **Origin:** Claude's growth draft, 2026-11-28, experiment 2 (proposal)
- **Confidence:** low
- **Evidence for:**
  - The draft proposes splitting the first outreach list between "Evidence, not hunches" and "Make the AI you already use know your product"  [source/adhoc/2026-11-28-growth-strategy-draft.md](../source/adhoc/2026-11-28-growth-strategy-draft.md)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** With no visitor counts, the comparison has to come from trials per message sent.
- **Test:** Half the outreach list gets each line; compare trials started.
- **Decision trigger:** Lead the site and posts with the line that pulls more trials.
- **Status:** active
- **Resolution:**
