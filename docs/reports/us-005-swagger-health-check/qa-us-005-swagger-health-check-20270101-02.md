# QA Report: Swagger documentation and Health Check

**Card:** US-005 · **Slug:** us-005-swagger-health-check · **Branch:** feature/us-005-swagger-health-check
**Date:** 2027-01-01 · **Tests started at:** 12:02 · **Version:** 02
**Spec:** [SPEC.md](../../user%20stories/us-005-swagger-health-check/SPEC.md) · **Plan:** [PLAN.md](../../user%20stories/us-005-swagger-health-check/PLAN.md)
**Development reports:** [backend 01](backend-us-005-swagger-health-check-20270101-01.md), [backend 02 (QA fix)](backend-us-005-swagger-health-check-20270101-02.md) · **Previous QA report:** [01 (rejected)](qa-us-005-swagger-health-check-20270101-01.md)

## User Story summary

A game developer who wants to integrate Erebus needs the API to publish its own interactive documentation and to tell whether it is up. The increment adds Swagger UI at `/api/docs`, the OpenAPI 3.1 description at `/api/docs/openapi.json`, and `GET /api/health`, which replaces `GET /api/hello`, plus the permanent rule that every new or changed endpoint is documented. This run checks the fix of QA-01 (commit `513fa94`) and repeats the regression checks.

## Verdict

**APPROVED WITH REMARKS** - QA-01 is fixed and no new defect was found. The remarks are two minor test gaps carried over from version 01 (G2, G3) and one observation unrelated to the increment.

## Test results

### Versions tested

| Repository | Branch | Commit |
| ---------- | ------ | ------ |
| erebus-api | feature/us-005-swagger-health-check | 513fa94 |
| erebus-project | feature/us-005-swagger-health-check | 6e1b52b |
| erebus-app (unchanged, regression only) | release | b96663e |
| erebus-engine | not present on this machine | n/a |

### Results by suite

| Project | Suite | Total | Passed | Failed | Skipped | Duration | Status |
| ------- | ----- | ----- | ------ | ------ | ------- | -------- | ------ |
| erebus-api | Vitest (run twice, same result) | 36 | 36 | 0 | 0 | 2.1 s / 4.7 s | PASS |
| erebus-app | Vitest | 6 | 6 | 0 | 0 | 11.3 s | PASS |
| erebus-app | Cypress smoke | 1 | 1 | 0 | 0 | 2 s | PASS |
| erebus-app | Cypress contract / e2e / regression | 0 | 0 | 0 | 0 | - | NOT RUN (no such specs) |
| erebus-engine | GoogleTest / CTest | - | - | - | - | - | NOT RUN (no sources) |

`npm run build` and `npm run lint` succeed in erebus-api, and `npm audit --omit=dev` finds 0 vulnerabilities. The erebus-app build and lint were not run: the project did not change.

**Coverage:** erebus-api: statements 91.22% (52/57), lines 91.22%, functions 93.75% (15/16), branches 89.47% (17/19). The only file listed with uncovered code is `server.ts`, which this increment did not change. Measured in a temporary copy of commit 513fa94 with `@vitest/coverage-v8` 5.1.2, which is not a dependency of the project. erebus-app: not measured (unchanged).

**Stubbed endpoints:** None.

### Quality gates

| Gate | Target | Result | Status |
| ---- | ------ | ------ | ------ |
| E2E smoke tests passing | 100% | 1/1 (erebus-app; it does not exercise the API) | PASS |
| All tests passing | >= 80% | 43/43 | PASS |
| Code coverage (erebus-api) | >= 90% | 91.22% statements and lines; branches 89.47% | PASS on lines; branches below, outside this increment |

## Verification of the QA-01 fix

### Attack on the built server

Requests were written to a raw socket, so no client could normalize the path. A `200` counted as correct only if its body was byte for byte one of the page files, the page, its init script, the OpenAPI document or the Health Check.

- Every file of `swagger-ui-dist` 5.36.0, combined with 26 prefixes (doubled slashes, dot segments, encoded slash and backslash, other casing of the mount, absolute-form targets) and many spellings of the name (percent and double encoding, casing, trailing dot, space or null byte, 8.3 short name, `::$DATA`, query and fragment).
- 37,450 requests: 150 answered `200`, 2,992 `301`, 34,308 `404`. **No unexpected body or status.** Every redirect path was `/api/docs/`.
- Positive control: the same script against the pre-fix router (594b95f) reports 13,956 unexpected responses, so it does detect the leak.

| Check | Result |
| ----- | ------ |
| `index.html` in the three spellings of QA-01 and the plain one, over HTTP and in the browser | 404, no request to `petstore.swagger.io` or the validator |
| `oauth2-redirect.html`, `swagger-initializer.js`, `package.json`, traversal attempts, malformed encoding | 404 |
| `POST`, `PUT`, `DELETE`, `PATCH`, `TRACE` on the documentation and the Health Check | 404 |
| `HEAD` on the page, a style sheet, the document and the Health Check | 200 |
| Range request on `swagger-ui.css` | 206 |

### The page still works

Headless Microsoft Edge, started by this session with its own profile and a port assigned by the system, against `npm start` and `npm run dev` of a temporary copy of commit 513fa94. Both behaved the same.

| Check | Result |
| ----- | ------ |
| `/api/docs` | Redirects to `/api/docs/`, title "Erebus API", styled, version 0.1.0, one operation `GET /health Health Check` |
| "Try it out" | 200 with the exact message |
| `/api/docs/?url=https://example.com/x.json` | Ignored; our document is shown |
| Requests made by the page | Only to the API, besides `*.kaspersky-labs.com` (antivirus of this machine) |
| Failed responses and console errors | None |
| 200 sequential calls to `/api/health`, local | p95 5.4 ms (`start`) and 4.3 ms (`dev`); HLD target: 150 ms |

### The new tests guard the fix

Against the pre-fix router, the 7 tests of the sample page fail. Each of these mutations was also caught: allowlist disabled, each of its 7 entries removed, `index.html` added to it, and documentation not mounted in `app.ts` (gap G1 of version 01, now closed).

## Acceptance criteria

| Criterion | Covered by | Status |
| --------- | ---------- | ------ |
| Documentation page opens without login | `DocsRoutes.spec.ts`, `AppRoutes.spec.ts`; browser | PASS |
| Lists the Health Check with purpose, status and body, and no hello endpoint | `openapi.test.ts`; browser | PASS |
| Calling it from the page returns 200 and the message | Browser, "Try it out" | PASS (manual check only) |
| `GET /api/health` answers 200 with the exact JSON message | `HealthService.test.ts`, `HealthControllerService.spec.ts`; HTTP | PASS |
| `GET /api/hello` answers 404 | `AppRoutes.spec.ts`; HTTP | PASS |
| API description can be downloaded | `DocsRoutes.spec.ts`; HTTP | PASS |
| Documentation available from the build | HTTP and browser on `npm start` | PASS |
| Project documentation states the rule | Reviewed in version 01; these files did not change since | PASS |
| Shows version 0.1.0; opens without the trailing slash | `openapi.test.ts`, `DocsRoutes.spec.ts`; browser | PASS |
| A test fails for an undocumented route or a documented route that does not exist | `OpenApiCoverage.spec.ts`, unchanged since version 01 | PASS for routes that follow the convention (see gap G2) |
| `CLAUDE.md`, the API HLD and the README describe the Health Check and the documentation | Reviewed in version 01; these files did not change since | PASS |
| No hello world code or test remains | `git grep -i hello`: only the test asserting that `/api/hello` is 404 | PASS |
| `npm run build`, `lint` and `test` succeed | Run in this session | PASS |

## E2E tests written

None, and no contract test applies, as in version 01: E2E and contract tests live only in erebus-app, which does not change and does not call erebus-api, and the PLAN declares them not applicable.

### Supporting files

None. The attack, browser and server scripts were temporary and are not committed.

### Setup and configuration changes

None in any repository.

## Validation of developer tests

The new assertions are behavioural, with no `.only` or `.skip`, and sit at the integration level. Remaining minor gaps, both listed as follow-ups in the development report 02:

| ID | Gap | Suggestion (`backend-developer`) |
| -- | --- | -------------------------------- |
| G2 | `OpenApiCoverage.spec.ts` does not see a route declared directly in `app.ts` or a router mounted with a path | Keep the convention under review, or make the test reject both |
| G3 | No test builds the application with the real container | Optional: one test calling `/api/health` on `createApp(createContainer())` |

## Defects found

No new defect.

| ID | Severity | Origin | Description | Status |
| -- | -------- | ------ | ----------- | ------ |
| QA-01 | Low | This increment | The sample page of `swagger-ui-dist` was served through other spellings of `/api/docs/index.html` | **Fixed** in 513fa94, verified above |

## Flaky tests

None observed.

## Not tested and risks

| Item | Reason and risk |
| ---- | --------------- |
| Browsers other than Edge, phone viewports | Not in the acceptance criteria; Swagger UI is third-party |
| HTTPS, reverse proxy, path prefix | No deployment environment exists |
| Linux and macOS | Not available. The allowlist compares exact names, so case sensitivity of the file system cannot widen it |
| Upgrades of `swagger-ui-express` or `swagger-ui-dist` | A new file needed by the page would answer 404. The tests request the known assets only, so check the page in a browser after an upgrade |
| Source maps | `swagger-ui.css` refers to `swagger-ui.css.map`, now 404. Only visible with the browser developer tools open |
| erebus-engine | No sources |

Observation unrelated to the increment, which does not affect the verdict: **`package-lock.json` of erebus-api is git-ignored**, so `npm ci` fails on a fresh checkout and installs are not reproducible. Still no record on the Erebus board (archived cards included) or in the GitHub issues. Suggested: a card in **Backlog** (`erebus-api`; `Bug`, or `Chore` if the human sees it as a choice to revisit).

## Commits

No commits in the code repositories. This report is committed in erebus-project on the story branch.

## Version history

| Version | Date | Change |
| ------- | ---- | ------ |
| 01 | 2027-01-01 | Initial report: rejected (QA-01) |
| 02 | 2027-01-01 | New run on the fix 513fa94: QA-01 fixed, verdict APPROVED WITH REMARKS |

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Test validation, suites, black-box checks and report (version 01) | qa-engineer | claude-sonnet-5-6 | 1,897,830 | 23,758 | 6.8 min | 0.74 |
| Verification of the fix, regression and report (version 02) | qa-engineer | claude-sonnet-5-6 | 1,232,651 | 21,903 | 7.8 min | 0.57 |
| **Total** | | | 3,130,481 | 45,661 | 14.6 min | 1.31 |

**Pricing source:** https://platform.claude.com/docs/en/about-claude/pricing (rates read 2027-01-01, as recorded for US-002). USD per million tokens, as input / 5 min cache write / 1 h cache write / cache read / output: claude-sonnet-5-6 2 / 2.50 / 4 / 0.10 / 10. Figures come from the subagent transcript, up to the moment the report was saved.
