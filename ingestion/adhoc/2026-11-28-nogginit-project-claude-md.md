# Ingestion — NogginIT project CLAUDE.md (owner choices)

- **Source:** [source/adhoc/2026-11-28-nogginit-project-claude-md.md](../../source/adhoc/2026-11-28-nogginit-project-claude-md.md)
- **Date of artifact:** as of NogginIT `origin/main` 244e37a, retrieved 2026-11-28
- **Kind:** adhoc (the build repo's operating rules and dated owner choices)

## Summary
- **Decision (owner, 2026-11-23):** The app uses `claude-haiku-5-5` to keep API costs down: "not for coding, just for the api costs".
- **Decision (owner, 2026-11-24):** "lets code with opus 5.5". Build and review run on Opus 5.5; the app stays on Haiku.
- **Decision (owner, 2026-11-23, deferred):** Users never see diffs or git words. "I don't want to show people diff files… more consumer language and style." Skills come only from three phuryn repos.
- **Observation (owner, 2026-11-23):** "don't give me instructions that I don't need to do."
- **Observation (owner, 2026-11-23):** "I want you to keep moving." Ask first only for anything that ships outward, real spend over $10, or anything irreversible.
- **Observation (owner, 2026-11-24):** "You keep adding new things that we did not discuss." Anything a slice didn't name goes to the coordinator first.
- **Decision (owner, 2026-11-26):** "Hide Slack for now."
- **Observation:** Rules that never bend: every brain write goes through the validator; `source/` files are write-once; every claim carries a provenance tag; every query is scoped to one workspace; no secrets in the repo.

## Routed to
- [decisions/2026-11-23-haiku-for-the-app.md](../../decisions/2026-11-23-haiku-for-the-app.md)
- [decisions/2026-11-24-code-and-review-on-opus.md](../../decisions/2026-11-24-code-and-review-on-opus.md)
- [stakeholders/laurent-courtines.md](../../stakeholders/laurent-courtines.md)
- [rules/shipping.md](../../rules/shipping.md)
- [knowledge/product/features/consumer-voice-rewrite.md](../../knowledge/product/features/consumer-voice-rewrite.md)
