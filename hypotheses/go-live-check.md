# Hypotheses — Go-live check

## Meta
- Feature: [../knowledge/product/features/go-live-check.md](../knowledge/product/features/go-live-check.md)
- Status: active
- Created: 2026-11-28
- Last updated: 2026-11-28

## Value risk
_(none yet)_

## Usability risk
_(none yet)_

## Feasibility risk

### H-F1 — The paths still open in the go-live check work on production as they did on the preview
- **Origin:** Claude's reading of the coordinator notes, 2026-11-28 (inference)
- **Confidence:** medium
- **Evidence for:**
  - Email sign-in, founding code plus Solo trial, a $10 top-up and the contact form passed on production  [source/adhoc/2026-11-28-nogginit-coordinator-notes.md](../source/adhoc/2026-11-28-nogginit-coordinator-notes.md)
- **Evidence against:**
  - _(none yet)_
- **Open questions / caveats:** Still untried on production: Google sign-in and cancel on a second account, hello@ forwarding, MCP, connectors, export and delete. Connectors also wait on owner step 7 (Nango production).
- **Test:** Run each open path once on production.
- **Decision trigger:** Any failure becomes a bug fix, which ships on its own after review and testing.
- **Status:** active
- **Resolution:**

## Viability risk
_(none yet)_

## Other risk
_(none yet)_
