# Shipping rules

> Definition of done, launch checklist, post-launch measurement window.

## Definition of done
<!-- What it takes for a feature to be considered shipped. Beyond merge: rollout state, telemetry, docs, support readiness. -->
Every Done-when box is ticked and works on the preview deploy, the VP shipped each row, and QA re-checked the phase on the preview and wrote `QA passed (<date>)`. Passing tests locally while the preview fails doesn't count. GOAL §1, §3, §9. [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md)

## Launch checklist
<!-- The minimum pre-launch verification. Avoid bureaucracy; keep load-bearing items only. -->
- **Since launch:** fixes that passed the VP and QA merge and the owner is told after; anything new customers would notice waits for the owner's OK (owner, 2026-11-26: "Fixes yes, features ask"). GOAL §4. [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md)
- **Always ask the owner first:** deleting data, a branch or a service; buying anything; emailing anyone but the owner; creating a DNS record; charging a real card. GOAL §8. [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md)
- **Pre-authorized:** pushing branches for previews, reviewed migrations, merging after `QA passed`, test-mode charges, emails to the owner. GOAL §8. [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md)

## Post-launch measurement window
<!-- How long to wait before evaluating, which metrics to read, when to consider the experiment concluded. -->
When the owner asks for numbers; the weekly First-100 note was dropped on 2026-12-01 ([decision](../decisions/2026-12-01-no-weekly-report.md)). See [rituals](../knowledge/org/rituals.md) and [metrics](../knowledge/product/metrics.md). A window per feature: TODO.

## TODO
PM-fillable. How long to watch a feature after it ships before calling it.
