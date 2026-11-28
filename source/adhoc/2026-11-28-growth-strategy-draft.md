- Source: growth strategy written by Claude in a chat session on 2026-11-28 (pm-go-to-market:growth-strategy), not yet accepted by the owner
- Retrieved-at: 2026-11-28
- Ingestion: [ingestion/adhoc/2026-11-28-growth-strategy-draft.md](../../ingestion/adhoc/2026-11-28-growth-strategy-draft.md)

---

~~~~~~markdown
# Growth Strategy: NogginIT

**Date**: 2026-11-27, launch day
**Labels used below**: **Fact** (with where it came from) · **You decided** (your recorded answer) · **Inference** (my reading) · **Proposal** (my suggestion; change it if you like)

**Current state**
- **Fact** (`docs/work/coordinator.md` on main): getnogginit.com went live 2026-11-27 at about 09:45 UTC, with its own production database, live Stripe, and mail from the domain.
- **Fact** (production database, read 2026-11-27):
  - 4 sign-ins and 4 brains, all created today.
  - 1 Solo trial using FOUNDING, ending Dec 11.
  - 0 AI tools connected, 0 tool connections, 0 files added.
- **Inference**: all four accounts are you and the go-live test accounts. Paying customers: none yet.
- **Fact**: there are no visitor counts. Vercel Web Analytics has no data. **You decided** "Not now" (question 5, 2026-11-27).
- **Fact** (BUILD-PLAN phase 10, step 15): the planned channel is you sharing the link and the founding code with your first 100 people.

**Growth goal** (**Proposal**): by **28 Feb 2027**:
- all **100 founding codes** are used;
- **at least half** of those people are paying after their trial;
- and they are active in a normal week.

The real test lands just after this window: month 4, when the 50% discount ends.

---

## What's already in place (no new build needed)

| Lever | Status | Source |
|---|---|---|
| 14-day trial, card required, Solo $19 / Team $79 | Live | Pricing page, BUILD-PLAN |
| Founding code FOUNDING: 50% off for 3 months, Solo and Team, stops after 100 uses | Live (tested today) | coordinator.md |
| Team brains: a shared brain plus one private brain per member | Shipped in phase 8 | BUILD-PLAN phase 8 |
| Friday review email, meeting prep from Calendar, forward an email to add it | Live | Site, BUILD-PLAN |
| Your AI reads the brain (Claude, ChatGPT, Cursor) | Live | Site |
| Done-with-you setup offer and the contact form | Live | Site |
| Weekly report: sign-ups, who pays, who left, AI cost, what people said | Planned (S48) | BUILD-PLAN phase 10 outcome |

---

## Recommended Growth Loops

| Loop Type | Mechanism | Fit | Impact | Effort | Priority |
|---|---|---|---|---|---|
| **Usage** | You add notes, meetings and emails. The brain gives back meeting prep, the Friday review, and answers in your AI. Each useful give-back makes the next add worth doing. | High | High: decides whether a trial becomes a paid plan | Low: already built | **1** |
| **Referral** | A founding member gets value and passes a scarce code (100 in total) to a PM friend, who starts a trial. | High for the next 90 days | Medium | Low: the code exists | **2** |
| **Collaboration** | A Solo PM invites teammates to a team brain. Shared people and decisions pull the team in, and the workspace moves to Team ($79). | Medium–High | High on revenue per customer | Low–Medium: team brain is built, nothing nudges people to invite | **3** (month 3) |
| **Viral (shared outputs)** | Something the brain makes, such as a decision record or the Friday review, gets forwarded to a boss or team and carries a light NogginIT mention. | Medium | Medium | Medium: a new feature, and it needs privacy care | 4 (after the first 100) |
| **User-generated content** | People publish skills or brain templates that attract other PMs. | Low: brains are private by nature | Low | High | 5 (not now) |

**Inference**: with no users yet, every loop starts by hand. Your own outreach gets the first people in. The usage loop decides whether they stay and pay. Referral spreads the ones who stay.

### Primary Growth Loop: Usage

**How it works**
1. Sign in, and the first interview builds the brain.
2. Add things: forward an email, drop a file, paste meeting notes, connect Calendar, Notion or Jira.
3. The brain gives back:
   - a meeting prep 1–2 hours before a meeting with someone it knows;
   - the Friday review;
   - answers inside Claude, ChatGPT or Cursor.
4. A useful give-back makes the next add worth doing, and the brain gets better each week.

**Requirements**
- The first useful give-back has to happen **inside the 14-day trial**.
  - **Inference**: every trial spans two Fridays, so the Friday review can do this.
  - Meeting prep only fires if Calendar is connected *and* People already holds the person. So People has to fill early.
- **Fact** (owner step 14): until Google approves Calendar's read-only access, Calendar shows a warning screen and stops at 100 users.
  - That's fine for the first 100, but the warning screen may scare some people off at the Calendar step (**Inference**).
- The trial includes about $3 of AI. A heavy first week could use it up before the first Friday review (**Inference**). The weekly report would show this.

**Key metrics**
- **Week-1 activation**, which is my **Proposal** to check against who actually converts:
  - within 7 days of sign-in, at least one thing added beyond the interview;
  - *and* at least one give-back (a chat answer, a meeting prep, a Friday review, or an AI tool reading the brain).
- Things added per active brain per week.
- Share of trials with an AI tool connected, and with Calendar connected.
- Trial → paid.

**Implementation plan**
1. Offer done-with-you setup to each of the first 20 people. The offer already exists, so this costs only your time.
2. Have the weekly report (S48) add the week-1 activation count. It reads tables that already exist (saves, runs, chats, meeting preps, AI-tool activity).
   - I haven't checked which table records an AI tool reading the brain. The S48 session should confirm that first.
3. After 20 trials end, compare who paid with who left: what did the payers do in week 1? Keep that as the activation definition.
4. Fix the biggest week-1 drop-off. Changes customers would notice wait for your OK. **You decided**: "Fixes yes, features ask."

### Secondary Growth Loop: Referral (founding code)

**How it works**
1. A founding member hits a give-back moment, such as a useful second Friday review.
2. You ask them, in a short personal email, to pass the founding code to one PM friend. "100 codes, N left" makes the ask real.
3. The friend starts a trial and enters the usage loop above.

**Requirements**
- **Fact**: FOUNDING is one shared code that stops after 100 uses.
- **Inference**: with one shared code, you can't tell who referred whom, or which channel a trial came from.
- Two ways to fix that, cheapest first:
  - **(a)** Ask each new person how they heard about you. With 100 people that's practical by hand.
  - **(b) Proposal, needs your OK**: one promotion code per channel on the same Stripe coupon, for example one for LinkedIn and one for Product Hunt. Each subscription then shows its channel in Stripe without any visitor analytics. The coordinator would create them; nothing changes in the app.

**Key metrics**
- Founding codes used per week.
- Share of new trials that came from a friend.
- How the referred trials activate compared with the ones you invited directly.

**Implementation plan**
1. Month 1: you share by hand (below).
2. Month 2: send the referral ask to everyone who is active after their second Friday review.
3. Month 3: decide what replaces the founding code once all 100 are used. Options: no offer, or a referral credit (**Proposal**, your call).

### Expansion Loop (month 3): Collaboration

- **Fact**: team brains shipped in phase 8. No team invites have been sent on production.
- **Mechanism**: a Solo user whose brain holds many people and decisions shared with teammates is the natural one to invite them. Team is $79 for up to 5 people, compared with Solo's $19.
- **Proposal, needs your OK**: a small "invite your team" nudge for those brains. Until then, ask them by hand.
- **Metrics**: invites sent, invites accepted, Solo → Team moves.

---

## GTM Motion Mix

| Motion | Investment | Expected ROI | Timeline | Tools |
|---|---|---|---|---|
| **PLG self-serve trial** | Already built. $0 extra. | High. It's where every other motion lands. | Now | App, Stripe, weekly report |
| **Founder-led outreach** (outbound, done by hand) | Your time: personal messages to about 100 PMs you know, with an offer of setup help. $0 cash. | Highest for the first 100. Cash CAC is $0; the cost is your hours. | Weeks 1–6 | LinkedIn DMs, email, FOUNDING |
| **Community** | Posts in PM communities you're already part of. A Product Hunt launch in January. $0 cash. | Medium–High. Comes in bursts. | Month 1–2 | Product Hunt, PM Slack groups, r/ProductManagement |
| **Inbound content** | 2 LinkedIn posts a week from you, on the "evidence, not hunches" theme. Search traffic is slow. | Medium now, and it builds over time | Month 1 onward. Search results take months (**Inference**). | LinkedIn, the site's docs pages, Search Console (step 9) |
| **Partners: AI-tool directories** | Submit NogginIT to Claude's, ChatGPT's and Cursor's connector listings, and Notion's integration gallery (Notion goes public in step 7). $0. Each listing is outward, so it needs your yes. | Medium. People who already work in their AI are the best fit (**Inference**). | Submit in month 1; approvals take time | Each directory's submission form. Check current rules before submitting. |
| **Paid digital** | Not yet. There are no visitor counts and no conversion data, so CAC can't be measured. | Unknown | Month 3 at the earliest: a $200 test, with your OK | — |
| **ABM** | No. There's no enterprise product (Enterprise is "contact us") and no sales team. | Low | — | — |

**Not recommended, because of your decisions**
- **Marketing to pm-brain or Product Compass readers.** SPEC says to credit pm-brain on the license and credits pages only, with "No marketing mention." That rules out the most obvious PM-audience partnership unless you decide to revisit it.
- **Changing the card-required trial.** That's your locked pricing decision.
  - **Inference**: revisit it only if many people reach Checkout and stop there.
  - Stripe's Checkout sessions show started-but-unfinished checkouts, so the weekly report can count those without analytics.

---

## Growth Experiments

| # | Experiment | Tests What | Effort | Expected Learning |
|---|---|---|---|---|
| 1 | Offer done-with-you setup to the first 20; let the next 20 set up on their own | Whether setup help lifts week-1 activation and trial → paid | About 30 min of your time per person (**Inference**) | Whether onboarding needs a human, and what to build into the product |
| 2 | Split your first outreach list: half get "Evidence, not hunches", half get "Make the AI you already use know your product" | Which positioning pulls trials | Low: it's just the wording of your messages | Which headline to lead with on the site and in posts |
| 3 | "100 founding codes, N left" in every share | Whether scarcity speeds up trial starts | Low | Codes used per message sent |
| 4 | A 60-second screen recording of Claude answering "who wants what before my 2pm" from the brain, posted on LinkedIn | Whether a demo beats a text post | Low | Trials per post, by type |
| 5 | A personal note from you on day 3 of each trial ("what's one meeting this week I can help you prep?") | Whether a light personal touch lifts activation | Low, by hand | Whether to automate a day-3 email (that's a feature, so it needs your OK) |
| 6 | Promotion code per channel (needs your OK) | Where paying customers come from, without analytics | Low: Stripe only | Real CAC by channel |
| 7 | Product Hunt launch, mid-January | Whether a community burst brings PMs who stay | Medium | Activation of a cold audience compared with your warm one |
| 8 | Ask active founding members to refer one friend, after their second Friday review | Whether a referral loop exists | Low | Referral rate, and how referred trials activate |
| 9 | (Month 3, needs your OK) An "invite your team" nudge for Solo brains with many people in them | Whether Solo turns into Team | Medium | Expansion revenue per customer |

---

## Growth Metrics Framework

**North Star: weekly active brains.** These are trialing or paying brains where, in that week, something new went in **and** something useful came back out: a chat answer, a meeting prep, a Friday review, or an AI tool reading the brain.

- **Why**: it measures the usage loop directly, and payments follow it.
- **Inference**: the Friday review can only count as "sent", because there's no email-open tracking and adding it would be new.

**Loop health**
- **Usage**: week-1 activation rate, things added per active brain per week, share of brains with an AI tool connected, share with Calendar connected, trial → paid, month-4 retention.
- **Referral**: founding codes used per week, and the share of trials that came from a friend.
- **Collaboration**: team invites sent and accepted, and Solo → Team moves.

**CAC by channel**
- Every planned channel costs $0 in cash, so the real cost is your hours.
- **Proposal**: log rough hours per channel each week. The weekly report then shows paying customers per hour.
- Attribution: ask each new person how they heard (always), plus per-channel promotion codes if you approve them.

**Unit economics** (**Inference** from your prices and allowances. The AI allowance is a ceiling, so actual cost per user is unknown until the weekly report shows it. Stripe fees are approximate.)

| | Revenue/month | AI at full allowance | Stripe fees (approx.) | Left per month |
|---|---|---|---|---|
| Solo, full price | $19 | up to $8 | ≈ $1 | **≈ $10** |
| Solo, founding (first 3 months) | $9.50 | up to $8 | ≈ $0.65 | **≈ $0.85** |
| Team, full price | $79 | up to $40 | ≈ $3 | **≈ $36** |
| Trial (14 days) | $0 | up to $3 | — | **up to −$3** |

- **CAC ceiling (CAC under ⅓ of LTV)**, assuming 12 paid months:
  - founding Solo: about $93 LTV, so CAC under about **$31**;
  - full-price Solo: about $120, so under about **$40**;
  - Team: about $430, so under about **$144**.
- **Payback target** (**Proposal**): any paid channel earns back its CAC within 3 full-price months. That's about $30 for Solo.
- **Fixed costs** (**Fact**, your yes on 2026-11-26): about $55 a month for Vercel and Supabase. That's about 6 full-price Solo customers at full AI use.
- **Founding members barely cover their AI** if they use the whole allowance. Profit per person starts in month 4.

**Two limits to watch before a big share**
- **AI cap.** **You decided**: $300 a month, "Raise it as paying customers grow."
  - **Inference**: 100 trials at their full $3 is $300 on its own. If the first 100 arrive in one month, the cap could be reached and AI would stop for everyone.
  - Check AI cost in the weekly report before Product Hunt.
- **Email limits.** **You decided**: move Resend to Pro "when sharing the link widely" (coordinator.md). Owner step 11 checks the limits for 100 people.

---

## 90-Day Growth Plan (30 Nov 2026 – 28 Feb 2027)

**Month 1, December: the first 30, by hand**
- Before sharing widely, finish the go-live items already on your list: the checklist page, Google sign-in published (step 9), Resend limits (step 11). I haven't checked where each one stands today.
- Weeks 1–2:
  - Personally message the 30 PMs closest to you, with message A for half and message B for half (experiment 2).
  - Offer setup help (experiment 1) and send the day-3 note (experiment 5).
- Twice a week: a LinkedIn post (experiments 3 and 4).
- Submit the directory listings, each with your yes.
- Every Monday: the weekly report adds week-1 activation and codes used.
- **Inference**: expect the weeks of Dec 21 and Dec 28 to be quiet. Use them to read the first trial results; the first ones end around Dec 11–14.

**Month 2, January: scale what worked to 100**
- Spend the remaining ~70 codes on whichever of DMs, communities or posts brought *activated* trials, not just sign-ups.
- Mid-January: Product Hunt (experiment 7), but only if week-1 activation looks healthy and the AI cap has been raised.
- Send the referral ask to active founding members (experiment 8).
- Compare December's payers with the people who left, and set the activation definition.
- **Cut** any channel that brought no activated trial after two honest tries.

**Month 3, February: make it repeatable, then expand**
- Fix the biggest week-1 drop-off, with your OK for anything customers notice.
  - **You decided**: the consumer front-end rewrite waits until after the first 100 users, so their feedback shapes it. February is when that data exists.
- Start the Team push: ask by hand, or the invite nudge if you approve it (experiment 9).
- Decide what replaces the founding code once it's used up.
- Decide whether a $200 paid test is worth running against the CAC ceilings above.
- Get ready for the real test: December's founding members move to full price in mid-March.

---

## Sources
- `docs/work/coordinator.md` on main, true as of 2026-11-27 ~18:00 UTC: the launch, live Stripe setup, FOUNDING, your answers.
- `docs/BUILD-PLAN.md` on main, phase 8 (team brains) and phase 10 (launch outcome, owner steps 1–15, your answers to questions 1–5).
- `docs/SPEC.md`: the pm-brain credit rule and the locked pricing.
- Production database (`nogginit-prod`), counts read 2026-11-27. The test database's numbers are left out.
- Vercel Web Analytics for `nogginit`: no data for the last 30 days, which matches your "Not now".
- Site pages (home, how it works, pricing) and the competitor research from today's positioning work.
- Not used: the NogginIT brain. No brain tool was available in this session, so nothing here comes from your notes or past interviews.
~~~~~~
