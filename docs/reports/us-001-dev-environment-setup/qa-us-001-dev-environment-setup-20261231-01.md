# QA Report: Development Environment Setup

**Card:** US-001 · **Slug:** us-001-dev-environment-setup · **Branch:** chore/us-001-dev-environment-setup
**Date:** 2026-12-31 · **Tests started at:** 19:08 · **Version:** 01
**Spec:** [SPEC.md](../../user%20stories/us-001-dev-environment-setup/SPEC.md) · **Plan:** [PLAN.md](../../user%20stories/us-001-dev-environment-setup/PLAN.md)
**Development reports:** [frontend](frontend-us-001-dev-environment-setup-20261231-01.md), [backend](backend-us-001-dev-environment-setup-20261231-01.md)

## User Story summary

A developer of the Erebus ecosystem (human or AI agent) needs `erebus-app` and `erebus-api` installed, configured and documented, so that the next stories start on feature code. The increment delivers the HLD stack in both projects, the MVVM and MVC + Clean Architecture skeletons, two independent hello worlds, example tests and a README for each project.

## Verdict

**APPROVED WITH REMARKS** - every acceptance criterion passed on fresh clones of the pushed branches, and no defect was found. The remarks are minor test gaps and risks.

## Test results

### Versions tested

| Repository | Branch | Commit |
| ---------- | ------ | ------ |
| erebus-app | chore/us-001-dev-environment-setup | `089a73d`, plus the smoke test committed as `3c655e0` |
| erebus-api | chore/us-001-dev-environment-setup | `7f76e21` |
| erebus-project | chore/us-001-dev-environment-setup | `234a9f0` (documentation only) |
| erebus-engine | not tested | not touched by the PLAN |

Environment: Windows 11, Node.js 26.15.1, npm 11.21.3. The suites ran in new `git clone`s of the pushed branches, with an empty npm cache and an empty Cypress binary cache.

### Results by suite

| Project | Suite | Total | Passed | Failed | Skipped | Duration | Status |
| ------- | ----- | ----- | ------ | ------ | ------- | -------- | ------ |
| erebus-app | Vitest | 6 | 6 | 0 | 0 | 10.5 s | PASS |
| erebus-app | Cypress smoke (Electron 150; also Chrome 159) | 1 | 1 | 0 | 0 | 1 s | PASS |
| erebus-app | Cypress contract | - | - | - | - | - | N/A: the app does not call the API |
| erebus-api | Vitest | 13 | 13 | 0 | 0 | 3.5 s | PASS |
| erebus-engine | GoogleTest | - | - | - | - | - | NOT RUN: not part of this increment, no source |

`npm run lint` and `npm run build` passed in both projects. The app lint and build were run again with the new Cypress files, and `tsc -p tests/cypress/tsconfig.json` passed.

**Coverage:** Not measured. The coverage tooling is out of this chore by human decision (PLAN, Decisions).

**Stubbed endpoints:** None.

### Quality gates

| Gate | Target | Result | Status |
| ---- | ------ | ------ | ------ |
| E2E smoke tests passing | 100% | 1 of 1 | PASS |
| All tests passing | >= 80% | 20 of 20 (100%) | PASS |
| Code coverage | >= 90% | Not measured | NOT EVALUATED |

### Acceptance criteria

| Criterion | Covered by | Status |
| --------- | ---------- | ------ |
| Fresh clone, following only the README, `npm install` finishes without errors in both projects | Manual: `git clone`, `npm install` (app 480 packages, API 202, 0 vulnerabilities); app `npx cypress verify` | PASS |
| `npm run dev` starts the app and the hello world page opens in the browser | Cypress smoke against the dev server of the fresh clone | PASS |
| `npm run dev` starts the API and `GET http://localhost:3000/api/hello` answers | Manual: 200 `{"message":"Hello, Erebus"}` | PASS |
| `npm run build` succeeds in both projects | Command run | PASS |
| `npm run lint` succeeds in both projects | Command run | PASS |
| `npm test` runs and passes an example test in both projects | Vitest | PASS |
| The example Cypress smoke test passes against the running app | `tests/cypress/smoke/startup.cy.ts` | PASS |
| The libraries of each HLD are listed in `package.json` | Review against both HLDs and `npm ls --depth=0`. The engine native adapter is out of scope | PASS |
| `erebus-api/package.json` declares `GPL-2.0-only` | Review | PASS |
| App folders follow MVVM; API folders follow MVC + Clean Architecture | Review against ADR-007 and ADR-006 | PASS |
| Each README states the setup steps and the Node.js version | Review, and followed on the fresh clones | PASS |

## E2E tests written

One smoke test, as the PLAN asks. The SPEC defines no use cases beyond the app starting, and the page has no input, request or empty state, so no edge case needs the browser.

| Use case | Type | Test | Spec file | Result |
| -------- | ---- | ---- | --------- | ------ |
| Start the app and open the hello world page | Happy path | shows the greeting on the home page | `tests/cypress/smoke/startup.cy.ts` | PASS |

The test was checked for false positives: with the greeting changed in `en.json` (in a scratch clone) it failed, and it passed again after the file was restored.

### Supporting files

- `tests/cypress/support/pages/HomePage.ts` - page object of the home page

### Setup and configuration changes

None. The developers had already configured Cypress.

## Validation of developer tests

No `.only`, `.skip` or `.todo` found. The assertions check behavior. Gaps, none blocking:

| Gap | Level | Owner |
| --- | ----- | ----- |
| `createApp` (`src/app.ts`) has no test. The route integration test builds its own Express app, so changing the `/api` prefix in `app.ts` to `/wrong` still gave 13 of 13 passing | API integration | backend-developer |
| The container test mocks `Container`, so no test resolves the real dependency graph. It does detect a removed binding | API integration | backend-developer |
| `createDatabase` is only tested with Knex mocked; loading `better-sqlite3` is a manual check | API integration | backend-developer, with the first repository |
| `createAppRouter` and `main.tsx` have no Vitest test; the smoke test now covers them | App | none needed now |

## Claims of the development reports

Reproduced:

- Frontend: 5 test files and 6 tests; lint and build pass; `cypress` `allowScripts` warning; `npx cypress verify`; greeting with no console errors on `/`, also with a query string and hash and after a reload; no page scroll; unknown route shows the React Router 404 page and logs an error.
- Backend: 7 test files and 13 tests; build and lint pass; restart after touching a file in `src/`; `better-sqlite3` loads; trailing slash, upper-case path, extra query and `HEAD` give 200; unknown route, malformed encoding and `POST`/`PUT`/`DELETE` with invalid JSON give 404; 20,000-character query gives 431; 20 concurrent requests answered and the server kept running after an aborted one; `EADDRINUSE` on a busy port; `PORT=abc` gives a clear error; `PORT=3999` from `.env` is used.

The backend report had only installed from a copy of the files; the install from a `git clone` also passes. The frontend report had not tested the Cypress binary download; with an empty Cypress cache, `npm install` downloaded it and it verified.

Differences:

- Backend: `npm install` printed no `allowScripts` warning for `better-sqlite3`; only the app warned, for `cypress`.

Not repeated: five consecutive reloads (one was done), the 5,000-character path in the browser, `npm run e2e` without the dev server.

## Defects found

No defects found.

## Flaky tests

None observed. Each suite ran once on the fresh clones; the smoke test passed in three runs (Electron, Chrome and after the false-positive check).

## Not tested and risks

- **npm 12:** `npm@12 install` of the API, on a second copy that reused the npm cache, finished and `better-sqlite3` loaded. The app was not installed with npm 12; if it blocks the `cypress` install script, the README step `npx cypress install` should cover it.
- **Electron deprecation:** `npm run e2e` uses Electron, which Cypress 16.7 marks as deprecated. The test also passes with `--browser chrome`.
- **Other platforms:** only Windows was tested.
- **Other modes:** `e2e:open` and `test:watch` were not run. `preview` was only checked for a 200 response.
- **Versions:** `package-lock.json` is not versioned (accepted in the SPEC), so a later install may resolve other versions than the ones tested.
- **Documentation:** `CLAUDE.md` still calls `docs/user stories/` "currently empty", which this story makes outdated.

## Commits

- `3c655e0` - test: add the startup smoke test and its page object (US-001) (erebus-app)
- This report is committed in erebus-project on the same branch.

## Version history

| Version | Date | Change |
| ------- | ---- | ------ |
| 01 | 2026-12-31 | Initial report |

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Test validation, smoke test, clean installs and report | qa-engineer | claude-sonnet-5-6 | 2,116,316 | 20,527 | 8 min | 0.74 |
| **Total** | | | 2,116,316 | 20,527 | 8 min | 0.74 |

**Pricing source:** rates given by the orchestrating session for claude-sonnet-5-6: USD 2 input, 10 output, 0.10 cache read per million tokens; cache writes at 1.25x (5 min) and 2x (1 h) the input rate. Figures come from this agent's transcript, up to the moment the report was saved. Duration runs from the task prompt to that moment.
