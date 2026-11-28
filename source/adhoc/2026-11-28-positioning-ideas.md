- Source: positioning ideas written by Claude in a chat session on 2026-11-27 (pm-marketing-growth:positioning-ideas), not yet accepted by the owner
- Retrieved-at: 2026-11-28
- Ingestion: [ingestion/adhoc/2026-11-28-positioning-ideas.md](../../ingestion/adhoc/2026-11-28-positioning-ideas.md)

---

~~~~~~markdown
# NogginIT positioning ideas

I couldn't check your NogginIT brain because no brain tool is connected in this session. Everything about NogginIT below comes from the live site (getnogginit.com, /how-it-works, /pricing) and from `docs/SPEC.md` and `docs/BUILD-PLAN.md`. The competitor descriptions are mostly the vendors' own marketing, found by web search. Labels used below: **[site]** is the live site, **[spec]** is the repo docs, **[vendor]** is a competitor's own claim, **[my read]** is my inference.

## Step 1: Competitors

| Competitor | How they position | Who it's for | Gap they leave **[my read]** |
|---|---|---|---|
| **Productboard Spark** | A product-management AI agent "that knows your product, customers, and market." It keeps context between sessions and drafts briefs, PRDs and specs **[vendor]** | Product teams already paying for Productboard | Only works inside their platform, and the knowledge belongs to the org. Nothing says it tracks a single PM's hunches against what was actually heard |
| **ChatPRD** | "AI copilot for PMs." It drafts and fixes PRDs and claims 100k+ PMs **[vendor]** | Individual PMs who need documents fast | It produces documents and pulls context only when drafting. It doesn't keep a lasting memory of people, decisions or bets |
| **Notion (Agents + Lore memory)** | Agents whose memory is stored as Notion pages. Memory is on Business and Enterprise plans only **[vendor]** | Teams whose work already lives in Notion | A blank canvas: you design the structure yourself. It's general-purpose and doesn't separate evidence from opinion |
| **Granola** | AI meeting notes with chat across meetings, inline citations, and a connector (MCP) for Claude, ChatGPT and Cursor on every plan **[vendor]** | Anyone with a lot of meetings | It only remembers meetings. It doesn't turn what was said into decisions, hunches or strategy |
| **Mem** | AI "second brain" and thought partner. Pro at $12/mo; "Mem Proactive" with an agent at $99/mo **[vendor]** | Knowledge workers in general | Not built for product work: no stakeholders, decisions or hunches as their own pages |

**Also in the market:** Dovetail (customer intelligence, used mostly by research and design teams in big companies), GBrain (open source and technical, the product shape NogginIT mirrors), and plain ChatGPT/Claude Projects. That last one is the real "do nothing" option **[my read]**.

**The pattern [my read]:** each competitor is built around one object. Spark and ChatPRD around specs, Notion around pages, Granola around meetings, Dovetail around feedback. None of them treats a PM's beliefs as the thing to track: who said it, how strong the evidence is, and when to look at it again.

## Step 2 and 3: Five positioning ideas

### 1. Evidence, not hunches *(my lead pick)*
- **Statement:** NogginIT is the only product brain that tags every claim with where it came from, so you always know which of your beliefs are evidence and which are hunches.
- **Rationale:** The question that hurts in an exec review is "where did that come from?" Granola, Spark and Dovetail cite sources for an *answer*. NogginIT grades the *strategy itself*, line by line **[my read]**.
- **Messages:** "Told to you by Dana, Nov 24" vs "Your hunch" **[site]**. The Friday review flags "two hunches still have no evidence" **[site]**. Originals are kept word for word **[site]**.
- **Advantage:** Every write is checked for a source tag, and files under `source/` can't be overwritten **[spec]**. A competitor would need a schema change to copy this, not a feature.

### 2. Make the AI you already use know your product
- **Statement:** NogginIT is the product memory that Claude, ChatGPT and Cursor plug into, with you deciding what each one can read or change.
- **Rationale:** PMs already have a favourite AI. Spark, ChatPRD and Notion each want you to switch to theirs. NogginIT makes your current one smarter **[my read]**.
- **Messages:** Read and change switches for each AI, an activity log, and one-click off **[site]**. Reading and searching from your own AI never uses your allowance **[site]**.
- **Advantage:** The permission model and audit trail. Granola has a connector too, but it only knows your meetings **[vendor]**.
- **Risk [my read]:** if Claude's or ChatGPT's built-in memory gets good at product context, this angle shrinks. Make it a supporting point, not the lead.

### 3. The brain that reads itself back to you
- **Statement:** NogginIT is the second brain that comes to you: every Friday it tells you which priorities clash, which decisions are due a second look, and who you've lost touch with.
- **Rationale:** Most PM notes tools become a graveyard because nobody re-reads them. Every competitor waits to be asked. NogginIT reports on its own schedule **[my read]**.
- **Messages:** "Dana needs SSO by March, but the roadmap has it in Next, not Now" and "You haven't spoken to Priya in three weeks" **[site]**. "A short list, not a pile of pages" **[site]**.
- **Advantage:** The Friday review and the email digest are already shipped **[spec]**. Mem's agent tier costs $99/mo and isn't built for PMs **[vendor]**. NogginIT does this for $19.

### 4. Who wants what
- **Statement:** NogginIT is the PM brain that remembers what every stakeholder asked for, so you walk into every meeting already briefed.
- **Rationale:** Much of a PM's job is managing stakeholders, and no competitor treats people as their own pages **[my read]**. Think of it as a CRM for the people around your product, without the data entry.
- **Messages:** People pages hold "who wants what, and what to ask them next" **[site]**. One call updates the person, the hunch and the roadmap at once **[site]**.
- **Advantage:** Calendar prep is shipped: a meeting 1–2 hours away with someone the brain knows gets a brief automatically **[spec, S17]**.
- **Caveat:** check that Google's consent screen is out of Testing before you advertise this. In Testing, calendar connections end after 7 days **[spec]**.

### 5. A brain that's yours to keep
- **Statement:** NogginIT is the product brain you own: plain files you can export, every change undoable, and nothing locked inside a vendor.
- **Rationale:** PMs change jobs every few years and keep losing their context. Spark, Notion and Dovetail belong to the company **[my read]**.
- **Messages:** Export, undo for every change, and originals kept as they are **[site, spec]**.
- **Advantage:** History and export are part of how it's built **[spec]**.
- **Risk [my read]:** "take your brain with you" can sound like taking your employer's data, which worries IT buyers and clashes with the Team and Enterprise plans. Use it as a trust point, never as the headline. Also, the spec says not to mention pm-brain in marketing, so don't call it an "open format."

## My recommendation [my read]
The current hero, "kept tidy for you," is the easiest claim to copy, because Mem already sells automatic cleanup. Your subhead already says the stronger thing: "remembers who said what." I'd lead with **#1**. **#4** and **#3** prove it in daily use, **#2** is the pitch for PMs who already rely on an AI, and **#5** belongs in the trust section.

Do you want me to draft homepage hero copy for #1 on a preview branch, or leave it for now? I can also turn this into a page you can share.

Sources:
- [Productboard Spark](https://www.productboard.com/spark/) · [Spark context management](https://support.productboard.com/hc/en-us/articles/48211561959315)
- [ChatPRD: AI for product managers](https://www.chatprd.ai/learn/ai-for-product-managers) · [ChatPRD research note](https://rywalker.com/research/chatprd)
- [Notion: shared memory for agents](https://www.notion.com/da/blog/building-shared-memory-for-ai-agents-in-notion) · [Notion 3.0](https://notion.com/releases/2025-09-18)
- [Granola MCP](https://www.granola.ai/blog/granola-mcp) · [Granola MCP docs](https://docs.granola.ai/help-center/sharing/integrations/mcp)
- [Mem pricing (usagepricing)](https://usagepricing.com/blueprint/mem)
- [Dovetail](https://dovetail.com/) · [Dovetail summer 2026 launch](https://dovetail.com/blog/suns-out-summer-launch-26/)
- [GBrain README](https://raw.githubusercontent.com/garrytan/gbrain/master/README.md)
~~~~~~
