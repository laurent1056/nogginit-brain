- Source: "Skoolit Alpha platform comparison", a page pasted into chat by the owner on 2026-11-28 with `/ingest`. The page says "Updated November 27, 2026". Its author is not named. It compares two builds of Skoolit: Existing Skoolit (forge-trust/skoolit) and Founder Restart (laurent1056/skoolit-restart-gstack). Skoolit is a sibling product of NogginIT, not NogginIT. The page's link labels came through as plain text; the links themselves were not in the paste.
- Retrieved-at: 2026-11-28
- Ingestion: [ingestion/adhoc/2026-11-28-skoolit-alpha-platform-comparison.md](../../ingestion/adhoc/2026-11-28-skoolit-alpha-platform-comparison.md)

---

~~~~~~text
Updated November 27, 2026

Skoolit Alpha
platform comparison
I’d keep Existing Skoolit (forge-trust/skoolit) as the provisional Alpha baseline. It still has less work left on forwarding, supported attachments, and audit evidence. Restart narrowed the gap on setup privacy and co-parent calendar access. Founder Restart (laurent1056/skoolit-restart-gstack) has the stronger hosted proof of one-time Google Calendar writes. That matters while Existing is still waiting to prove the full Gmail-to-Calendar flow. Give both builds two working weeks to show what they can run and what’s still blocking them. Restart hosted rehearsal · Existing’s first Alpha milestone

Explore the matrix
Working Page
Estimated time to first invited wave
Existing Skoolit
10–16 weeks
Founder Restart
15–23 weeks
0
5
10
15
20
25
Calendar weeks from staffed kickoff. The forecasts overlap at weeks 15–16.

Decision at a glance
Decision factor	Existing Skoolit	Founder Restart
Time to first invited Alpha wave	10–16 calendar weeks	15–23 calendar weeks
Engineering effort	15–25 engineer-weeks	23–36 engineer-weeks
Strongest evidence	Forwarded email produces saved parent actions. Broader sender controls, extraction safeguards, and protected release evidence are in place.	The hosted rehearsal covered founder onboarding, creating and managing a one-time Google Calendar event, looking up the source in Gmail, and delivering a scheduled digest.
Main schedule risk	Getting approved Gmail access and running the full Gmail-to-Calendar test on one staging build.	Opening Gmail intake to parent-selected senders and getting attachments and account deletion working for the cohort, plus proving the new co-parent calendar flow with two Google accounts.
The clock starts at staffed kickoff and stops when the build is ready to invite the first wave. With two engineers fully occupied, the work adds up to 7.5–12.5 weeks of engineering capacity for Existing and 11.5–18 weeks for Restart. The calendar estimates allow for sequencing, integration, and shared QA and release support. They assume timely founder decisions and each team staying on its own stack. The ranges overlap at weeks 15–16. The cohort evaluation begins after the first wave starts.

Changes since the last review
Existing Skoolit. The November 26 protected staging run passed the forwarding canary and shifted traffic. The current Gmail activation task calls for a reviewed rollout to existing staging testers and remains open. The full Gmail-to-Calendar run is also open. Source-worker preflight can now check reachable Secret Manager policies and explicitly marks inherited IAM unverified when it cannot be checked. Live certification and activation still need their own evidence. The automated release publisher merged with activation disabled. Staging rollout · Gmail activation · Alpha milestone · Release publisher #1617 · Source-worker IAM #1644

Founder Restart. PR #66 now records the private demo release of setup ownership and stale-tab protections. The release report lists 25 PostgreSQL, 10 browser, and six hosted checks passing. It records migration verification and denial on older wizard deployments. This was a setup rollout in the test environment. Setup release #66 · Release revision

Restart’s Home, extraction, and co-parent changes. Home dismissal with Undo, durable school-card corrections, dated digest sections, and the Gold backlog filter merged. The private demo release branch contains these changes. Source and isolated QA cover the Home workflows. A fresh serving-revision check for the newer build is still pending. The later commits preserve distinct obligations from one email and add read-only co-parent access to the owner’s original Google Calendar. Those commits are also on the private release branch. Their recorded QA used synthetic data and simulated provider responses. The co-parent grant and removal still need a private walkthrough with two real Google test accounts. Dismiss #67 · Gold backlog #69 · Corrections #70 · Home digest #71 · Distinct school actions #76 · Shared calendar #77 · Private release branch revision

The synthetic Gold replay, saved-event conflict display, and child activities and interests are still open on main. The setup and account-cleanup draft closed without merge. A qualifying Gold result, live Busy Layer, and hosted account offboarding still need proof. Gold replay #72 · Calendar conflict slice #73 · Child profile #74 · Account cleanup #75

What held up the earlier plan
July 15, 2026 was the historical Alpha target. The project is still pre-Alpha. The August recovery plan records that the PRD, the build brief, and the implementation had drifted. The October amendment settled several requirements, and the November 26 staging rollout passed its forwarding canary and traffic shift. The combined provider run is still open. As of this review, neither the run (#350) nor the staging activation case (#720) has a GitHub assignee. Name an owner and a decision date for both before relying on the new forecast. Historical target · August recovery record · October decisions · Earlier staging rollout · November 26 staging rollout · Provider run #350 · Staging activation #720

Capability evidence matrix
Expand any row to see the sources behind its rating. November 25 baseline with a targeted November 27 refresh.

Existing Skoolit
15 real
14 partial
3 zero
Founder Restart
11 real
15 partial
6 zero
Real means a complete code path. Partial means a working subset. Zero means no working path. Mock-only and fixture-only paths earn zero credit.

Search capabilities
e.g. Gmail or Calendar
Group
All groups
Compare
All ratings
Reset
32 capabilities

Alpha capability
Existing Skoolit
Founder Restart
Entry and account
Google sign-in and account binding
Existing Skoolit:Real
Founder Restart:Real
Five-step setup and consent
Existing Skoolit:Real
Founder Restart:Real
Alpha cohort invitations
Existing Skoolit:Zero
Founder Restart:Zero
Stripe trial and payment recovery
Existing Skoolit:Real
Founder Restart:Partial
Inbox and extraction
Gmail OAuth and consent
Existing Skoolit:Real
Founder Restart:Real
Monitored senders and discovery
Existing Skoolit:Real
Founder Restart:Partial
First-connect 30-day backfill
Existing Skoolit:Partial
Founder Restart:Partial
Ongoing Gmail intake
Existing Skoolit:Partial
Founder Restart:Partial
Forwarded email to parent actions
Existing Skoolit:Real
Founder Restart:Zero
Typed body extraction
Existing Skoolit:Real
Founder Restart:Real
20-action ceiling and incomplete-source safety
Existing Skoolit:Real
Founder Restart:Partial
Text PDF and DOCX with safe fallback
Existing Skoolit:Partial
Founder Restart:Zero
Home and notifications
Home digest, Needs Review and action state
Existing Skoolit:Real
Founder Restart:Partial
View Original and correction
Existing Skoolit:Real
Founder Restart:Real
Scheduled email digest
Existing Skoolit:Real
Founder Restart:Real
Browser push and timed reminders
Existing Skoolit:Partial
Founder Restart:Zero
Installable web app
Existing Skoolit:Real
Founder Restart:Real
Calendar and conflicts
Google Calendar OAuth
Existing Skoolit:Real
Founder Restart:Real
Provision the shared Skoolit calendar
Existing Skoolit:Zero
Founder Restart:Real
One-time create, update and cancel
Existing Skoolit:Partial
Founder Restart:Real
Rules, Ask-to-Create and time zones
Existing Skoolit:Partial
Founder Restart:Partial
Duplicate detection and follow-up handling
Existing Skoolit:Partial
Founder Restart:Partial
Recurring provider series round-trip
Existing Skoolit:Zero
Founder Restart:Zero
Live Busy Layer and conflicts
Existing Skoolit:Partial
Founder Restart:Zero
Household and privacy
Multi-child profiles and settings
Existing Skoolit:Real
Founder Restart:Real
Co-parent invitations, join and revocation
Existing Skoolit:Partial
Founder Restart:Partial
Co-parent shared actions and owner-only controls
Existing Skoolit:Partial
Founder Restart:Partial
Encrypted source custody and expiry
Existing Skoolit:Partial
Founder Restart:Partial
Provider disconnect and owner account deletion
Existing Skoolit:Partial
Founder Restart:Partial
Alpha evidence and operations
Gold authoring and evaluation
Existing Skoolit:Real
Founder Restart:Partial
Alpha support and recovery
Existing Skoolit:Partial
Founder Restart:Partial
Integrated Google inbox-to-calendar proof
Existing Skoolit:Partial
Founder Restart:Partial
What Alpha requires
The team approved PRD 1.7.2 on October 5. If a parent can’t connect their inbox directly, verified household forwarding with consent can satisfy the required onboarding step. The app must show that forwarding is in use and let the parent connect their provider later. For Alpha readiness, run the full flow with a real Google inbox and a realistic school message with several actions and a digital-native attachment. Check that Home shows the right actions and read the resulting event back from Google Calendar. Approved PRD patch · Alpha readiness criteria

For Alpha, the app writes to one Skoolit-created calendar per connected parent. If the parent separately grants access to availability, the app shows only the times marked Busy. Text PDF and DOCX processing is limited to 10 MB and 25 pages. The October amendment also requires masking confirmed parent, guardian, and child names in communications shown to parents. When a parent stops routine tracking, existing accepted events and open commitments still need updates, cancellations, and permitted reminders until they close. Product decision register

The interactive matrix starts from the November 25 feature snapshots and incorporates the November 27 changes in the affected rows. New claims cite the relevant PR, test, or release. A Real rating means there’s a complete code path for that capability. Partial means a smaller piece works. Mock-only, fixture-only, and presentation-only paths earn zero credit. A hosted run counts for the revision and environment where it ran. Existing feature snapshot · Restart feature snapshot

Gaps that affect the first wave
Requirement	Existing Skoolit	Founder Restart
Parent-facing name masking	Unverified for summaries, previews, and source excerpts.	Unverified for summaries, previews, and source excerpts.
Stop routine tracking and preserve commitments	Routine stop is unverified. The sender-removal path deletes actions and their local Calendar records when no other active sender rule authorizes the source. Removal implementation	Routine stop is unverified. Changing a monitored sender from Add to Skip is rejected. Sender decision
Co-parent invitations, joining, and revocation	Code exists for all three. Hosted delivery has evidence. Hosted acceptance and revocation still need proof. Staging evidence	PR #77 adds an owner invitation, Google-account-bound join, and removal for read-only access to the owner’s original calendar. The targeted PostgreSQL suite used simulated Google responses. The live two-account grant and removal proof and the broader shared operations remain open. Shared calendar #77
Recurring Google Calendar events	A working recurring-series round-trip still needs to be built. Provider write	Hosted one-time writes work. Recurring-series operations still need to be built. Calendar write constraints
Gold benchmark	The scorer reports action precision, recall, and F1, field accuracy, source coverage, classification accuracy, and trust failures. A qualifying Alpha result remains unverified. Scorer	Manual label, model comparison, and export workflows exist. Open PR #72 adds synthetic replay for regression detection. A qualifying Alpha evaluation on comparable data still needs to be produced. Synthetic replay #72 Comparison output
Run both October checks on each build. Verify that confirmed names are masked while dates, locations, and action details stay useful. Then stop routine tracking and check that new routine items are suppressed while existing commitments still receive allowed updates, cancellations, and reminders. Name masking · Routine tracking

The critical path to the first wave
Work package	Existing Skoolit	Founder Restart
Gmail and 30-day backfill	2–4 weeks. Enable the workers and verify that they process only confirmed senders.	3–5 weeks. Expand the private two-domain flow to parent-selected senders. Add automatic backfill and ongoing intake.
Forwarding and PDF/DOCX	2–3 weeks. Connect forwarding to onboarding. Verify supported attachments, the Needs Review fallback, and what happens when a message yields too many actions.	5–8 weeks. Build parent forwarding and safe attachment intake, then feed them into the existing extraction flow.
Google Calendar	4–6 weeks. Set up calendars and provider writes through the normal parent flow. Add recurring-series behavior and live availability.	3–5 weeks. Build on the working one-time event flow with recurrence, automatic rules, and live availability and conflict checks.
Co-parent access and privacy lifecycle	3–5 weeks. Finish co-parent invitations, joining, revocation, and shared workflows. Verify that deletion and expiry work across data stores in the hosted build.	6–9 weeks. Extend the new read-only calendar invite flow to the full Alpha household scope, prove live provider revocation, and wire owner deletion to data-removal jobs. Verify expiry.
Enrollment, billing, and support	2–3 weeks. Add cohort invitations and verify billing and enrollment pause on the build the cohort would use.	3–5 weeks. Add cohort invitations, move the private Stripe test setup to the approved billing configuration, and verify recovery and support.
Gold evaluation and Alpha acceptance	2–4 weeks. Run the existing scorer and finish the Alpha acceptance tests on the build the cohort would use.	3–4 weeks. Use the operator review results to build comparable benchmark evidence and test the full Alpha workflow.
The table shows engineer-weeks. Household access, data custody, and enrollment work can run alongside provider work. The first dependency for Existing is approval and activation of Gmail content access and Calendar writes on the same staging build. Restart first needs general sender authorization and supported attachment intake before it can use its working Calendar path for the same test. Both estimates include the engineering needed to get those paths working. See the Google section for the effect of approval delays.

Existing Skoolit. Name the test owner and secure approval for the staging build to process Gmail content for confirmed senders and write to the parent’s Skoolit calendar. Then run the whole workflow on that build. The staging rollout and forwarding canary passed. Gmail activation, the full workflow test, and hosted offboarding are still open. In parallel, test co-parent access and deletion and finish recurrence and availability. Staging rollout · Gmail-to-Calendar test #350 · Restricted Gmail #660 · Backfill #725 · Co-parent #489 · Account deletion #329

Founder Restart. The private rehearsal gives this build a working one-time Google Calendar path. Extend consent to parent-selected senders, accept and safely store PDF and DOCX attachments, then send the extracted actions through to Google Calendar. In parallel, prove the new co-parent calendar invitation and removal with two Google accounts, finish the required shared operations, and implement owner offboarding. General attachments and household lifecycle still account for substantial work. Shared calendar #77 Private hosted rehearsal · Gmail consent boundary · Offboarding contract

Before invites go out, confirm that the build meets the rest of the PRD’s Alpha readiness requirements, including zero P0 defects. Approve the evaluation window, enrollment ceiling, and wave sizes. Name who can admit families, who handles incidents and backs that person up, and who can pause enrollment. During the cohort, measure the 80% minimum onboarding completion rate as verified Step 5 activations divided by Step 1 views. Gold needs a qualifying evaluation. The target of 50 promoted Valid-Real fixtures measures coverage. Alpha governance #209 · PRD Alpha readiness criteria

Security controls
Existing Skoolit has broader documented controls for protecting source material, restoring data safely, and admitting releases. Restart has a concrete database access boundary and a tested and privately released setup-privacy repair. For Alpha, the decisive evidence is what each control does on the build families will use. The table cites implementation, test, and hosted evidence where each exists.

Control	Existing Skoolit	Founder Restart
Identity and household access	Keycloak-backed sign-in. Server policies check active household membership and child access, with owner-only account deletion and a separate identity check. Household authorization · Deletion entry point	Auth.js uses identity-only Google sign-in. The server resolves current membership and per-member connections. A migration enables PostgreSQL row-level security and revokes direct client privileges on the listed tables. Prisma still relies on server-side authorization. Database migration Sign-in · Membership · Database boundary tests
Setup and session ownership	Account claiming binds an external identity to a durable Skoolit account. The protected browser lane covers selected parent and Keycloak journeys. Account claim · Protected CI example	The merged setup fix binds eligible drafts to a verified owner and checks the draft ID and revision before saving. PostgreSQL and browser tests cover account switches and stale tabs. The private demo release report confirms stale saves were rejected and older wizard deployments denied access. Draft checks · Tests and rollout
Google scopes and sender consent	The Gmail path separates sender discovery from a read-only content grant and checks the confirmed sender, grant, and rollout authority before source access. An exact Calendar write-only profile excludes availability from that grant. The staging tester activation remains open. Gmail source checks · Calendar scopes · Tester activation	Sign-in, Gmail, and Calendar grants are distinct. School content processing checks the signed-in owner, recognized grant, added sender, and versioned consent in the bounded two-domain flow. The hosted rehearsal proved one-time writes to a Skoolit-owned Calendar. Google scopes · Processing consent · Hosted rehearsal
Encryption and expiry	Protects stored Gmail refresh credentials and source locators. The custody deadline is bound to the original record, and expired or revoked custody stops pending source work. Protected credentials · Gmail custody · Expiry enforcement	Uses AES-256-GCM for stored tokens and encrypted temporary operator review material. The review store enforces expiry and can purge the encrypted material. The handoff still lists 30-day raw-source purge as unverified. Token encryption · Review custody · Handoff
Disconnect, deletion, and restore	Includes owner reauthentication, durable deletion, and a restore-safety check for removed records. Full hosted offboarding and physical backup expiry remain open. Deletion coordinator · Restore scope · Hosted deletion case	The Google disconnect flow fences local use and supports bounded revocation. The hosted rehearsal recorded a revocation hold for a shared legacy credential. The shared-calendar code now removes Skoolit-created grants and leaves direct Google grants under the owner’s control. Live two-account removal still needs proof. Sharing and removal #77 The account-deletion contract defines a broader workflow. Full execution and backup behavior remain unverified. Disconnect implementation · Hosted limits · Offboarding contract
Logging and provider callbacks	Calendar rollout requires a callback log exclusion and a candidate-bound readback. The Stripe ingress checks signatures. Calendar log controls · Stripe ingress	The Stripe ingress checks signatures. School processing records a consent version and permitted processing scope. The pre-account cleanup records a content-free audit entry. Stripe ingress · Consent record · Pre-account purge
Code and release controls	Protected main requires selected checks. The November 26 staging rollout recorded source admission, artifact verification, and a passing canary before traffic shift. The new automated publisher is disabled. Main rules · Protected rollout · Publisher status	The PR workflow uses pinned GitHub Actions, read-only repository permissions, and checkout without persisted credentials. Separate PostgreSQL and browser QA supported the setup fix. GitHub reports main as unprotected. PR workflow · Setup QA
Evidence before inviting families. For each candidate, record a cross-household denial, consent withdrawal stopping new processing, and one owner offboarding run that shows provider revocation, queued-work handling, source expiry, and backup behavior. For Restart’s Alpha candidate, retain the setup controls already verified on the private demo and prove that inviting and removing a second Google account grants and revokes access to the same calendar. Existing still needs the normal hosted restricted-Gmail path. Alpha readiness criteria · Restart setup release · Existing tester rollout · Shared calendar test scope

Google OAuth verification and security assessment
Existing Skoolit has more evidence ready for a Gmail restricted-scope assessment. It has documentation for sender authorization, encrypted data custody, log redaction, expiry, and safe restores. Some of those controls have reproducible tests or records. The team still needs to show live restricted Gmail processing, full offboarding, and physical backup expiry in the environment families will use. Gmail consent design · Calendar callback log privacy · Restore proof and limits

Restart has the better hosted Calendar walkthrough. In its private release, a parent authorized Gmail and Calendar separately, looked up a message in the right Gmail account, then added, edited, reloaded, and removed a real event. That flow is a good starting point for the reviewer video. The rehearsal also recorded a legacy credential that the team couldn’t revoke. Restart still needs evidence for full revocation, deletion, and backup handling. Private rehearsal · Gmail source proof

Check the Google project, OAuth clients, approved scopes, and the assessor’s Letter of Validation for the deployment families would use. OAuth approval and assessor coverage are both unconfirmed for each build. A different project or consent configuration can change the verification work. Ask the assessor whether any existing letter covers the intended deployment and its data handling. Each build needs matching domain and privacy disclosures, a walkthrough for each scope, and a record of what Google data reaches the model or a human reviewer. Gmail and Calendar grants in External Testing expire after seven days. Verification requirements · Testing grant limits · Google Limited Use policy · Changes to an approved app · Security assessment and validation letter

If the intended deployment is covered, use the staffing forecast once the team confirms the provider work can run on schedule. If it needs fresh or updated verification, prepare the submission at kickoff and file when the scope and walkthrough are ready. Add the waiting time that extends beyond the remaining engineering work. Google lists about six weeks for restricted-scope verification. As an illustration, six extra weeks for Existing alone would move its forecast midpoint from 13 to 19 weeks, level with Restart’s current midpoint. Google verification timing

What the test systems catch
Existing Skoolit does more to stop regressions from reaching main. The protected merge path requires build-test. It selects checks based on what changed, including real PostgreSQL, selected browser and identity flows, and the applicable .NET coverage gates for both overall and patch results (95% line and 85% branch). Full Core and database checks also run nightly. The November 25–26 changes sped up fixtures and removed the standalone AI trust step from required Core. The runtime safeguards and on-demand reports are still available. One earlier full PR check took about 44 minutes. The stock ARM64 change for protected Full Core merged. Its three pilot runs had a 22m09s median with the same test inventory, coverage, and PostgreSQL cleanup checks. That timing is for the Full Core pilots. Main rules · Protected PR check · Current Core change · Web test speedup · ARM64 Full Core and pilot timings #1632

Restart gives developers faster feedback. PR #54 fixed the stale Gold policy test and kept the approved $20 cap. PR #56 added a credential-free GitHub Actions workflow for install, type checks, lint, unit and script tests, and build. PR #60 ran those checks in about four minutes and reported 1,355 Vitest and 295 Node cases. The same GitHub check passed on the setup-privacy and shared-calendar PRs. Their PostgreSQL and browser or focused UI runs were separate QA. Draft PR #72 adds synthetic parser replay and a proposed CI regression gate. It has a passing candidate check, with the change still open. GitHub still shows main as unprotected. The workflow skips the separate PostgreSQL and browser suites. Requiring the fast check before merge and adding targeted authorization, persistence, and browser checks would make it more likely that regressions get caught before they land. Gold test fix · CI introduction · Workflow · Four-minute sample · Setup-privacy CI · Shared Calendar CI · Draft replay and proposed gate

What the extra gate caught. Existing’s protected check blocked PR #1635 when the run lacked live provider evidence for that revision. It passed after the matching evidence was supplied and the check reran. That shows the gate enforces current evidence and the wait it can add. The 44- and four-minute samples covered different checks and provide no estimate of typical time to merge. Failed admission · Passing rerun

The November 27 morning refresh uses Existing d7755b984 and Restart aa67f8723 for the latest source. Earlier checks and hosted observations stay tied to the recorded run and revision. Existing morning source · Restart morning source · Existing November 27 source · Restart November 27 source · Existing November 26 source · Restart November 26 source

Two-week decision checkpoint
Run the same test on both builds. At staffed kickoff, assign a test owner to each build and agree on authorized test data and the expected child, action categories, urgency, extracted fields, and Calendar outcome. Within two working weeks, use a real Gmail inbox and a parent-confirmed sender to process a realistic school message with several actions and a text PDF or DOCX. Verify that content is processed only after sender confirmation, that Home shows the expected child, actions, and source link, and that the event can be read back from Google Calendar. Record the serving build, expected and observed results, and any blocker with an owner and a resolution date. If the test uses a newly arriving message, record backfill as untested. First Alpha milestone #350 · Restart rehearsal
Rehearse verified forwarding while Gmail is pending. Sign in and run Steps 2 through 5. Confirm the household has authorized forwarding, the app shows the correct status, processing starts only after activation, and the parent can still connect Gmail later. Approved forwarding decision
Decide what the results change. Keep Existing as the default if it passes and its forecast still leads. Reopen the decision if Restart passes and has a staffed, dated plan for the remaining Alpha gates, and either its forecast is earlier or Existing still has no credible date to clear its blocker. If neither passes, set the next evidence checkpoint before setting an enrollment date. Full Alpha readiness criteria
Confirm Google coverage at kickoff. For each build, record the intended project, clients and scopes, Google verification status, assessor coverage, and the next submission step and owner if anything is outstanding. Use that to revise the two forecasts. Google guidance on application changes
Forecast history appendix
Record at most one projection per date when the team revisits the forecast. Keep earlier dates, their ranges, and the reason for any change. These estimates run from staffed kickoff to eligibility to invite the first wave.

Projection date	Existing Skoolit	Founder Restart	Basis
November 26, 2026	10–16 calendar weeks · 15–25 engineer-weeks	15–23 calendar weeks · 23–36 engineer-weeks	Baseline assumes two dedicated engineers, shared QA and release support, and timely founder decisions. Provider delays beyond the engineering schedule can extend either range.
November 27, 2026	10–16 calendar weeks · 15–25 engineer-weeks	15–23 calendar weeks · 23–36 engineer-weeks	Ranges held after the morning check. Existing’s full provider run remains open. Restart shipped setup privacy to the private demo and merged read-only co-parent sharing, with live two-account verification still pending. General sender intake, attachments, and offboarding still set the schedule. OAuth and assessor coverage are unconfirmed for both deployments. Existing milestone · Restart setup fix
~~~~~~
