# QA Report: Vitest Coverage Report

**Card:** US-006 · **Slug:** us-006-vitest-coverage · **Branch:** chore/us-006-vitest-coverage
**Date:** 2027-01-01 · **Tests started at:** 13:07 · **Version:** 01
**Spec:** none (`Infra` card; the [card](https://trello.com/c/kvLWvMZq) is the source of intent) · **Plan:** [PLAN.md](../../user%20stories/us-006-vitest-coverage/PLAN.md)
**Development reports:** [frontend](frontend-us-006-vitest-coverage-20270101-01.md), [backend](backend-us-006-vitest-coverage-20270101-01.md)

## User Story summary

Developers of the Erebus ecosystem, human or AI, need to see which code of `erebus-app` and `erebus-api` the tests do not exercise, and to check the 90% coverage target of the system design. Both projects now have `npm run test:coverage`, which runs Vitest with the V8 provider and writes terminal, HTML and JSON summary reports, with no thresholds; the app runs it without the React Compiler.

## Verdict

**APPROVED WITH REMARKS** - all seven acceptance criteria pass and no defect was found. The remark is that coverage of the code on `release` is below 90% in both projects, which this increment only reports (human decision: report only) and did not cause.

## Test results

### Versions tested

| Repository | Branch | Commit |
| ---------- | ------ | ------ |
| erebus-app | chore/us-006-vitest-coverage | `5aec85f` |
| erebus-api | chore/us-006-vitest-coverage | `cece602` |
| erebus-project | chore/us-006-vitest-coverage | `b5836bf` (before this report) |

`erebus-engine` is not touched by the PLAN and has no source or tests: `NOT RUN`.

### Results by suite

| Project | Suite | Total | Passed | Failed | Skipped | Duration | Status |
| ------- | ----- | ----- | ------ | ------ | ------- | -------- | ------ |
| erebus-app | Vitest (`npm test`) | 6 | 6 | 0 | 0 | 3.17 s | PASS |
| erebus-app | Vitest (`npm run test:coverage`, same tests) | 6 | 6 | 0 | 0 | 3.48 s | PASS |
| erebus-app | Cypress smoke | 1 | 1 | 0 | 0 | 1 s | PASS |
| erebus-app | Cypress contract / e2e / regression | 0 | 0 | 0 | 0 | - | NOT RUN: no specs exist |
| erebus-api | Vitest (`npm test`) | 13 | 13 | 0 | 0 | 1.50 s | PASS |
| erebus-api | Vitest (`npm run test:coverage`, same tests) | 13 | 13 | 0 | 0 | 1.84 s | PASS |

`npm run lint` and `npm run build` exit 0 in both projects, run after the coverage report had been written.

**Coverage:**

| Project | Statements | Branches | Functions | Lines | Files with uncovered code |
| ------- | ---------- | -------- | --------- | ----- | ------------------------- |
| erebus-app | 85.18% (23/27) | 100% (0/0) | 90% (9/10) | 85.18% (23/27) | `src/main.tsx`, `src/router/index.ts` |
| erebus-api | 76.47% (26/34) | 81.81% (9/11) | 80% (8/10) | 76.47% (26/34) | `src/app.ts`, `src/server.ts` |

The figures match the development reports and the PLAN baseline for `release`. The app's 100% of branches is 0 of 0: the measured code has no branches. The PLAN figures for the US-002 and US-005 branches were not measured again.

**Stubbed endpoints:** None.

### Quality gates

| Gate | Target | Result | Status |
| ---- | ------ | ------ | ------ |
| E2E smoke tests passing | 100% | 1/1 | PASS |
| All tests passing | ≥ 80% | 20/20 (100%; the coverage runs repeat the same tests and are not counted) | PASS |
| Code coverage | ≥ 90% | app 85.18% lines, api 76.47% lines | FAIL (pre-existing on `release`; not a defect of this increment) |

### Acceptance criteria

Each one was checked in this session, not taken from the development reports. There are no automated tests for them.

| Criterion | Checked by | Status |
| --------- | ---------- | ------ |
| `npm run test:coverage` runs the tests and shows a V8 coverage report in both projects | Ran it in both: tests executed, output says `Coverage enabled with v8`; `@vitest/coverage-v8` 5.1.2 matches `vitest` 5.1.2 | PASS |
| Each project writes `coverage/index.html` and `coverage/coverage-summary.json`, and `coverage/` is not versioned | Deleted `coverage/` before the run and found both files after it; `git check-ignore` matches, `git ls-files coverage` is empty, `git status` is clean | PASS |
| Files that no test imports appear in the report | `src/main.tsx` and `src/server.ts` are listed at 0%; compared the summary keys with `git ls-files src`: every source file is listed (tests, `src/test/`, `.d.ts` and JSON files are left out) | PASS |
| The command does not fail because of low coverage | Exit code 0 with 85.18% and 76.47%; no `thresholds` in either config | PASS |
| App coverage is measured without the React Compiler; `dev`, `build` and `test` still use it | Transformed a component with Vite, loading each of `vite.config.ts` and `vitest.config.ts`: compiler output present in `development` and `test` modes, absent in `coverage`; the production bundle contains the compiler's `react.memo_cache_sentinel` | PASS |
| `npm test`, `npm run lint` and `npm run build` still succeed in both projects | Ran all three in both projects | PASS |
| Each README and CLAUDE.md document the command | Read the diffs of both READMEs and of `CLAUDE.md` | PASS |

## E2E tests written

None, and no contract test either. The increment is tooling only (card type `Infra`): it adds a test command and its configuration, with no use case, user-visible behavior, route, DTO or app-to-API communication for a browser test to exercise, and the PLAN asks for none. The existing Cypress smoke test was run to confirm that the Vite config change did not break startup (dev server on port 5193, stopped afterwards).

### Supporting files

None.

### Setup and configuration changes

None by QA.

## Validation of developer tests

No tests were added, which is right for a configuration-only change. No issues found.

## Defects found

No defects found.

## Flaky tests

None observed. Each suite was run once per command, and none failed.

## Not tested and risks

- The coverage run does not exercise compiled app code, by design (PLAN); `npm test` and the Cypress smoke test still do.
- The merge with the other stories in progress was not tested; `feature-review` does it. The PLAN expects a small `package.json` conflict in `erebus-api` with US-005.
- Cypress (E2E) coverage, `erebus-engine` and CI are out of scope of the card.

## Commits

- The commit that adds this report (erebus-project). No commits in `erebus-app` or `erebus-api`.

## Version history

| Version | Date | Change |
| ------- | ---- | ------ |
| 01 | 2027-01-01 | Initial report |

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Quality assurance (figures collected right before saving) | qa-engineer | claude-sonnet-5-6 | 813,591 | 11,409 | 15 min | 0.40 |
| **Total** | | | 813,591 | 11,409 | 15 min | 0.40 |

Duration runs from the first to the last entry of the agent's transcript, including waiting time.

**Pricing source:** claude-api skill price table (cached 2026-12-10), as recorded in the US-001 PLAN: claude-sonnet-5-6 at USD 2 input, 10 output, 0.10 cache read per million tokens; cache writes at 1.25x (5 min) and 2x (1 h) the input rate.
