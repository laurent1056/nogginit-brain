- Source: NogginIT repo `CLAUDE.md` at origin/main 244e37a
- Retrieved-at: 2026-11-28
- Ingestion: [ingestion/adhoc/2026-11-28-nogginit-project-claude-md.md](../../ingestion/adhoc/2026-11-28-nogginit-project-claude-md.md)

---

~~~~~~markdown
# NogginIT

Hosted "second brain" for product managers who don't use git, built on phuryn/pm-brain (MIT). Domain: getnogginit.com.

- What we're building and why: `docs/SPEC.md`
- How and in what order: `docs/BUILD-PLAN.md`. Each session owns one row of its Sessions table.
- Brand assets: `brand/` (Filey mascot, pencil-N mark, tokens in `brand/brand-board.html`)

## Starting a session

1. Read this file, your slice of `docs/BUILD-PLAN.md`, and the latest note in `docs/work/`. Read other files only when the task needs them.
2. Build to the slice's **Done when** list. When it passes, stop.
3. Finish by ticking the boxes in the plan, committing, and writing `docs/work/S<n>.md`: done, open, gotchas, ideas. 10 lines at most.

## Stack

pnpm monorepo, TypeScript strict. `apps/web` (Next.js App Router on Vercel; its routes run Filey's Anthropic SDK tool loop in-process, `maxDuration` 800), `packages/{store,validator,brain-kit,search,db,pm-skills}`. Supabase: Auth (Google + magic link), Postgres with full-text search, Storage. Stripe used directly (no Clerk). Vitest, Playwright.

## Commands

`pnpm dev` · `pnpm build` · `pnpm test` · `pnpm lint` · `pnpm typecheck` · `pnpm db:reset` (local Supabase + seeded example brain) · `pnpm db:types` · `pnpm e2e`

## Rules that never bend

- Every brain write goes through `store.commit`, which runs the validator. Nothing writes brain tables directly.
- Files under `source/` are write-once.
- Every claim written to a brain carries a provenance tag; the validator rejects ones that don't.
- Every query and tool is scoped to one workspace id. Row-level security is on for every table.
- One commit per operation (one agent run, one manual save, one ingest).
- Keys and secrets live in `.env.local` and the hosting dashboards. Never in the repo, logs or test fixtures.
- `packages/brain-kit` is vendored pm-brain. Change it only as a patch listed in its `UPSTREAM.md`.

## Keep it lean

- Build what the Done-when needs. No abstractions, options or hooks for later phases.
- No new dependency unless it replaces real code and is widely used; say why in the handoff note.
- Tests only for: store, validator, workspace isolation, search ranking, one Playwright journey per phase, and a regression test per bug fix. No UI, snapshot or framework tests, no Supabase mocks, no coverage targets.
- Docs only: SPEC, BUILD-PLAN, GOAL, this file, `UPSTREAM.md`, handoff notes, and the system docs in `docs/` (ARCHITECTURE, FLOWS, PERMISSIONS, VARIABLES, AUTOMATION, EMAILS, CRON, SEO, owner asked 2026-11-25; TESTS, the test-coverage map, 2026-11-26). Keep those true to the code when your slice changes what they describe. No other architecture docs, READMEs per package, changelogs or decision records.
- Scripts only the `package.json` ones above. No shell helpers or generators.
- No feature flags, config systems, plugin layers, retry frameworks, caches or queues unless the slice names them.
- Handle errors where input arrives (routes, agent tools, uploads, MCP); don't wrap internal calls.
- Don't refactor or rename code outside your slice.
- An idea outside the slice goes on the handoff note's "ideas" line, not in the code. Anything the slice didn't name (a service, key, dependency, dashboard setting or owner step) goes to the Opus coordinator first, who prefers dropping it; one the owner must do is asked in the coordinator's next message, never left in a note. (2026-11-24: the owner learned of a needed search key only after deploy, and said "You keep adding new things that we did not discuss.")
- If the slice runs long, stop and write down what's left instead of piling on workarounds.

## When something fails

- **Fix the cause, then move on.** A one-time failure gets a fix, not a new permanent check, guard, fallback or validation layer.
- **Prefer removing to adding.** If code in your slice is wrong or in the way, simplify or delete it rather than building around it.
- **Same failure twice: stop.** Don't try a third approach. Write what happened and what you'd try next in the handoff note, and tell the user.
- **Don't invent limits.** No made-up timeouts, retries, thresholds or extra gate conditions. Use a number from the plan or the vendor's docs, or ask.
- **A gate says exactly what the plan says.** "Done when X passes" means X, with no "unless Y" added.
- **Checks match the risk.** Don't re-run checks that already passed on unchanged code. Don't redo a subagent's work; read its result and spot-check at most.

## Deploys

- Deploys are the platforms' own: push to GitHub → Vercel; `supabase db push` for migrations. No custom deploy scripts or deploy frameworks.
- A deploy takes minutes. If one takes over 15 minutes or fails twice, stop and tell the user. Don't build tooling around it.

## Review sessions (S3, S7, S9, S12)

Check the phase's Done-when on the preview deploy, run the tests, read the diff. List only real bugs (wrong behavior, data leaking between users, lost data, exposed secrets), each with how to reproduce it. A Sonnet maker fixes them, then the Opus reviewer checks again, until none are left. Put style opinions in the handoff note. End with the preview URL and a 3–6 step click-through for the user to try. The phase is done only once they've clicked through it and it worked.

## Owner choices (dated, in the owner's words)

- **2026-11-23, model:** the app uses `claude-haiku-5-5` (`WORKER_MODEL` overrides it) to keep API costs down. "not for coding, just for the api costs": coding sessions don't run on Haiku.
- **2026-11-24, models:** "code in sonnet, review and ochestrate in opus 5.5, interal tools in nooginit haiku." Build rows run on Sonnet, review rows and the coordinator on Opus 5.5, the app on Haiku. Owner, same day: "We want the coder to do the work, and the highest level opus to review the work and ensure its working and as expected with feedback to go back to sonnet to do the work. The app itself should use haiku… the app chat, the parsing, the document writing etc. lowest cost and fastest for the end user." "internal tools withing nooginit meaning the parsing, ingest etc of the app itself": every model call the app makes (chat, filing added files, the AI tools) uses `MODEL` in `@nogginit/search`.
- **2026-11-24, coding model:** "lets code with opus 5.5" (said while starting the simplification plan). Build work now runs on Opus 5.5 as well; a fresh Opus session still reviews it, and the app itself stays on Haiku. This replaces the Sonnet-maker part of the line above.
- **2026-11-23, voice (deferred):** "I don't want to show people diff files… more consumer language and style." Users never see diffs or git words such as commit, revert or diff. Match the tone of https://gbrain.io/. Take skills only from phuryn/pm-brain (`.claude/skills/pm-brain`), phuryn/product-engineering and phuryn/work-humanizer. This becomes its own row, which the owner placed after the Phase 1 sign-off and before Phase 2. Until then, new UI copy avoids git words.
- **2026-11-23, owner asks:** "don't give me instructions that I don't need to do." Ask the owner only for steps the current code still needs. When a change removes a step, say right away that it's cancelled.
- **2026-11-23, autonomy:** "I want you to keep moving." Anything reversible and cheap (read, edit, run tests, research, draft, local experiments): do it, then report. Ask first only for: (1) anything that ships outward (deploy, publish, send, post, merge to main, anything users see); (2) real spend over $10; (3) anything irreversible (deleting or overwriting work you didn't create, force-push, dropping data). Pushing a branch for a preview deploy stays allowed, as GOAL.md says.
- **2026-11-25, Linear:** "I cant add liner. lets skip it, frankly, ive never heard of it." Phase 5 reads Notion, Jira and Slack. Linear isn't built. Nango's own Linear app was then offered; it asks to create issues and comments, and the owner said "Keep it dropped".
- **2026-11-26, Slack:** "Hide Slack for now." Slack reviews a Marketplace app only after 10 workspaces have used it in the last 28 days, and an app that collects messages with nothing inside Slack is on its list of unsuitable apps. Slack's code stays; Settings shows Slack only to a brain that already connected it, so it can disconnect.
~~~~~~
