- Source: Claude Doc "NogginIT Marketing Machine", https://claude.ai/artifact/Hz5ssKvz6VwgS9AtdNKnYX, at revision 14 (no edits by anyone else since it was written on 2026-12-04)
- Retrieved-at: 2026-12-05
- Ingestion: [ingestion/adhoc/2026-12-05-marketing-machine-plan.md](../../ingestion/adhoc/2026-12-05-marketing-machine-plan.md)
- Note: the doc's two drawings (the machine's architecture, the 30-day timeline) are shown here by their captions, as the doc's own markdown export shows them.

---

~~~~~~markdown
# NogginIT Marketing Machine

Dec 4, 2026 · @Laurent

## The bet

Filey stops being a drawing and becomes a working AI marketer: an openly-AI character that writes, films, posts, replies and buys ads for NogginIT on every major platform, every day, while you approve one budget card a week.

- **The mascot is the agent.** Filey is already the AI inside NogginIT. Its public accounts run on the same kind of agent, and it says so. Nobody else in this category has a mascot that is the product demoing itself in public.
- **Flood owned channels, not fake ones.** The machine ships 60 to 100 pieces a week across 8 platforms from Filey's own accounts, plus hundreds of AI-made ad variants. Fake people and fake reviews get accounts banned and the brand fined; volume from real, labelled accounts gets the same reach and keeps it.
- **Test everything, keep the winners.** Every piece carries a tracked link. Each week the machine cuts the bottom 80% of formats and makes more of the top 20%.
- **Goal:** the 100 FOUNDING seats taken by 28 February 2027, and two channels that bring trials at under $40 each.

## What the research says

The people winning with AI distribution in 2026 are not posting more by hand. They run agents that turn one source into dozens of assets, test them in paid placements, and plant the product where AI assistants look for answers.

| Source | The move | How NogginIT uses it |
| --- | --- | --- |
| [Greg Isenberg, Startup Ideas Podcast](https://www.aisuperhub.io/blog/stop-vibe-coding-and-start-scaling-7-ai-distribution-strategies-to-get-your-first-10000-customers) | Seven channels: MCP servers, programmatic SEO, free tools, answer-engine optimisation, shareable artifacts, newsletter acquisition, AI repurposing. Distribution is the moat once code is cheap. | NogginIT already has an MCP server and 67 skill pages. List the server in every MCP directory, add free tools and shareable outputs. |
| [Greg Isenberg's agentic stack](https://postiz.com/blog/the-agentic-marketing-stack-how-greg-isenberg-built-a-full-marketing-pipeline-with-claude-code) | Claude Code runs the pipeline from idea to A/B-tested landing page; a scheduler pushes it to every network. | Same shape: Claude agents write and test, a scheduler with an API posts. |
| [The Boring Marketer](https://x.com/boringmarketer/status/2000647909226725649) | Claude Code "skills" as a marketing team: positioning, direct-response copy, email, SEO, a content atomizer, brand voice, and an orchestrator. [32 skills open-sourced](https://agihunt.info/en/p/1a1e59f3dc3189893534b887a0f). | Load his skills into the machine. Filey's voice becomes one more skill. |
| [The Boring Marketer, ad creative](https://x.com/boringmarketer/status/2122676452957049003) | 21 ad formats top brands run, made with AI. | Each format becomes a Filey template the ad agent fills. |
| [Alex Hormozi, $100M Leads](https://martech.zone/100m-leads-alex-hormozi/) | Only four ways to get leads: warm outreach, content, cold outreach, paid ads. Scale in order: more, then better, then new. [Rule of 100](https://matt-morse.com/blog/leads): 100 actions a day. | AI does the 100 daily actions across all four boxes. Each week: more of what works, then better, then one new channel. |
| [Product Hunt, 2026 launches](https://github.com/duanyytop/agents-radar/issues/4528) | Agents that run one channel end to end: [Depost](https://github.com/duanyytop/agents-radar/issues/4528) (LinkedIn, learns from results), [ngram](https://www.producthunt.com/products/ngram) (release notes into product videos), [Postiz](https://www.producthunt.com/leaderboard/monthly/2026/5) (agentic scheduler with an API). | Rent the narrow agents; keep strategy and Filey's voice in our own orchestrator. |
| [AI UGC tools, 2026 prices](https://agentpedia.codes/blog/best-ai-ugc-video-ad-generators-2026) | Avatar ads at about $1 to $12 each (Creatify, HeyGen, MakeUGC, Arcads); raw video from Veo 3.1 at $0.10 to $0.40 a second. A human creator costs $300 to $500 a video. | Hundreds of variants a month for less than one creator shoot. |

The common thread: the winners treat content as a pipeline with feedback, not as posts. That is what the machine below builds.

## Guardrails that keep the machine alive

The machine runs at full volume on accounts that say what they are, because the alternative gets everything banned at once. Fake people, fake reviews and undisclosed bot networks are the one part of "flood the market" this plan replaces.

| Line | Why it holds | What the machine does instead |
| --- | --- | --- |
| No fake customers, reviews or testimonials | The [FTC's 2024 rule](https://www.ftc.gov/news-events/news/press-releases/2024/08/federal-trade-commission-announces-final-rule-banning-fake-reviews-testimonials) bans them, AI-written ones included, at up to about [$52,000 per violation](https://www.kelleydrye.com/viewpoints/blogs/ad-law-access/ftc-finalizes-rule-on-fake-reviews), and a business can be liable without knowing a review was fake | Filey speaks as Filey. Real quotes come only from real users who agreed to be quoted. |
| No accounts posing as humans | X suspends automated accounts that don't carry its [Automated label](https://help.x.com/en/using-x/automated-account-labels) and name their operator; duplicate posts across accounts break its [automation rules](https://help.x.com/en/rules-and-policies/x-automation) | One labelled Filey account per platform, linked to yours. Volume comes from more posts and more ads, not more fake accounts. |
| AI video is labelled | [TikTok](https://support.tiktok.com/en/using-tiktok/creating-videos/ai-generated-content) and [YouTube](https://support.google.com/youtube/answer/14328491) require a label on realistic AI content and can add one themselves; YouTube says disclosure doesn't cut reach | Every realistic AI clip gets the platform's AI label. Cartoon Filey needs none on YouTube, and gets it anyway. |
| No spam in communities | Reddit and Slack groups ban self-promotion outside set threads, and one ban sticks to the domain | Filey answers only where a thread asks for tools, and only in the allowed places. |
| Spend has a ceiling | A runaway ad agent can burn a month's budget in a day | Hard daily caps at the ad platforms, set by you once. |

The honesty is also the hook: a mascot that is openly an AI, and openly runs its own marketing, is a story people share. A fake creator is a story people expose.

## The machine

Six Claude agents run from one daily plan, and every night's results decide the next day's work; you appear in two places only, the budget and the accounts.

[embedded content: the marketing machine · 6 agents, 1 feedback loop]

The loop on the left is the whole idea: the analyst's scoreboard tells Filey HQ what to cut and what to make more of.

- **Where it runs.** Two scheduled Claude sessions in the cloud: Filey HQ each morning, the analyst each night. No servers to keep.
- **What the agents know.** Filey's voice as a skill, The Boring Marketer's open-source marketing skills, the brand board, and this plan.
- **How things go out.** Posts through the scheduler's API. Ads through each platform's API, inside the daily caps you set. Website pages through NogginIT's normal review and merge, so the site's rules still hold.
- **What still asks you.** Money above the caps, and anything that makes a new promise: a price, a guarantee, a claim about a customer.

## Filey

Filey is a filing cabinet with a paper haircut who is obsessed with one question: *where did you hear that?* Every series below turns that obsession into something PMs share.

**Character.** Cheerful, tidy, dry. Loves product managers, hates lost decisions. Kind to people, merciless to unsourced claims. Catchphrases: "Filed." and "Source?" Never claims to be human, never invents a customer, never mocks a real person.

**Bio on every platform:** "I'm Filey, the AI inside NogginIT. I run this account myself. A human checks the money."

**Look.** The brand board's pencil palette and the nine animated poses already in the app (hello, filing, thinking, Friday review, sleepy and the rest). The machine renders these as video straight from code at no cost per clip. AI video models make the bigger set pieces: Filey in a real office, Filey on a stage, Filey shrugging at a Gantt chart.

| Series | What happens | Where | How often |
| --- | --- | --- | --- |
| Source? | Filey takes a viral PM or AI take and tags each claim: documented, verbal, hunch or industry belief. The tags are NogginIT's own. | X, Threads, Bluesky, LinkedIn | Daily |
| Filed. | 15 seconds: a chaotic email lands, Filey sorts it into decisions, hunches and people. The product demo as a gag. | TikTok, Reels, Shorts | Daily |
| Filey's diary | The AI mascot reports NogginIT's real numbers in public: sign-ups, trials, what flopped. "Day 12. Three sign-ups. Laurent says patience." | X, LinkedIn, newsletter | Weekly |
| Roast my PRD | People submit a PRD to the free tool; with their permission, Filey's kind roast becomes a post. Real users, real documents. | X, TikTok, YouTube Shorts | 3 a week |
| The Friday Review | Filey's weekly recap of the PM and AI world, split into what was decided and what is still a hunch. | Newsletter, YouTube, LinkedIn | Weekly |
| Filey vs. the hunch | One popular PM practice, tested against the evidence, with sources on screen. | All video | Weekly |
| Desk life | Pure character: Filey losing a sticky note, Filey asleep on a Friday. Memes that build recognition. | TikTok, Reels, X | 3 a week |

**Why the diary matters.** An AI running a startup's marketing in public, and reporting its own wins and misses, is a story in itself. It gives journalists, newsletters and podcasts a reason to write about NogginIT, and each flop it admits makes the wins believable.

## Channel playbook

Ten channels, about 70 original pieces a week, each run by an agent; the two biggest bets are short video and the places AI assistants look for answers.

| Channel | What runs there | Volume a week | Run by |
| --- | --- | --- | --- |
| TikTok, Reels, Shorts | Filed., Desk life, Roast my PRD, Filey vs. the hunch. One cut posted to all three, labelled as AI. | 14 videos | Video agent + scheduler |
| X | Source? posts, Filey's diary, replies when someone tags Filey. Automated label on. | 21 posts | Writer agent + scheduler |
| Threads, Bluesky | The X posts, reshaped for each. | 21 posts | Scheduler |
| LinkedIn | NogginIT page: Source? carousels, the diary, the Friday Review. | 7 posts | Writer agent + scheduler |
| YouTube | The Friday Review as a 5-minute Filey episode. | 1 episode | Video agent |
| Newsletter, "Filed Friday" | The week in PM and AI, split into decided and hunch, plus the diary. Grows through swaps with other newsletters. | 1 issue | Writer agent + Resend |
| Search pages | The 67 skill pages, plus templates, calculators, "X vs. Y" comparisons and a PM glossary. | 25 pages | SEO agent, through the normal review and merge |
| AI answers (ChatGPT, Claude, Perplexity) | An `llms.txt`, plain comparison pages, and NogginIT's MCP server listed in every MCP directory ([Smithery, PulseMCP, mcp.so, the official registry](https://dev.to/toolstem/i-built-the-mcp-server-greg-isenberg-recommends-in-his-2026-distribution-playbook-heres-day-7-3c33)). | Checked weekly | SEO agent |
| Product Hunt | One launch per free tool, each a new spike, then NogginIT itself. Filey is the maker-comment voice. | Every 3 to 4 weeks | Launch agent; you click Launch |
| Reddit and PM Slacks | Only where a thread asks for tools, or in the weekly self-promo thread. Reddit ads do the rest. | 2 to 3 replies | Writer agent, from the launch kit |

Two rules from the platforms shape this. X forbids automated replies picked from keyword searches, so Filey replies only when someone tags it. Communities ban drive-by promotion, so the volume goes to owned accounts and ads, never to other people's threads.

## Paid flood

This is where "flood the market and see what sticks" happens: the ad agent ships about 50 new Filey creatives a week into small paid tests and lets the numbers pick the winners.

**How it runs.** Each week the ad agent turns the best organic posts and The Boring Marketer's 21 ad formats into about 50 variants: animated Filey, AI-video Filey, carousels and still images. It spreads them across Meta (Facebook and Instagram), Reddit (people in r/ProductManagement and similar), LinkedIn (product manager job titles) and YouTube. Every ad links with its own tag, so each trial traces back to the creative that brought it.

**Rules the agent follows without asking:**

1. Each new creative gets $15 to prove itself. Under 1% click-through by then, it stops.
2. Any creative whose cost per trial falls under $40 gets its budget doubled every 3 days, up to the cap.
3. Every Monday the agent cuts the bottom 80% of ad sets, writes new variants of the top 20%, and adds one new format or platform. That is Hormozi's "more, then better, then new", run weekly.
4. Daily caps live in each ad platform, set by you once. The agent can't raise them.

**What a trial is worth.** Claude's growth draft puts the most a trial can cost at about $31 for a founding Solo seat, $40 for Solo and $144 for Team. Anything under $40 a trial scales; anything over is cut.

**Budget.** A test month of $600 (about $20 a day) finds out which platform and format work. Scaling past it waits for a channel that hits under $40 a trial.

**One gap to close first.** NogginIT decided on 2026-11-27 to have no visitor analytics. Without a way to tell which ad brought which trial, the agent can't follow rule 2. The fix is small: record the ad tag when someone signs up. It needs your yes (see the decisions at the end).

## Loops built into NogginIT

The cheapest marketing is the product handing out reasons to share it: four loops, each a small build that needs your yes because customers would see it.

1. **Free tools with no sign-up.** "Roast my PRD" (paste a spec, Filey tags every claim as documented, verbal, hunch or industry belief), a hunch detector for any doc, and meeting notes to a decision log. Each result is a shareable page with Filey on it and one button: keep this in your brain. Each tool gets its own Product Hunt launch.
2. **Shareable outputs.** A decision record or a Friday Review can become an image card, shared only by its owner. Every share carries Filey and the link.
3. **Your AI finds us.** NogginIT already speaks MCP. Listing it in every MCP directory and AI app store puts it where Claude and ChatGPT users look for tools.
4. **Members bring members.** Give a month, get a month, through Stripe coupons. Each founding member's Friday Review ends with their own invite link.

**The offer, made irresistible (Hormozi's value equation).** Raise the dream outcome and the odds; cut the wait and the effort.

| Lever | Today | With the machine |
| --- | --- | --- |
| Dream outcome | A second brain for PMs | Never lose a decision, a hunch or a stakeholder's ask again |
| Odds it works | Provenance tags and undo | Filey's public diary and real roasts show it working |
| Time to value | Five questions, then a brain | Filey builds your brain from the docs you forward on day one |
| Effort | Forward an email | Forward an email; Filey does the rest and tells you on Friday |
| Price | 14 days free, then FOUNDING at 50% off for 3 months | Same, with a visible counter of the 100 seats left |

## First 30 days

The machine posts daily from 7 December, tests ads for two weeks, and launches its first free tool on Product Hunt on Tuesday 15 December.

[embedded content: first 30 days · 8 workstreams and milestones]

- **Dec 4 to 6.** You open the accounts and set the caps; the agents write Filey's voice skill, two weeks of posts and the first 20 videos.
- **Dec 7 to 14.** Daily posting starts everywhere. Roast my PRD gets built and goes through the normal review.
- **Dec 15.** Product Hunt launch of Roast my PRD, with Filey's maker comment and a launch thread on every account.
- **Dec 21.** The first Monday cut: the bottom 80% of ads and formats stop, the top 20% get more.
- **Dec 22 to Jan 1.** Holiday weeks: posts continue, ad money goes only to proven winners.
- **Jan 4.** Keep the two channels with the lowest cost per trial; plan NogginIT's own Product Hunt launch for mid-January.

## Scoreboard

The machine keeps a live scoreboard page you can open any time; nothing lands in your inbox, since you turned the weekly report off. Each number has a rule the agents act on by themselves.

| Measure | Comes from | Cut when | Scale when |
| --- | --- | --- | --- |
| FOUNDING seats taken (goal 100 by 28 Feb 2027) | Stripe promotion code uses | — | — |
| Cost per trial, per ad and per channel | Ad platforms + the sign-up tag | Over $40 after $40 spent | Under $40: budget doubles every 3 days up to the cap |
| Click-through, per new ad | Ad platforms | Under 1% after $15 | Top 20% each Monday get new variants |
| Views and site clicks, per organic series | Each platform's stats + link tags | A series whose last 10 posts sit in the bottom quarter is retired | A series in the top quarter doubles its cadence |
| Trial to paid | Stripe | Under 1 in 3 after 20 trials end: spend pauses and onboarding gets fixed first | Over 1 in 2: raise the ad cap (your yes) |
| Posts or ads a platform removes | Platform notices | Any removal pauses that channel's agent until the cause is fixed | — |
| AI spend of the marketing agents | Anthropic console, own workspace | Hits its monthly cap: agents stop | — |

The goal of the first month is not volume. It is finding the one or two rows where the scale rule keeps firing.

## Stack and monthly cost

The first month costs about $900 to $1,100, two-thirds of it the ad test; everything else reuses what NogginIT already runs.

| Part | Job | Monthly cost |
| --- | --- | --- |
| Claude agents, in their own Anthropic workspace | Orchestrator, writer, video director, ad buyer, SEO, analyst | Capped at $150 |
| Postiz (open-source, has an API) | Posts to X, LinkedIn, TikTok, Instagram, YouTube, Threads, Bluesky | About $30 (approximate) |
| Veo 3.1 through the Gemini API | AI-video Filey set pieces, about 20 clips a week | $70 to $280 ([$0.10 to $0.40 a second](https://www.atlascloud.ai/blog/tips/best-ai-ugc-ads)) |
| Filey's existing animations, rendered from code | Daily short videos | $0 |
| Ad platforms: Meta, Reddit, LinkedIn, YouTube | The paid test | $600 test month |
| Resend Pro (already planned before sharing widely) | Newsletter and the six sign-up emails | About $20 (approximate) |
| Search Console, MCP directories, Product Hunt | Search, AI answers, launches | $0 |

Not in the stack on purpose: avatar "creator" tools that fake a human reviewer, follower or engagement services, and account farms.

## What you do

About 90 minutes once, then one budget card a month. Platforms require a real person to open accounts and add a card, so these steps can't be handed to an agent.

- [ ] Open Filey's accounts on X, TikTok, Instagram, YouTube, Threads and Bluesky, plus a NogginIT page on LinkedIn. Turn on X's Automated label, linked to your own account.
- [ ] Connect each account to the scheduler, one sign-in click per platform.
- [ ] Open ad accounts on Meta, Reddit and LinkedIn with a card, and set a daily cap on each.
- [ ] Make an Anthropic workspace called "NogginIT marketing" with a $150 monthly cap, and a Gemini API key for video. Enter both keys through the secure form the session shows you, never in chat.

## Decisions needed today

| Decision | Recommended | Why it's yours |
| --- | --- | --- |
| Monthly budget for the first month | $600 ads + about $350 tools | Real spend |
| Agents post and reply without asking you each time, inside the guardrails above | Yes | Everything they post goes out in public |
| Record which ad or post brought each sign-up | Yes, a sign-up source tag only, no visitor tracking | Partly reverses "no visitor analytics" (2026-11-27) |
| First free tool to build | Roast my PRD | Customers would see it |
| Shareable cards and give-a-month referral | Yes, after the first free tool | Customers would see them |
| LinkedIn voice | Filey on the NogginIT page only | AI-written posts on your personal profile would speak as you |
| NogginIT's own Product Hunt launch | Mid-January, after two free-tool launches | Product Hunt needs a person to press Launch |

## Sources

Found through web search on 4 December 2026. This workspace couldn't open the pages themselves, so figures are as the search results quoted them; prices especially change often.

- Greg Isenberg: [7 AI distribution strategies](https://www.aisuperhub.io/blog/stop-vibe-coding-and-start-scaling-7-ai-distribution-strategies-to-get-your-first-10000-customers), [the agentic marketing stack](https://postiz.com/blog/the-agentic-marketing-stack-how-greg-isenberg-built-a-full-marketing-pipeline-with-claude-code), [MCP directories](https://dev.to/toolstem/i-built-the-mcp-server-greg-isenberg-recommends-in-his-2026-distribution-playbook-heres-day-7-3c33)
- The Boring Marketer: [10 skills as a marketing team](https://x.com/boringmarketer/status/2000647909226725649), [AI ad creative masterclass](https://x.com/boringmarketer/status/2122676452957049003), [32 skills open-sourced](https://agihunt.info/en/p/1a1e59f3dc3189893534b887a0f)
- Alex Hormozi: [$100M Leads and the Core Four](https://martech.zone/100m-leads-alex-hormozi/), [more, better, new and the Rule of 100](https://matt-morse.com/blog/leads)
- Product Hunt: [AI digest, late November 2026](https://github.com/duanyytop/agents-radar/issues/4528), [ngram](https://www.producthunt.com/products/ngram), [May 2026 leaderboard](https://www.producthunt.com/leaderboard/monthly/2026/5)
- AI video prices: [UGC tool comparison](https://agentpedia.codes/blog/best-ai-ugc-video-ad-generators-2026), [Veo and UGC tool costs](https://www.atlascloud.ai/blog/tips/best-ai-ugc-ads)
- Rules: [FTC fake reviews rule](https://www.ftc.gov/news-events/news/press-releases/2024/08/federal-trade-commission-announces-final-rule-banning-fake-reviews-testimonials), [penalty per violation](https://www.kelleydrye.com/viewpoints/blogs/ad-law-access/ftc-finalizes-rule-on-fake-reviews), [X automated account labels](https://help.x.com/en/using-x/automated-account-labels), [X automation rules](https://help.x.com/en/rules-and-policies/x-automation), [TikTok AI labels](https://support.tiktok.com/en/using-tiktok/creating-videos/ai-generated-content), [YouTube synthetic content disclosure](https://support.google.com/youtube/answer/14328491)
- NogginIT's own numbers and acquisition-cost ceilings: the nogginit-brain repo (production read of 1 December 2026; Claude's growth draft of 28 November 2026).
~~~~~~
