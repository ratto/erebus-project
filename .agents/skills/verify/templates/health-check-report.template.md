# Health Check Report: [Change name]

**Started:** [YYYY-MM-dd HH:mm] · **Finished:** [HH:mm]
**Environment:** [development / test] - [OS, Node and compiler versions, browser]
**Report branch:** [branch]

## Verdict

**[PASSED / FAILED / BLOCKED]** - [one or two sentences. BLOCKED means the environment did not come up.]

## Change verified

[What changed, in one paragraph.]

| Repository | Branch | Commit | Uncommitted changes |
| ---------- | ------ | ------ | ------------------- |
| [erebus-app] | | | [yes / no] |

## Environment

| Component | Command | Port | Origin | Stopped? |
| --------- | ------- | ---- | ------ | -------- |
| [app / api / database / ...] | `[command]` | | [Started by me / Already running] | [Confirmed stopped / Left running] |

**Setup:** [dependencies installed, migrations and seed data applied, or "Not applicable".]

**Startup errors:** [the error as it appeared, or "None."]

## What I ran and what I saw

| # | Category | Action (command, request or UI steps) | Expected | Observed | Result |
| - | -------- | ------------------------------------- | -------- | -------- | ------ |
| 1 | [Intended use / Empty / Unexpected / Huge / Twice / Cancel / Regression] | | | | [PASS / FAIL] |

**Console and server logs:** [errors and warnings observed, or "Clean."]

**Setup problems fixed and rerun:** [problem and root cause, or "None."]

## Bugs found

| ID | Severity | Project(s) | Summary | Record | Status of record |
| -- | -------- | ---------- | ------- | ------ | ---------------- |
| [BUG-01] | | | | [Trello card / GitHub issue link] | [Already existed / Created in Backlog] |

[Write "No bugs found." if not applicable.]

### [BUG-01] [Title]

**Repro steps:**

1. [step]

**Expected:** [result]
**Actual:** [result]
**Evidence:** [error, log or response]

**Searched:** [Trello board and repositories searched, terms used, and any that could not be searched.]

## Not tested

| Item | Reason |
| ---- | ------ |

[Include attack categories that did not apply and projects that could not run. Write "Everything in scope was tested." only if true.]

## Token usage

[One row per agent or skill run, following "Token usage" in `CLAUDE.md`. Use measured figures only; write "Not available" otherwise.]

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| [what was done] | [name] | [model ID] | | | | |
| **Total** | | | | | | |

**Pricing source:** [where the rates came from, or "Not available"]
