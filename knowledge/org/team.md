# Team

> Squad, reporting lines, RACI. Updated when org structure shifts. Stakeholder-specific files live in [`stakeholders/`](../../stakeholders/).

## Squad
<!-- Who works on this product day-to-day. Roles, not just names. -->
- **Owner:** [Laurent Courtines](../../stakeholders/laurent-courtines.md). Decides product, spend, launch and anything customers would notice.
- **Claude roles,** each a fresh session per use (GOAL §3). [source/adhoc/2026-11-28-nogginit-goal.md](../../source/adhoc/2026-11-28-nogginit-goal.md)
  - Coordinator (Opus 5.5): runs the loop, writes the plan rows, briefs makers, merges, reports to the owner.
  - Maker (Opus 5.5): builds one row to its Done-when.
  - VP (Opus 5.5): reads every maker row against its Done-when; ship or back to maker.
  - QA (Sonnet): once per phase, re-checks every box on the preview deploy.
- **The app itself** runs on Haiku (`claude-haiku-5-5`). **Decision** — see [2026-11-23 Haiku for the app](../../decisions/2026-11-23-haiku-for-the-app.md).
- Anyone else working on NogginIT: TODO.

## Reporting
<!-- Up the chain. Who needs to be informed of what. -->
Everything reports to the owner through the coordinator. Bug fixes that passed the VP and QA merge and the owner is told after; anything new customers would notice waits for the owner's OK (owner, 2026-11-26: "Fixes yes, features ask"). [source/adhoc/2026-11-28-nogginit-goal.md](../../source/adhoc/2026-11-28-nogginit-goal.md)

## Cross-functional partners
<!-- Eng, design, data, sales, support, marketing, legal — whoever touches the work. -->
TODO — none recorded. Legal pages name the owner's company; no outside counsel, design or sales partner is named in the sources.

## RACI (for recurring decisions)
<!-- Optional. Useful when responsibilities are unclear or contested. -->
| Decision | Responsible | Accountable | Consulted | Informed |
| --- | --- | --- | --- | --- |
| Ship a bug fix | Maker | Coordinator | VP, QA | Owner (after) |
| Ship anything new customers notice | Maker | Owner | VP, QA | — |
| Spend, deleting, DNS, emailing others, real charges | Coordinator asks | Owner | — | — |

Source: GOAL §3 and §8. [source/adhoc/2026-11-28-nogginit-goal.md](../../source/adhoc/2026-11-28-nogginit-goal.md)

## TODO
PM-fillable. Who else, if anyone, works on NogginIT.
