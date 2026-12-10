# Decision: Roast my PRD runs 500 roasts a day, takes specs up to 20,000 characters, keeps nothing and has no share link

## Status
decided

## Date
2026-12-10

## Context
Roast my PRD calls NogginIT's AI for anyone without a sign-up, so its cost has no allowance behind it ([2026-12-07 decision](./2026-12-07-posting-free-tool-linkedin.md), Remaining ambiguities). Its build row (BUILD-PLAN 11.5, S53) had to name a limit before any code.

## Options considered
1. Daily cap shared by everyone: 500 (recommended, picked) / 1,000 / 200.
2. Longest spec: 20,000 characters (recommended, picked) / 40,000 / 10,000.
3. Storage: keep nothing (recommended, picked) / keep specs 30 days.
4. Share link per roast: not in the first version (recommended, picked) / yes.

## Decision
- 500 roasts a day across all visitors, counted per UTC day; at the cap the page says come back tomorrow and makes no AI call.
- A spec is at most 20,000 characters (about 8–10 pages).
- Nothing is kept: not the spec, not the result, not who asked. Only the day's count.
- No share link; people can screenshot.

## Why
On Haiku 5.5 ($0.10 / $0.50 per million tokens) a 20,000-character roast costs about $0.002, so 500 a day is about $1 a day at worst, about $30 a month. Keeping nothing makes the privacy line simple ("we don't keep your spec"), which matters to PMs pasting unreleased plans; a share link would need the roast saved.

## Evidence
- Owner picked "500 a day (Recommended)", "20,000 characters (Recommended)", "Keep nothing (Recommended)" and "Not in the first version (Recommended)"  (stakeholder-verbal, Laurent Courtines, 2026-12-10)

## Explicitly NOT doing
- A per-visitor limit: it would mean recording visitors, which the 2026-11-27 no-visitor-analytics decision rules out.
- Share links or saved roasts in the first version.

## What would reverse this
The cap is hit most days (raise it), the AI bill for roasts passes $30 in a month (lower it), or roasts get screenshotted and shared enough that a link is worth saving them.

**Shipped 2026-12-10:** owner tried it on the preview ("it works", "ship it"); live at getnogginit.com/roast once nogginit PR 41 merges. Sign-ups from it carry `src=roast`.  (stakeholder-verbal, Laurent Courtines, 2026-12-10)

## Remaining ambiguities
- Product Hunt date for the roast, and whether it launches before NogginIT's own.

## Linked
- Build row: nogginit `docs/BUILD-PLAN.md` 11.5 (S53)
- Parent: [2026-12-07-posting-free-tool-linkedin.md](./2026-12-07-posting-free-tool-linkedin.md)
- Stakeholders informed: [../stakeholders/laurent-courtines.md](../stakeholders/laurent-courtines.md)
