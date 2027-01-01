# QA Report: Error page for unknown routes

**Card:** [US-003](https://trello.com/c/yJRUqIOw) (bug) · **Slug:** us-003-unknown-routes · **Branch:** bugfix/us-003-unknown-routes
**Date:** 2027-01-01 · **Tests started at:** 12:07 · **Version:** 01
**Spec:** none (bug; the card is the source) · **Plan:** [PLAN.md](../../user%20stories/us-003-unknown-routes/PLAN.md)
**Development reports:** [frontend](frontend-us-003-unknown-routes-20270101-01.md); [health check](../general/health-check-202701011154.md)

## User Story summary

A user who opens an unknown address of `erebus-app` saw the default React Router error screen. The fix adds an application error page, with a link to the home page, for unknown URLs ("Page not found") and for pages that fail to render ("Something went wrong").

## Verdict

**APPROVED WITH REMARKS** - the card's repro is fixed and every test run on the branch passed; no defect was found. The remarks are coverage not measured, the render error case not automated against `vite preview`, and new tests that will need adjusting when US-002 reaches `release`.

## Test results

### Versions tested

| Repository | Branch | Commit |
| ---------- | ------ | ------ |
| erebus-app | bugfix/us-003-unknown-routes | `277e609`, plus the E2E tests committed as `0d38bb9` |
| erebus-app (comparison) | detached `origin/release` | `b96663e` |
| erebus-project | bugfix/us-003-unknown-routes | `6bf84d7` (documentation only) |
| erebus-api, erebus-engine | not tested | not touched by the PLAN; the app calls no endpoint |

The base is `release`, not `main`, by the human's decision for this card. Environment: Windows 11, Node.js 26.15.1, Cypress 16.7.0, Electron 150 headless.

### Results by suite

| Project | Suite | Total | Passed | Failed | Skipped | Duration | Status |
| ------- | ----- | ----- | ------ | ------ | ------- | -------- | ------ |
| erebus-app | Vitest (8 files) | 16 | 16 | 0 | 0 | 7.6 s | PASS |
| erebus-app | Cypress smoke, dev | 1 | 1 | 0 | 0 | 1 s | PASS |
| erebus-app | Cypress regression, dev | 9 | 9 | 0 | 0 | 5-7 s | PASS (run twice) |
| erebus-app | Cypress smoke, preview | 1 | 1 | 0 | 0 | 1 s | PASS |
| erebus-app | Cypress regression, preview (`unknownRoutes.cy.ts` only) | 7 | 7 | 0 | 0 | 1 s | PASS |
| erebus-app | Cypress contract | - | - | - | - | - | N/A: the app does not call the API |
| erebus-api, erebus-engine | - | - | - | - | - | - | NOT RUN: not touched by this increment |

`npm run lint`, `npm run build` and `tsc -p tests/cypress/tsconfig.json` passed; lint and the Cypress type check were run with the new test files.

**Comparison with the base:** the same Cypress specs against `release` (`b96663e`, temporary worktree, removed afterwards) gave smoke 1 of 1 passing and regression **0 of 9** passing: the error page elements do not exist there. The new tests therefore detect the absence of the fix.

**Coverage:** Not measured. No coverage tooling is installed in `erebus-app`.

**Stubbed endpoints:** None. `renderError.cy.ts` replaces one application module served by the dev server to inject a render error.

### Quality gates

| Gate | Target | Result | Status |
| ---- | ------ | ------ | ------ |
| E2E smoke tests passing | 100% | 1 of 1 | PASS |
| All tests passing | >= 80% | 26 of 26 (Vitest and Cypress on dev) | PASS |
| Code coverage | >= 90% | Not measured | NOT EVALUATED |

### Acceptance criteria

| Criterion | Covered by | Status |
| --------- | ---------- | ------ |
| An unknown URL shows the application error page with a "page not found" message | `src/router/index.test.tsx`; `regression/unknownRoutes.cy.ts` | PASS |
| An unexpected render error shows the same page with a "something went wrong" message | `src/router/index.test.tsx`; `regression/renderError.cy.ts` (dev) | PASS |
| The page has a link that leads back to the home page | `ErrorPage/index.spec.tsx`; both regression specs | PASS |
| The page uses the application theme and translated texts, with no raw error, status text or stack | `unknownRoutes.cy.ts` (colors, texts, no "404"), `renderError.cy.ts` (no error text). English is the only language in `release` | PASS |
| The default React Router screen no longer appears, in `vite dev` and `vite preview` | Unknown URL: automated on both. Render error: automated on dev only; on preview it rests on the manual run of the health check report | PASS |
| Unit and component tests cover both cases; lint, tests and build pass | Review and commands run | PASS |
| The PR is opened directly to `release` | `gh pr view 2`: open, base `release` | PASS |

## E2E tests written

| Use case | Type | Test | Spec file | Result |
| -------- | ---- | ---- | --------- | ------ |
| Open an unknown address | Happy path | shows the application not found page instead of the React Router screen | `tests/cypress/regression/unknownRoutes.cy.ts` | PASS |
| Open an unknown address | Edge case | not found page without echoing the address, for `/a/b`, a trailing slash, encoded markup, and accents with query and hash (4 tests) | same | PASS |
| Go back to the home page | Happy path | leads back to the home page through its link | same | PASS |
| Return with the browser history | Edge case | shows the not found page again after going back in the browser history | same | PASS |
| Open a page that fails to render | Happy path | shows the "something went wrong" page without the raw error | `tests/cypress/regression/renderError.cy.ts` | PASS (dev) |
| Recover from a failed page | Edge case | reloads the application through the home link, even when the home page failed | same | PASS (dev) |

### Supporting files

- `tests/cypress/support/pages/ErrorPage.ts` - page object of the error page
- `tests/cypress/support/pages/HomePage.ts` - existing page object, reused

### Setup and configuration changes

None. The servers ran on ports 5391, 4391 and 5392, passed through `--config baseUrl`, to avoid other sessions.

## Validation of developer tests

No `.only`, `.skip` or `.todo` found. The assertions check behavior and sit at the right level. One minor remark, not blocking, for `frontend-developer`: the render error test in `src/router/index.test.tsx` rebuilds the root route from only `Component` and `ErrorBoundary`, so a property added to that route later would not be exercised by it.

## Defects found

No defects found.

## Flaky tests

None observed. The dev Cypress run was repeated with the same result.

## Not tested and risks

- **Render error on `vite preview`:** `renderError.cy.ts` depends on the module served by the dev server. Running the whole suite against preview would fail those 2 tests; run only `unknownRoutes.cy.ts` and the smoke test there.
- **US-002 (not in `release`):** besides the items in the PLAN, the new E2E tests will need changes when the two meet: the theme colors asserted in `unknownRoutes.cy.ts`; the `HomePage` module replaced by `renderError.cy.ts` (US-002 uses `LandingPage`); and the home page assertions through the `HomePage` page object. The pt-BR texts are not tested.
- **Production host:** it must serve `index.html` for unknown paths; the host is not decided.
- **Errors outside the router** (for example in `AppProviders`) are not handled by this page; out of the card's scope.
- **Browsers:** only Electron was run in this session.
- **`main`:** the fix reaches it only with `release`.

## Commits

- `0d38bb9` - test: add the error page regression tests (US-003) (erebus-app; pushed, now part of the open PR ratto/erebus-app#2)
- The commit of this report (erebus-project)

## Version history

| Version | Date | Change |
| ------- | ---- | ------ |
| 01 | 2027-01-01 | Initial report |

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| QA of US-003: test validation, E2E tests, runs and this report | qa-engineer | claude-sonnet-5-6 | 1,145,935 | 16,440 | 25 min | 0.48 |
| **Total** | | | 1,145,935 | 16,440 | 25 min | 0.48 |

Figures come from the subagent transcript and cover the run up to just before this report was saved. The duration is the elapsed time of the transcript, including idle time.

**Pricing source:** claude-api skill price table (cached 2026-12-10): claude-sonnet-5-6 at USD 2 input, 10 output, 0.10 cache read, 2.50 cache write (5 min) and 4 (1 h) per million tokens.
