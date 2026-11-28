# Decision: Build and review NogginIT with Claude Opus 5.5

## Status
decided

## Date
2026-11-24

## Context
NogginIT is built by Claude sessions: a coordinator, makers, a reviewer and QA. The owner set which model does which job. Earlier the same day the plan had Sonnet writing the code.

## Options considered
1. Sonnet writes the code, Opus 5.5 reviews and coordinates.
2. Opus 5.5 writes, reviews and coordinates.

## Decision
Opus 5.5 builds, reviews and coordinates. A fresh Opus session reviews each build. The app itself stays on Haiku.

## Why
The owner said "lets code with opus 5.5" while starting the simplification plan. The earlier line set the intent: the coder does the work, and the highest-level Opus reviews it and sends feedback back.

## Evidence
- Owner, 2026-11-24: "code in sonnet, review and ochestrate in opus 5.5, interal tools in nooginit haiku."  [source/adhoc/2026-11-28-nogginit-project-claude-md.md](../source/adhoc/2026-11-28-nogginit-project-claude-md.md)
- Owner, 2026-11-24: "lets code with opus 5.5", which replaces the Sonnet-maker part  [source/adhoc/2026-11-28-nogginit-project-claude-md.md](../source/adhoc/2026-11-28-nogginit-project-claude-md.md)
- The goal's roles list Opus 5.5 for coordinator, maker and reviewer, with QA on Sonnet  [source/adhoc/2026-11-28-nogginit-goal.md](../source/adhoc/2026-11-28-nogginit-goal.md)

## Explicitly NOT doing
- Sonnet as the maker  [source/adhoc/2026-11-28-nogginit-project-claude-md.md](../source/adhoc/2026-11-28-nogginit-project-claude-md.md)

## What would reverse this
The owner names a different coding model, or a phase's build spend goes over the goal's $200-per-phase cap.

## Remaining ambiguities
- The sources don't say whether QA staying on Sonnet is a deliberate choice or carried over from before the change.

## Linked
- Hypotheses: none yet
- Strategy: [../knowledge/strategy.md](../knowledge/strategy.md) § Bets vs. commitments
- Stakeholders informed: [../stakeholders/laurent-courtines.md](../stakeholders/laurent-courtines.md)
