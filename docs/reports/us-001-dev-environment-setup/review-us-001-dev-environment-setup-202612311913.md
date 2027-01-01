# Feature Review - us-001-dev-environment-setup

**Verdict:** APPROVED
**Date:** 2026-12-31 19:13
**User Story:** [US-001 - Development Environment Setup](https://trello.com/c/MI1BIwb4)
**PLAN:** `docs/user stories/us-001-dev-environment-setup/PLAN.md`

## Summary

The chore installs, configures and documents the development environment of `erebus-app` and `erebus-api`, with an architecture skeleton and a hello world in each. The story branch of the three repositories merged into its base without conflicts. On the merged result, both projects passed install, build, lint and tests, and the app passed the Cypress smoke test.

## Context read

- **ADRs:** ADR-003, ADR-006, ADR-007
- **Reports:** `backend-us-001-dev-environment-setup-20261231-01.md`, `frontend-us-001-dev-environment-setup-20261231-01.md`, `qa-us-001-dev-environment-setup-20261231-01.md`

**QA gate:** met. The latest QA report is APPROVED WITH REMARKS. It tested app `089a73d` and API `7f76e21`; the only later commit, app `3c655e0`, adds the QA smoke test and page object.

## Branches and merge order

| # | Repository | Branch | Commit | Found in | Result |
|---|---|---|---|---|---|
| 1 | erebus-project | chore/us-001-dev-environment-setup | `b09b9ce` | PLAN, card, name, worktree | Merged |
| 2 | erebus-api | chore/us-001-dev-environment-setup | `7f76e21` | PLAN, reports, name, worktree | Merged |
| 3 | erebus-app | chore/us-001-dev-environment-setup | `3c655e0` | PLAN, reports, name, worktree | Merged |

**Base:**

- erebus-project: `origin/stage` @ `7b87a22`
- erebus-api: `origin/release` @ `999d7f9`
- erebus-app: `origin/release` @ `365675b`

The sub-projects were reviewed against `release`, not `develop`: a chore PR goes to `release` (`CLAUDE.md`, branch lifecycle; PLAN). At review time `develop` and `release` point to the same commit in both repositories, so the result also holds for `develop`.

**Review branch:** `review/us-001-dev-environment-setup-202612311913`, pushed in the three repositories.
**Order rationale:** one branch per repository; repositories in the order documentation, API, app. The app and API share no contract.
**Left out:** none. `erebus-engine` is not part of the story.

## Checks on the merged result

| Repository | Conflict markers | Build | Lint | Tests | Notes |
|---|---|---|---|---|---|
| erebus-project | PASS | NOT RUN | NOT RUN | NOT RUN | Documentation only; there is nothing to build or test |
| erebus-api | PASS | PASS | PASS | 13/13 | `npm install` (the lock file is not versioned, so `npm ci` cannot run) |
| erebus-app | PASS | PASS | PASS | 6/6, Cypress smoke 1/1 | `npm install` warns that the `cypress` install script is not in `allowScripts` |

**Files changed by more than one branch:** none (one branch per repository).

## Human verification

- **Trello card:** [US-001](https://trello.com/c/MI1BIwb4) - moved to Done
- **Checklist:** created - Human Verification

| # | Check | Expected result |
|---|---|---|
| 1 | In erebus-app and erebus-api, run `git fetch`, `git switch review/us-001-dev-environment-setup-202612311913` and, with Node.js 26, `npm install` | Both installs finish without errors (the app warns about the cypress install script) |
| 2 | In erebus-app, run `npm run dev` and open http://localhost:5173 | The page shows "Hello, Erebus", with no console errors and no scrollbar |
| 3 | In erebus-api, run `npm run dev` and open http://localhost:3000/api/hello | The answer is `{"message":"Hello, Erebus"}` |
| 4 | Run `npm run build` in both projects | Both succeed |
| 5 | Run `npm run lint` in both projects | Both succeed |
| 6 | Run `npm test` in both projects | All pass: 6 tests in the app, 13 in the API |
| 7 | With the app dev server running, run `npm run e2e` in erebus-app (run `npx cypress install` first if the binary is missing) | The startup smoke test passes |
| 8 | In erebus-api, run `node -e "require('better-sqlite3')(':memory:')"` | It ends without any error (the tests mock the database) |
| 9 | Compare each `package.json` with its HLD | The libraries are listed (`react-router` 8 in the app; Oxlint instead of ESLint in the API) |
| 10 | Open `erebus-api/package.json` | The license is `GPL-2.0-only` |
| 11 | Browse `src/` in both projects | The app follows MVVM; the API follows MVC + Clean Architecture |
| 12 | Read both READMEs | They state the Node.js version and the setup steps |
| 13 | In erebus-project, read the review branch version of `CLAUDE.md` and of the app and API HLDs | They describe what was built; the app section of `CLAUDE.md` does not list the new folders (known) |

## Not verified

- Build, lint and tests of `erebus-project`: it holds documentation only.
- Coverage: the tooling is out of this chore by human decision.
- Platforms other than Windows, `e2e:open`, `test:watch` and npm 12 with the app.
- `GET /api/hello` on a running server was not repeated in this review; QA checked it on a fresh clone of the same commit.

## Known limitations carried from the reports

- `src/app.ts` of the API has no test: a wrong `/api` prefix would not fail the suite.
- No test resolves the real InversifyJS graph or loads `better-sqlite3`.
- The app has no error page of its own for unknown routes, which the HLD asks for, and `preferences.language` is not connected to i18n.
- The `erebus-app` section of `CLAUDE.md` does not list the new folders or the Cypress `tsconfig`, and `CLAUDE.md` still calls `docs/user stories/` "currently empty".
- API responses send `X-Powered-By: Express`.

## Next steps

- PRs from the review branch to `release` (`erebus-app`, `erebus-api`) and to `stage` (`erebus-project`), pending confirmation.

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Merge review, checks on the merged result and report | feature-review | claude-sonnet-5-6 | 1,088,674 | 10,452 | 3 min | 0.30 |
| **Total** | | | 1,088,674 | 10,452 | 3 min | 0.30 |

**Pricing source:** claude-api skill price table (cached 2026-12-10): claude-sonnet-5-6 at USD 2 input, 10 output, 0.10 cache read per million tokens; cache writes at 1.25x (5 min) and 2x (1 h) the input rate.
