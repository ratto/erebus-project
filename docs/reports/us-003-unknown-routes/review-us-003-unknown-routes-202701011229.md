# Feature Review - us-003-unknown-routes

**Verdict:** APPROVED (erebus-app coverage not measured; Cypress run on `vite dev` only in this review)
**Date:** 2027-01-01 12:29
**User Story:** [US-003 - [Bug] Unknown routes show the default React Router error page](https://trello.com/c/yJRUqIOw)
**PLAN:** `docs/user stories/us-003-unknown-routes/PLAN.md`

## Summary

US-003 replaces the default React Router screen with an application error page for unknown URLs and render errors. The story branches of `erebus-project` and `erebus-app` were merged into review branches without conflicts, and every check passed on the merged result. The review was requested by the human: `feature-review` is not part of the bug cycle.

## Context read

- **ADRs:** ADR-007
- **Reports:** `frontend-us-003-unknown-routes-20270101-01.md`, `qa-us-003-unknown-routes-20270101-01.md` (APPROVED WITH REMARKS, app tip `0d38bb9`), and `docs/reports/general/health-check-202701011154.md`

## Branches and merge order

| # | Repository | Branch | Commit | Found in | Result |
|---|---|---|---|---|---|
| 1 | erebus-project | bugfix/us-003-unknown-routes | `584e5c6` | PLAN, name, worktree | Merged |
| 2 | erebus-app | bugfix/us-003-unknown-routes | `0d38bb9` | PLAN, reports, name, worktree | Merged |

**Base:** erebus-project: `origin/stage` @ `30f8e13`; erebus-app: `origin/release` @ `b96663e` (not `develop`: this fix targets `release`, by the human's decision)
**Review branch:** `review/us-003-unknown-routes-202701011229` - pushed in erebus-project and erebus-app
**Order rationale:** documentation first, then the only code project
**Left out:** `feature/us-002-landing-page` (another story, not in `release`) and `docs/qa-in-bug-cycle` (process change, not part of US-003)

## Checks on the merged result

| Repository | Conflict markers | Build | Lint | Tests | Notes |
|---|---|---|---|---|---|
| erebus-project | PASS | NOT RUN | NOT RUN | NOT RUN | Documentation only |
| erebus-app | PASS | PASS | PASS | Vitest 16/16; Cypress 10/10 | Cypress type check passed |

**Files changed by more than one branch:** None

## Human verification

- **Trello card:** https://trello.com/c/yJRUqIOw - moved to Done
- **Checklist:** created - Human Verification

| # | Check | Expected result |
|---|---|---|
| 1 | Check out the review branch in erebus-app, `npm install`, `npm run dev` | Home page with "Hello, Erebus" |
| 2 | Open `/does-not-exist` | "Page not found", no scrollbar, no console warning |
| 3 | Open `/a/b?x=1#y` | Same page, address not echoed |
| 4 | Use the home link, then browser back | Home page, then "Page not found" |
| 5 | Make `HomePage` throw, open `/`, then undo | "Something went wrong" without the error text; the home link recovers |
| 6 | `npm run build`, `npm run preview`, open `/does-not-exist` | "Page not found" |
| 7 | Narrow the window | Texts wrap and stay centered |
| 8 | Read the US-002 risk in the PLAN and QA report before the second merge | Adjustments applied, including the E2E tests |

## Not verified

- Code coverage: no coverage tooling is installed.
- Cypress against `vite preview` in this review; the QA run covered it for all but the render error case.
- The merge with US-002.
- Browsers other than those of the earlier runs (Chrome, Electron).

## Next steps

- PR from the review branch to `stage` in erebus-project, pending confirmation. In erebus-app, ratto/erebus-app#2 already targets `release` with the same content.

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Review merges, checks and card, up to the writing of this report | feature-review | claude-sonnet-5-6 | 855,935 | 4,569 | 2 min | 0.19 |
| **Total** | | | 855,935 | 4,569 | 2 min | 0.19 |

**Pricing source:** claude-api skill price table (cached 2026-12-10): claude-sonnet-5-6 at USD 2 input, 10 output, 0.10 cache read, 2.50 cache write (5 min) and 4 (1 h) per million tokens.
