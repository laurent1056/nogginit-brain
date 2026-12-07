# Decision: Session learnings, hypotheses and decisions go to this brain, not the app repo

## Status
decided

## Date
2026-12-01

## Context
The owner's personal settings ask Claude to keep knowledge, hypotheses, rules and decision records after each task. The NogginIT app repo's CLAUDE.md doesn't allow decision records or extra docs, so none were written there. The owner pointed them here.

## Options considered
1. Write them into this brain in its own format: `source/` → `ingestion/` → `decisions/`, `hypotheses/`, `knowledge/`, `rules/` (picked).
2. A separate `knowledge/<domain>/{knowledge,hypotheses,rules}.md` tree plus `/decisions/` as the personal settings describe.
3. Keep them only in the app repo's handoff notes.

## Decision
Option 1. This brain already has homes for each kind of note, with schemas and a validator. A second layout beside it would split the same knowledge into two places. From here on, a coding session that learns something durable about NogginIT writes it here and pushes `main`.

**Restated 2026-12-07:** the owner keeps both repos open side by side: this brain holds documents, decisions, skills and other non-code material; `laurent1056/nogginit` holds the app's code (and the handoff notes and system docs its own CLAUDE.md lists). Filey's voice skill lives here, at `.claude/skills/filey-voice/`.

## Why
One canonical home per concept (this brain's CLAUDE.md § Canonical ownership). The brain's hypothesis and rule files already play the parts the personal settings describe (hypotheses need more data; rules are confirmed).

## Evidence
- Owner, replying to the note that the app repo doesn't allow them: "send them to github.com/laurent1056/nogginit-brain"  [source/adhoc/2026-12-01-coordinator-chat.md](../source/adhoc/2026-12-01-coordinator-chat.md)
- The app repo's rule: no "changelogs or decision records" beyond the listed docs  [source/adhoc/2026-11-28-nogginit-project-claude-md.md](../source/adhoc/2026-11-28-nogginit-project-claude-md.md)

- Owner: "lets keep both nogginit and nogginit-brain open. Just make sure that the brain is for documents, decisions and other things, while nogginit is for the actual app code"  (stakeholder-verbal, Laurent Courtines, 2026-12-07)

## Explicitly NOT doing
- A parallel `knowledge/<domain>/knowledge.md` tree or a root `/decisions/` outside this brain's layout  (chat, no artifact)
- Storing addresses or other personal details here, even when a session learns them  (chat, no artifact)

## What would reverse this
The owner asks for the domain-folder layout from their settings, or this brain stops being the place sessions read before work.

## Remaining ambiguities
- This brain is a public repository. Anything private stays out of it.

## Linked
- Hypotheses: none
- Strategy: [../knowledge/strategy.md](../knowledge/strategy.md)
- Stakeholders informed: [../stakeholders/laurent-courtines.md](../stakeholders/laurent-courtines.md)
