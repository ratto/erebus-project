# SPEC: Development Environment Setup for erebus-app and erebus-api

**Card:** US-001 · **Slug:** us-001-dev-environment-setup · **Branch:** chore/us-001-dev-environment-setup
**Status:** Draft
**Date:** 2026-12-31

## User Story

As a developer of the Erebus ecosystem (human or AI agent),
I need the development environment and dependencies of erebus-app and erebus-api installed, configured and documented,
so that the next user stories start directly on feature code instead of on project setup.

## Business context

Both projects are still scaffolding:

- `erebus-app` is the Vite boilerplate. It declares React, Vite, TypeScript and ESLint only, has no test runner and no installed dependencies.
- `erebus-api` has no source files. It declares TypeScript and nodemon only, and `npm test` is a placeholder that fails.

The stack planned in the [app HLD](../../hld-erebus-app.md) and the [API HLD](../../hld-erebus-api.md) is therefore not available yet, and no Phase 1 requirement of the [PRD](../../prd-erebus-ecosystem.md) (catalog query and browsing) can be started.

This is an enabler chore. None of the PRD proto-personas uses it directly; it unblocks the delivery for all three.

**Priority:** highest. It blocks every other user story of `erebus-app` and `erebus-api`.

## Goal and success criteria

- A developer with a fresh clone can set up and run both projects by following only their READMEs.
- `dev`, `build`, `lint` and `test` succeed in both projects.
- Both projects have the folder skeleton of their architecture, so the next story knows where its code goes.
- Each project starts a hello world and has a passing example test.

## Scope

### In scope

- **erebus-app:** install and configure the stack of the app HLD: React, Vite, TypeScript, React Router DOM, Axios, styled-components, Redux, an i18n library, Zod, TanStack Query, Vitest (unit and component tests) and Cypress (E2E).
- **erebus-api:** install and configure the stack of the API HLD: Node.js, TypeScript, Express.js, Knex with SQLite, InversifyJS, nodemon and Vitest.
- `dev`, `build`, `lint` and `test` scripts in both projects, including a lint setup for `erebus-api`, which has none.
- Folder skeleton: MVVM for the app ([ADR-007](../../adrs/ADR-007-app-mvvm-factory-pattern.md)), MVC with Clean Architecture for the API ([ADR-006](../../adrs/ADR-006-api-mvc-clean-architecture-with-di.md)).
- A hello world and an example test in each project, plus an example Cypress smoke test in the app.
- A README in each project with the setup steps and the required Node.js version.
- `npm install` run in both projects, updating `package.json` and generating a new `package-lock.json`.

### Out of scope

- `erebus-engine` and its Node Native Adapter (N-API).
- Features: catalog endpoints and screens, simulations, calculations.
- Database schema, migrations and catalog data.
- Versioning `package-lock.json`: it stays git-ignored.
- Hosting, deployment and CI pipeline.

## Business rules

This chore involves no Sistema Daemon rules.

1. The HLDs are the reference for what to install. A library the HLDs require but do not name (such as the i18n library or the SQLite driver) is chosen in the PLAN.
2. The chore is done only when `dev`, `build`, `lint` and `test` succeed in both projects.
3. The skeleton follows ADR-006 and ADR-007 and contains no feature code.
4. Dependencies are added with `npm install`, so `package.json` reflects what was installed.
5. Reproducibility is covered by documentation: README with setup steps and Node.js version. `package-lock.json` is generated locally and not committed.
6. All written text is in English.

## Dependencies and risks

- **Dependencies:** app and API HLDs; ADR-003 (SQLite), ADR-006 and ADR-007. No dependency on other user stories or on `erebus-engine`.
- **Risks:**
  - Without a versioned lock file, two installs may resolve different dependency versions. Accepted for now.
  - `erebus-app/eslint.config.js` imports `eslint-plugin-react-dom`, which is not declared in `package.json`, so `lint` cannot pass until it is added.
  - `erebus-app` declares TypeScript `~6.0.3` and `erebus-api` declares `^7.0.2`. Compatibility of the lint, test and dependency injection tooling with each version must be checked in the PLAN.
  - Legal: `erebus-api/package.json` declares the `ISC` license, while its `LICENSE` file is the GNU GPL version 2.

## Open questions

- Which license should `erebus-api/package.json` declare?
- Is the coverage tooling (90% target in the PRD) set up in this chore or in a later one? The PLAN should decide.

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Interview, SPEC and card (includes the claude-api pricing lookup) | business-analyst | claude-sonnet-5-6 | 1,181,774 | 18,340 | 5 min (includes waiting for answers) | 0.82 |
| **Total** | | | 1,181,774 | 18,340 | 5 min (includes waiting for answers) | 0.82 |

**Pricing source:** claude-api skill price table (cached 2026-12-10): claude-sonnet-5-6 at USD 2 input, 10 output, 0.10 cache read per million tokens; cache writes at 1.25x (5 min) and 2x (1 h) the input rate.
