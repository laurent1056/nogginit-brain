# Decision: The app's own AI runs on Claude Haiku to keep API costs down

## Status
decided

## Date
2026-11-23

## Context
Every model call the app makes (Filey's chat, filing added files, the AI tools) costs money on every use. The owner picked the model for the app separately from the model used to build it.

## Options considered
1. Haiku for every in-app call, with an override setting.
2. A larger model for the app.

## Decision
The app uses claude-haiku-5-5 for chat, filing and AI tools. A setting can override it. Changing it is the owner's call.

## Why
Cost. The owner: "not for coding, just for the api costs". On 2026-11-24 they added that the app should be the "lowest cost and fastest for the end user".

## Evidence
- Owner choice dated 2026-11-23 with the quote above  [source/adhoc/2026-11-28-nogginit-project-claude-md.md](../source/adhoc/2026-11-28-nogginit-project-claude-md.md)
- Accepted launch risk: Haiku passes 4 of 17 eval scenarios, and changing the model is the owner's call  [source/adhoc/2026-11-28-nogginit-build-plan.md](../source/adhoc/2026-11-28-nogginit-build-plan.md)

## Explicitly NOT doing
- Running coding sessions on Haiku  [source/adhoc/2026-11-28-nogginit-project-claude-md.md](../source/adhoc/2026-11-28-nogginit-project-claude-md.md)

## What would reverse this
The weekly First-100 note shows people saying Filey's answers are wrong or weak, and a rerun of the 17-scenario eval shows a larger model passing clearly more scenarios at a monthly cost the AI cap can carry.

## Remaining ambiguities
- No one has measured yet whether 4 of 17 matters to real users. The build plan says the weekly First-100 note reports what people say about answers.
- The eval compared Haiku's 4 of 17 against a 15 of 17 result recorded elsewhere. That run's setup isn't in this brain.

## Linked
- Hypotheses: [../hypotheses/first-100.md](../hypotheses/first-100.md)
- Strategy: [../knowledge/strategy.md](../knowledge/strategy.md) § Bets vs. commitments
- Stakeholders informed: [../stakeholders/laurent-courtines.md](../stakeholders/laurent-courtines.md)
