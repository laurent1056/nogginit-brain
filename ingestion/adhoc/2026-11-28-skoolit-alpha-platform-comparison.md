# Ingestion — Skoolit Alpha platform comparison (sibling product)

- **Source:** [source/adhoc/2026-11-28-skoolit-alpha-platform-comparison.md](../../source/adhoc/2026-11-28-skoolit-alpha-platform-comparison.md)
- **Date of artifact:** the page says "Updated November 27, 2026". The owner pasted it into chat on 2026-11-28. The author is not named.
- **Kind:** adhoc. The page is about Skoolit, a sibling product of NogginIT. It is not about NogginIT.

## Summary
- **Observation:** The page compares two Skoolit builds as candidates for the first invited Alpha wave: Existing Skoolit (forge-trust/skoolit) and Founder Restart (laurent1056/skoolit-restart-gstack).
- **Proposal (the page's author, not the owner's decision):** keep Existing as the provisional Alpha baseline, and give both builds two working weeks to show what they can run and what still blocks them.
- **Interpretation:** Founder Restart sits in the owner's GitHub account, so it is probably the owner's own build. The page doesn't say who wrote the comparison.

## Forecasts (Observation)
The clock runs from staffed kickoff until the build is ready to invite the first wave.

| | Existing Skoolit | Founder Restart |
|---|---|---|
| Calendar weeks | 10–16 | 15–23 |
| Engineer-weeks | 15–25 | 23–36 |
| Engineering capacity with two engineers | 7.5–12.5 weeks | 11.5–18 weeks |

- The ranges overlap at weeks 15–16.
- The November 26 and November 27 projections are the same. The page says they held after the morning check.
- The forecasts assume two dedicated engineers, shared QA and release support, timely founder decisions, and each team staying on its own stack. Provider delays beyond the engineering schedule can extend either range.

## Capability matrix (Observation)
The matrix covers 32 capabilities. It starts from the November 25 snapshots and adds a targeted November 27 refresh.

| | Real | Partial | Zero |
|---|---|---|---|
| Existing Skoolit | 15 | 14 | 3 |
| Founder Restart | 11 | 15 | 6 |

- **Definitions:** Real means a complete code path. Partial means a working subset. Zero means no working path. Paths that only run on mocks or fixtures get zero credit.
- **Only Existing has these (Real or Partial where Restart has Zero):**
  - forwarded email to parent actions
  - text PDF and DOCX with a safe fallback
  - browser push and timed reminders
  - the live Busy Layer and conflicts
- **Only Restart has this (Real where Existing has Zero):** provisioning the shared Skoolit calendar. Restart is also Real on one-time create, update and cancel, where Existing is Partial.
- **Neither build has these (Zero on both):** Alpha cohort invitations, and the round-trip for recurring Google Calendar series.

## Strongest evidence and main schedule risk (Observation)
- **Existing:**
  - Strongest evidence: a forwarded email produces saved parent actions. Broader sender controls, extraction safeguards and protected release evidence are in place.
  - Main risk: getting approved Gmail access, then running the full Gmail-to-Calendar test on one staging build.
- **Restart:**
  - Strongest evidence: the hosted rehearsal covered founder onboarding, one-time Google Calendar events, a source lookup in Gmail and a scheduled digest.
  - Main risk: opening Gmail intake to senders the parent picks, getting attachments and account deletion working, and proving the new co-parent calendar flow (PR #77) with two real Google accounts. PR #77's QA so far used synthetic data and simulated Google responses.

## What the page says is still open (Observation)
- **No owners:** the provider run (#350) and the staging activation case (#720) have no GitHub assignee. The page says to name an owner and a decision date for both before relying on the forecast.
- **Gaps on both builds:**
  - masking parents', guardians' and children's names is unverified
  - stopping routine tracking while keeping existing commitments is unverified
  - recurring Calendar events still have to be built
  - neither build has a qualifying Gold benchmark result
- **Google:**
  - OAuth approval and assessor coverage are unconfirmed for both builds.
  - Google lists about six weeks for restricted-scope verification. The page's example: six extra weeks for Existing alone would move its midpoint from 13 to 19 weeks, level with Restart's.
  - Gmail and Calendar grants in External Testing expire after seven days.
- **Alpha readiness bar:**
  - zero P0 defects
  - at least 80% onboarding completion, measured as verified Step 5 activations divided by Step 1 views
  - a target of 50 promoted Valid-Real fixtures as the measure of Gold coverage

## The two-week checkpoint (Proposal, the page's author)
- **The test:** run the same test on both builds. Use a real Gmail inbox, a sender the parent confirmed, and a realistic school message with several actions and a text PDF or DOCX. Check that:
  - content is processed only after the sender is confirmed
  - Home shows the right child, actions and source link
  - the event can be read back from Google Calendar
- **Forwarding:** while Gmail is pending, rehearse verified forwarding.
- **What the results change:**
  - If Existing passes and its forecast still leads, keep it.
  - Reopen the choice if Restart passes, has a staffed and dated plan, and either has the earlier forecast or Existing still has no credible date to clear its blocker.
  - If neither passes, set the next evidence checkpoint before setting an enrollment date.
- **At kickoff:** confirm Google coverage for each build: project, clients, scopes, verification status and assessor coverage.

## Test systems and security (Observation)
- **Existing:**
  - Main is protected.
  - One earlier full PR check took about 44 minutes. The median of three ARM64 Full Core pilot runs was 22m09s.
  - The protected check blocked PR #1635 until live provider evidence for that revision was supplied.
  - It has broader documented controls for source material, restores and release admission.
- **Restart:**
  - PR #60's checks took about four minutes and ran 1,355 Vitest and 295 Node cases.
  - GitHub reports its main as unprotected.
  - It has row-level security in PostgreSQL, and a setup-privacy fix that was tested and shipped in a private release.
- **Not comparable:** the page says the 44-minute and four-minute samples covered different checks and don't estimate typical time to merge.
- **Source revisions used:** Existing `d7755b984`, Restart `aa67f8723`.

## History (Observation)
- July 15, 2026 was the historical Alpha target. The project is still pre-Alpha.
- The August recovery plan recorded drift between the PRD, the build brief and the implementation.
- The team approved PRD 1.7.2 on October 5. The November 26 staging rollout passed its forwarding canary and traffic shift.

## Where it touches NogginIT
- **Observation:** the page's seven-day expiry for External Testing grants matches what NogginIT's build plan already records for Calendar (line 347). [source/adhoc/2026-11-28-nogginit-build-plan.md](../../source/adhoc/2026-11-28-nogginit-build-plan.md)
- **Interpretation:** it is the same Google rule, so it is not a second source for anything about NogginIT.
- **Observation:** the six-week figure is for restricted scopes. NogginIT's owner step 14 submits read-only Calendar access for review.
- **Assumption (not checked against Google's current list):** Calendar read-only is a "sensitive" scope, not a "restricted" one, so the six-week figure probably doesn't apply to step 14. The brain has no estimate of how long step 14's review will take.
- **Interpretation:** the Skoolit forecasts assume timely founder decisions. If the founder is NogginIT's owner, Skoolit's two-week checkpoint and the [First 100](../../knowledge/product/features/first-100.md) push compete for the same person's time. The brain records nothing about this, and one artifact plus an inference doesn't meet the bar for a strategy tension.
- **Observation:** the brain already names Skoolit twice:
  - as NogginIT's brand sibling [source/adhoc/2026-11-28-nogginit-spec.md](../../source/adhoc/2026-11-28-nogginit-spec.md)
  - as the owner of the `supabase-celeste-planet` project, which is to be kept [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)

## Contradictions
- None with NogginIT's pages.

## Gaps in the paste
- The page's link labels (PR numbers, "Staging rollout" and so on) came through as plain text, without their links. The claims can't be traced to their PRs from this copy.

## Routed to
- Nothing promoted. This is a sibling-product artifact, with no evidence about NogginIT's users, metrics or decisions. No INDEX changes.
