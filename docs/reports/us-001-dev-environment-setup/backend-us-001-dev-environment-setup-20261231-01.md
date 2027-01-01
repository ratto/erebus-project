# Backend Development Report: Development Environment Setup

**Card:** US-001 · **Slug:** us-001-dev-environment-setup · **Branch:** chore/us-001-dev-environment-setup
**Sub-project:** erebus-api
**Date:** 2026-12-31
**Plan:** [PLAN.md](../../user%20stories/us-001-dev-environment-setup/PLAN.md)

## Summary

First source code of `erebus-api`: an Express 5 application structured as MVC + Clean Architecture, wired with InversifyJS, with a Knex factory for SQLite, `GET /api/hello`, Vitest tests, type-aware Oxlint and a README. TypeScript stays on 7.

## Scope implemented

API part of the card's acceptance criteria:

- [x] `npm install` finishes without errors, following the README (checked in a clean copy of the files, not in a `git clone`)
- [x] `npm run dev` starts the API and `GET http://localhost:3000/api/hello` answers
- [x] `npm run build` succeeds
- [x] `npm run lint` succeeds
- [x] `npm test` runs and passes
- [x] The libraries of the API HLD are in `package.json` (Oxlint instead of ESLint)
- [x] `package.json` declares `GPL-2.0-only`
- [x] Folders follow MVC + Clean Architecture
- [x] The README states the setup steps and the Node.js version

The app criteria and the Cypress smoke test belong to other agents.

## Architecture notes

`server.ts` is the composition root: `readEnv`, `createContainer`, `createApp`, `listen`. `createApp` mounts `createHelloRouter` under `/api`. `HelloController` receives `IHelloService` through `@inject(TYPES.HelloService)`; `HelloService` returns a `HelloDto`. `createDatabase` configures Knex with `better-sqlite3` and is not bound in the container. `repositories/` is empty, and there is no Engine Client.

## API contract

| Method | Route | Request | Response | Errors |
| ------ | ----- | ------- | -------- | ------ |
| GET | /api/hello | none | 200 `{ "message": "Hello, Erebus" }` | Express defaults only (404 for other methods and routes) |

## Files changed

Paths are relative to `erebus-api/`.

### Added

- `src/server.ts`, `src/app.ts`, `src/config/env.ts` — composition root, application, configuration
- `src/container/{types,index}.ts` — InversifyJS identifiers and bindings
- `src/routes/hello.routes.ts`, `src/controllers/HelloController.ts`, `src/services/HelloService.ts`, `src/dtos/HelloDto.ts` — hello world
- `src/database/createDatabase.ts` — Knex factory; `src/repositories/.gitkeep`
- `tests/unit/`, `tests/integration/hello/` — 7 test files
- `README.md`, `.env.example`, `.oxlintrc.json`, `nodemon.json`, `tsconfig.build.json`, `vitest.config.ts`

### Modified

- `package.json` — dependencies, scripts, `engines`, `main`, license
- `tsconfig.json` — type check only, decorators, Node.js types
- `.gitignore` — `/dist`, `/coverage`, `.env`

In `erebus-project`: `CLAUDE.md`, `docs/hld-erebus-api.md`, `docs/hld-erebus-api.json`.

## Dependencies and configuration

- Runtime: express 5.3, inversify 8.3, reflect-metadata 0.2, knex 3.3, better-sqlite3 13.2.
- Development: typescript 7.1, nodemon 3.1, vitest 5.1, supertest 7.3, oxlint 1.100, oxlint-tsgolint 7.1, @types/node 26, @types/express 5, @types/supertest 7.
- Scripts: `dev`, `build`, `start`, `lint`, `test`, `test:watch`. Environment variable: `PORT` (default 3000).
- `npm install` warned that the install script of `better-sqlite3` is not in `allowScripts` (already an open question of the PLAN). The module loads.

## Deviations from the PLAN

- `.oxlintrc.json` has two adjustments the PLAN did not list, needed for `lint` to pass: `import/no-unassigned-import` allows `reflect-metadata`; in `tests/**`, `typescript/no-unsafe-type-assertion` and `typescript/no-unsafe-class-instance-assignment` are off, because the Express request and response doubles are partial.
- `vitest.config.ts` also sets `mockReset: true`.
- `readEnv` rejects a `PORT` that is not an integer from 0 to 65535; the PLAN only defines the default.
- Besides the PLAN's documentation, `hld-erebus-api.json` (mirror of the HLD) and the `erebus-api` line of "Repository structure" in `CLAUDE.md` were updated, as both described the old state.
- The `verify` skill was applied only to running and attacking the API. No separate health-check report or branch was created; the results are below.
- The card description was not edited, to avoid overwriting the parallel agent.

## Library/API references consulted

Context7: InversifyJS (symbol bindings, `@inject`, decorator compiler options; the documentation served may not be specific to version 8) and Oxlint (configuration file, `options.typeAware`).

## Tests

### Baseline (before implementation)

No baseline available: no tests existed (`npm test` was the placeholder that exits 1).

### Unit tests

- `tests/unit/config/env.test.ts` — default, override and invalid `PORT`
- `tests/unit/container/index.test.ts` — bindings; the Inversify `Container` is mocked
- `tests/unit/controllers/HelloController.test.ts` — status and body; service and response mocked
- `tests/unit/services/HelloService.test.ts` — greeting
- `tests/unit/database/createDatabase.test.ts` — Knex configuration; Knex mocked

### Integration tests

- `tests/integration/hello/HelloControllerService.spec.ts` — controller and service; response mocked
- `tests/integration/hello/HelloRoutesController.spec.ts` — router and controller with supertest; service mocked

### Fixed tests

None.

### Final results

```
 Test Files  7 passed (7)
      Tests  13 passed (13)
```

### Remaining red tests

None.

## Build

`npm run build` succeeded. `npm run lint` succeeded.

## Manual checks

| Check | Result |
|---|---|
| Clean `npm install` (copy of the files without `node_modules` or lock file), then lint, build, test | Passed |
| `npm run dev`, `GET /api/hello` | 200 with the expected body |
| Restart after touching a file in `src/` | Restarted and answered |
| `node -e "require('better-sqlite3')(':memory:')"` | Exit code 0 |
| Trailing slash, upper-case path, extra query, `HEAD` | 200 |
| Unknown route, malformed path encoding, `POST`/`PUT`/`DELETE` with invalid JSON | 404 |
| 20,000-character query | 431 |
| 20 concurrent requests, aborted request | All answered; the server kept running |
| Second instance on a busy port | Fails with `EADDRINUSE` |
| `PORT=abc` / `PORT=3999` | Clear error / listens on 3999 |

The processes started for these checks were stopped, and ports 3000 and 3999 were left free.

## Commits

- `7f76e21` — chore: set up API environment with Express, InversifyJS, Knex, Vitest and Oxlint (erebus-api)
- The documentation and this report are committed in `erebus-project` on the same branch.

## Known limitations / follow-ups

- Not included, as planned: CORS, logging and tracing, coverage, Engine Client, database schema.
- Responses carry `X-Powered-By: Express`; consider disabling it before production.
- npm 12 blocks install scripts by default; approve `better-sqlite3` before upgrading npm.

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Implementation, tests, verification and report | backend-developer | claude-sonnet-5-6 | 1,821,172 | 23,077 | 4 min | 0.68 |
| **Total** | | | 1,821,172 | 23,077 | 4 min | 0.68 |

**Pricing source:** rates given in the task: claude-sonnet-5-6 at USD 2 input, 10 output, 0.10 cache read per million tokens; cache writes at 1.25x (5 min) and 2x (1 h) the input rate. Figures come from this agent's transcript, up to the moment the report was saved; the verify run is included. Duration runs from the first to the last model response.
