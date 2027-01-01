# QA Report: Swagger documentation and Health Check

**Card:** US-005 · **Slug:** us-005-swagger-health-check · **Branch:** feature/us-005-swagger-health-check
**Date:** 2027-01-01 · **Tests started at:** 11:53 · **Version:** 01
**Spec:** [SPEC.md](../../user%20stories/us-005-swagger-health-check/SPEC.md) · **Plan:** [PLAN.md](../../user%20stories/us-005-swagger-health-check/PLAN.md)
**Development reports:** [backend](backend-us-005-swagger-health-check-20270101-01.md) · **Verify report:** [health-check-202701011149.md](../general/health-check-202701011149.md)

## User Story summary

A game developer who wants to integrate Erebus needs the API to publish its own interactive documentation and to tell whether it is up. The increment adds Swagger UI at `/api/docs`, the OpenAPI 3.1 description at `/api/docs/openapi.json`, and `GET /api/health`, which replaces `GET /api/hello`, plus the permanent rule that every new or changed endpoint is documented.

## Verdict

**REJECTED** - every acceptance criterion passed and all suites are green, but the increment has one defect of its own (QA-01, Low): the third-party sample page that the developer meant to block is still served through other spellings of `/api/docs/index.html`. `CLAUDE.md` rejects an increment for any defect it causes, whatever the severity. The fix is small and local to `src/routes/docs.routes.ts`.

## Test results

### Versions tested

| Repository | Branch | Commit |
| ---------- | ------ | ------ |
| erebus-api | feature/us-005-swagger-health-check | 594b95f |
| erebus-project | feature/us-005-swagger-health-check | e4a03e2 |
| erebus-app (unchanged, regression only) | release | b96663e |
| erebus-engine | not present on this machine | n/a |

### Results by suite

| Project | Suite | Total | Passed | Failed | Skipped | Duration | Status |
| ------- | ----- | ----- | ------ | ------ | ------- | -------- | ------ |
| erebus-api | Vitest (run twice, same result) | 24 | 24 | 0 | 0 | 2.2 s | PASS |
| erebus-app | Vitest | 6 | 6 | 0 | 0 | 25.6 s | PASS |
| erebus-app | Cypress smoke | 1 | 1 | 0 | 0 | 1 s | PASS |
| erebus-app | Cypress contract / e2e / regression | 0 | 0 | 0 | 0 | - | NOT RUN (no such specs) |
| erebus-engine | GoogleTest / CTest | - | - | - | - | - | NOT RUN (no sources) |

`npm run build` and `npm run lint` succeed in erebus-api. The erebus-app build and lint were not run: the project did not change.

**Coverage:** erebus-api: statements 90.74% (49/54), lines 90.74%, functions 93.75% (15/16), branches 88.23% (15/17). The only file listed with uncovered code is `server.ts`, which this increment did not change. The coverage tool is not a dependency of the project, so it was installed (`@vitest/coverage-v8` 5.1.2) in a temporary copy of commit 594b95f. erebus-app: not measured (unchanged).

**Stubbed endpoints:** None.

### Quality gates

| Gate | Target | Result | Status |
| ---- | ------ | ------ | ------ |
| E2E smoke tests passing | 100% | 1/1 (erebus-app; it does not exercise the API) | PASS |
| All tests passing | >= 80% | 31/31 | PASS |
| Code coverage (erebus-api) | >= 90% | 90.74% statements and lines; branches 88.23% | PASS on lines; branches below, outside this increment |

### Acceptance criteria

The black-box checks ran against `npm start` (port 3000, after `npm run build`) and `npm run dev` (port 4519), with headless Microsoft Edge for the page. Both behaved the same.

| Criterion | Covered by | Status |
| --------- | ---------- | ------ |
| Documentation page opens without login | `DocsRoutes.spec.ts`; browser | PASS (see QA-01 and gap G1) |
| Lists the Health Check with purpose, status and body, and no hello endpoint | `openapi.test.ts`; browser: one operation, `GET /health Health Check` | PASS |
| Calling it from the page returns 200 and the message | Browser, "Try it out" | PASS (manual check only) |
| `GET /api/health` answers 200 with the exact JSON message | `HealthService.test.ts`, `HealthControllerService.spec.ts`; HTTP | PASS |
| `GET /api/hello` answers 404 | `AppRoutes.spec.ts`; HTTP | PASS |
| API description can be downloaded | `DocsRoutes.spec.ts`; HTTP, 200 JSON | PASS |
| Documentation available from the build | HTTP and browser on `npm start` | PASS |
| Project documentation states the rule | `CLAUDE.md`, API HLD (`.md` and `.json`), README | PASS |
| Shows version 0.1.0; opens without the trailing slash | `openapi.test.ts`, `DocsRoutes.spec.ts`; browser | PASS |
| A test fails for an undocumented route or a documented route that does not exist | `OpenApiCoverage.spec.ts`; both mutations were caught | PASS for routes that follow the convention (see gap G2) |
| `CLAUDE.md` and the API HLD describe the Health Check and the documentation | Review of the diff | PASS |
| README shows the Health Check and where to find the documentation | Review of the diff | PASS |
| No hello world code or test remains | `git grep -i hello`: only the test asserting that `/api/hello` is 404 | PASS |
| `npm run build`, `lint` and `test` succeed | Run in this session | PASS |

### Other checks

| Check | Result |
| ----- | ------ |
| `HEAD /api/health` | 200 |
| `POST /api/health` | 404 |
| `/api/docs/?url=https://example.com/x.json` | Ignored; our document is shown |
| Requests made by the documentation page | Only to the API, besides `*.kaspersky-labs.com` (antivirus of this machine) |
| Browser console errors | None |
| 200 sequential calls to `/api/health`, local | p95 1.3 ms (HLD target: 150 ms) |
| `npm audit --omit=dev` | 0 vulnerabilities |
| Base branch `origin/release` (96bbaeb) | 13/13 tests and build pass; `/api/hello` 200, `/api/health` and `/api/docs/` 404 |

## E2E tests written

None, and no contract test applies:

- E2E and contract tests live only in erebus-app (Cypress).
- erebus-app does not change in this increment and makes no request to erebus-api: it only has an Axios client factory with no caller. No type or URL crosses the boundary.
- The PLAN declares E2E and contract tests not applicable. The API behaviour is covered by integration tests and by the black-box checks above.

The "Try it out" journey therefore has no automated test. It depends on Swagger UI itself, and was verified by hand in the browser.

### Supporting files

None.

### Setup and configuration changes

None in any repository.

## Validation of developer tests

Assertions are behavioural, and there is no `.only` or `.skip`. Nine temporary mutations were applied to a copy of the code; six were caught (reworded message, undocumented route, documented route missing, removed `index.html` redirect, validator left enabled, Health Check router mounted under a prefix). The three that survived are the gaps below, for `backend-developer`. None shows wrong behaviour in the current code.

| ID | Gap | Evidence | Suggestion |
| -- | --- | -------- | ---------- |
| G1 | No test checks that the application mounts the documentation | With `app.use('/api/docs', ...)` removed from `app.ts`, 24/24 tests pass | Assert `GET /api/docs/openapi.json` on `createApp` |
| G2 | `OpenApiCoverage.spec.ts` only sees routes that follow the convention | 24/24 pass with an undocumented `app.get('/api/ghost')` in `app.ts`, and with a child router mounted under `/v2` whose `GET /health` matches the documented path | Keep the convention under review, or have the test reject routers mounted with a path and routes declared in `app.ts` |
| G3 | No test builds the application with the real container | `AppRoutes.spec.ts` stubs the controller; `index.test.ts` mocks `Container` | Optional: one test calling `/api/health` on `createApp(createContainer())`; the PLAN keeps integration tests to two components |

## Defects found

| ID | Severity | Origin | Description | Steps to reproduce | Expected | Actual | Failing test | Record |
| -- | -------- | ------ | ----------- | ------------------ | -------- | ------ | ------------ | ------ |
| QA-01 | Low | This increment | The sample page of `swagger-ui-dist` is still served; the redirect only covers the plain spelling of `index.html` | `npm run build`, `npm start`, open `http://localhost:3000/api/docs/%69ndex.html` (also `/api/docs/index%2Ehtml` and `/api/docs//index.html`) | The Erebus documentation, a redirect to it, or 404 | "Swagger Petstore" page; the browser requests `petstore.swagger.io/v2/swagger.json` and `validator.swagger.io` | None: E2E tests do not apply, and unit and integration tests belong to the developers | n/a (goes back to the developers) |

QA-01 needs a hand-written URL: no link or redirect of the API leads there, and no data is exposed. The base branch answers 404 for these URLs. A possible fix, not tested here, is to keep the static handler from serving `index.html` at all instead of matching one route spelling, with a regression test for the three URLs above.

## Flaky tests

None observed.

## Not tested and risks

| Item | Reason and risk |
| ---- | --------------- |
| Browsers other than Edge, phone viewports | Not in the acceptance criteria; Swagger UI is third-party |
| HTTPS, reverse proxy, path prefix | No deployment environment exists; a prefix would affect `servers: [{ url: '/api' }]` |
| Linux and macOS | Not available; path case sensitivity differs |
| Load and concurrency | Not repeated: the verify report covers 30 concurrent requests |
| erebus-engine | No sources |

Observations outside this increment, which do not affect the verdict:

- **`package-lock.json` of erebus-api is git-ignored** (`.gitignore` line 6, present before this increment), so `npm ci` fails on a fresh checkout and installs are not reproducible. No record was found on the Erebus board (archived cards included) or in the GitHub issues. Suggested: a card in **Backlog** (`erebus-api`; `Bug`, or `Chore` if the human sees it as a choice to revisit).
- **`npm run build` does not clean `dist/`**, so the worktree still has compiled `Hello*.js` files from before. Nothing loads them, and a fresh checkout does not produce them.

## Commits

No commits in the code repositories. This report is committed in erebus-project on the story branch.

## Version history

| Version | Date | Change |
| ------- | ---- | ------ |
| 01 | 2027-01-01 | Initial report |

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Test validation, suites, black-box checks and report | qa-engineer | claude-sonnet-5-6 | 1,897,830 | 23,758 | 6.8 min | 0.74 |
| **Total** | | | 1,897,830 | 23,758 | 6.8 min | 0.74 |

**Pricing source:** https://platform.claude.com/docs/en/about-claude/pricing (rates read 2027-01-01, as recorded for US-002). USD per million tokens, as input / 5 min cache write / 1 h cache write / cache read / output: claude-sonnet-5-6 2 / 2.50 / 4 / 0.10 / 10. Figures come from the subagent transcript, up to the moment the report was saved.
