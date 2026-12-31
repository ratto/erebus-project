# PLAN: Development Environment Setup for erebus-app and erebus-api

**Card:** US-001 · **Slug:** us-001-dev-environment-setup · **Branch:** chore/us-001-dev-environment-setup
**Status:** Draft
**Version:** 01
**Date:** 2026-12-31
**Source:** [SPEC.md](SPEC.md) · [Trello card](https://trello.com/c/MI1BIwb4)

## Summary

Turn the two scaffolds into runnable, documented projects. `erebus-app` gets the stack of its HLD, an MVVM skeleton and a static hello world page. `erebus-api` gets Express, Knex with SQLite, InversifyJS, Vitest and Oxlint, an MVC + Clean Architecture skeleton and `GET /api/hello`. The two hello worlds are independent: there is no app-to-API communication in this increment. `erebus-engine` is not touched.

## Decisions

| Topic | Decision | Reason |
|---|---|---|
| API TypeScript | Stays on 7 (`^7.0.2`, resolves to 7.1.x) | Human decision |
| API linter | Oxlint with type-aware rules (`oxlint-tsgolint`) | `typescript-eslint` accepts TypeScript `<6.1.0` only, so ESLint typed linting cannot be installed next to TypeScript 7 |
| App TypeScript and linter | Unchanged: `~6.0.3` and ESLint | Already compatible |
| Router | `react-router` 8, not `react-router-dom` | Version 8 removed the `react-router-dom` package; DOM APIs are in `react-router/dom` |
| Redux and i18n | `@reduxjs/toolkit` with `react-redux`; `i18next` with `react-i18next` | The HLD names the capability, not the package |
| SQLite driver | `better-sqlite3` | Supported by Knex; ships a prebuilt Windows binary, no compiler needed |
| Hello world | App and API independent | Human decision |
| Test coverage | Not set up in this chore | Human decision; resolves the SPEC open question |
| API license | `"license": "GPL-2.0-only"` in `package.json` | Human decision; resolves the SPEC open question |
| Node.js | 26, declared in `engines` and in each README | Installed and validated version |

The dependency set was resolved and exercised on 2026-12-31 in scratch folders, with Node.js 26.15.1 on Windows: the app stack passed `lint`, `build` and a component test; an API sample passed type check, build, test and type-aware lint on TypeScript 7.

## Sub-projects involved

- [x] erebus-app
- [x] erebus-api
- [ ] erebus-engine

## Branches

| Repository | Branch | Base | Worktree needed |
| ---------- | ------ | ---- | --------------- |
| erebus-project | chore/us-001-dev-environment-setup | main | yes: already at `../erebus-worktrees/us-001-dev-environment-setup/erebus-project` |
| erebus-app | chore/us-001-dev-environment-setup | release | yes: the main checkout is on `main` |
| erebus-api | chore/us-001-dev-environment-setup | release | yes: the main checkout is on `main` |

Worktrees go in `../erebus-worktrees/us-001-dev-environment-setup/[repository]`. The PRs of the app and the API go to `release`; the PR of `erebus-project` goes to `stage`.

`node_modules` installed in a worktree is not shared with the main checkout. Run `npm install` there once the branch is checked out.

## Diagrams

- [app-component-diagram.svg](app-component-diagram.svg) — app skeleton: providers and MVVM layers
- [api-class-diagram.svg](api-class-diagram.svg) — API hello world: Controller, Service and DI container

---

## Block: erebus-app

### Description

Replace the Vite boilerplate with an MVVM skeleton (ADR-007), install the HLD stack and configure tests.

### Technical details

- **Dependencies:** `react-router@^8`, `axios`, `styled-components@^6`, `@reduxjs/toolkit`, `react-redux`, `i18next`, `react-i18next`, `zod`, `@tanstack/react-query`.
- **Dev dependencies:** `vitest@^5`, `jsdom`, `@testing-library/react`, `@testing-library/dom`, `@testing-library/jest-dom`, `cypress@^16`, `eslint-plugin-react-dom`.
- **Scripts:** keep `dev`, `build`, `lint`, `preview`; add `test` (`vitest run`), `test:watch` (`vitest`), `e2e` (`cypress run`), `e2e:open` (`cypress open`). Add `"engines": { "node": ">=26" }`.
- **Lint:** `lint` passes today once `eslint-plugin-react-dom` is installed. Add `tests/cypress/tsconfig.json` to `parserOptions.project`, and `coverage` to the global ignores.
- **TypeScript:** add `vitest.config.ts` and `cypress.config.ts` to the `include` of `tsconfig.node.json`; reference `tests/cypress/tsconfig.json` (`types: ["cypress", "node"]`) from `tsconfig.json`.
- **Vitest:** `environment: 'jsdom'`, `include: ['src/**/*.{test,spec}.{ts,tsx}']` (Cypress specs stay out), `setupFiles: ['src/test/setup.ts']`. Reuse the Vite config with `mergeConfig`, so tests run with the React Compiler. If the Vite `devtools` option interferes with Vitest, disable it in test mode.
- **Test setup:** import `@testing-library/jest-dom/vitest` and call Testing Library `cleanup` in `afterEach`. Without Vitest globals, cleanup is not automatic. Tests import from `vitest` explicitly.
- **Cypress:** configuration only; the smoke test is written by `qa-engineer`. `specPattern: 'tests/cypress/{contract,e2e,regression,smoke}/**/*.cy.ts'`, `supportFile: 'tests/cypress/support/e2e.ts'`, `baseUrl: 'http://localhost:5173'`. Git-ignore screenshots, videos and downloads.
- **Views (components):** `AppProviders` composes Redux, TanStack Query, styled-components theme and i18n. `HomePage` renders the hello message with `data-cy="home-title"`.
- **ViewModel (Domain Hooks):** `useHello` returns the translated message.
- **Model (Gateways/domain entities):** `createHttpClient`, an Axios instance factory. No gateway per entity, no entities and no interceptor logic yet.
- **Routing/state:** one route, `/`. The `preferences` slice holds `language` only, with no persistence.
- **Text:** English resources only.
- **Cleanup:** delete `src/App.tsx`, `src/App.css`, `src/index.css`, `src/assets/` and `public/icons.svg`.

### Code to be written

```
package.json                  -> dependencies, scripts, engines
.gitignore                    -> Cypress output folders, coverage
                                 (the file has no final newline: add one before appending)
.env.example                  -> VITE_API_URL=http://localhost:3000
README.md                     -> Node 26, npm install, npx cypress install (if the binary is missing), scripts
eslint.config.js              -> Cypress tsconfig, ignores
tsconfig.json, tsconfig.node.json
vitest.config.ts
cypress.config.ts
tests/cypress/tsconfig.json
tests/cypress/support/e2e.ts

src/main.tsx                                    -> renders AppProviders > RouterProvider (from 'react-router/dom')
src/router/index.ts                             -> function createAppRouter(): Router
src/store/index.ts                              -> function createAppStore(); type RootState; type AppDispatch
src/store/preferences/index.ts                  -> preferencesSlice; state { language: 'en' }
src/store/preferences/index.test.ts
src/i18n/index.ts                               -> function createI18n(): i18n
src/i18n/locales/en.json                        -> { "home": { "title": "Hello, Erebus" } }
src/theme/index.ts                              -> const defaultTheme
src/theme/styled.d.ts                           -> DefaultTheme augmentation
src/query/index.ts                              -> function createAppQueryClient(): QueryClient
src/gateways/httpClient/index.ts                -> function createHttpClient(baseURL: string): AxiosInstance
src/gateways/httpClient/index.test.ts
src/domain/entities/.gitkeep
src/hooks/hello/index.ts                        -> function useHello(): Readonly<{ message: string }>
src/hooks/hello/index.test.tsx
src/components/general/AppProviders/index.tsx   -> function AppProviders(props: Readonly<{ children: ReactNode }>)
src/components/general/AppProviders/index.spec.tsx
src/components/pages/HomePage/index.tsx         -> function HomePage()
src/components/pages/HomePage/index.spec.tsx
src/test/setup.ts
```

### Files/areas this block touches

- The whole `erebus-app` repository
- `docs/hld-erebus-app.md` in `erebus-project`: replace "React Router DOM" with React Router 8 and add the chosen Redux and i18n packages

---

## Block: erebus-api

### Description

Create the first source code of the API: an Express application structured as MVC + Clean Architecture (ADR-006), with InversifyJS wiring, a Knex connection factory and Vitest.

### Technical details

- **Dependencies:** `express@^5`, `inversify@^8`, `reflect-metadata`, `knex`, `better-sqlite3`.
- **Dev dependencies:** `typescript@^7` and `nodemon` (move both from `dependencies`), `vitest@^5`, `supertest`, `oxlint`, `oxlint-tsgolint`, `@types/node@^26`, `@types/express`, `@types/supertest`.
- **package.json:** `"license": "GPL-2.0-only"`, `"main": "dist/server.js"`, `"engines": { "node": ">=26" }`.
- **Scripts:** `dev` (`nodemon`), `build` (`tsc -p tsconfig.json && tsc -p tsconfig.build.json`), `start` (`node --env-file-if-exists=.env dist/server.js`), `lint` (`oxlint --deny-warnings`), `test` (`vitest run`), `test:watch` (`vitest`). `--deny-warnings` is required: Oxlint exits 0 on warnings.
- **nodemon.json:** `{ "watch": ["src"], "ext": "ts,json", "exec": "tsc -p tsconfig.build.json && npm start" }`. `tsc` is used because Node.js type stripping does not handle decorators.
- **tsconfig.json** (type check, `noEmit`): keep `module: nodenext`, `target: esnext`, `strict`, `verbatimModuleSyntax`, `isolatedModules`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `skipLibCheck`; add `experimentalDecorators`, `emitDecoratorMetadata`, `types: ["node"]`; remove `jsx`, `declaration`, `declarationMap`. `include: ["src", "tests", "vitest.config.ts"]`.
- **tsconfig.build.json:** extends it with `noEmit: false`, `rootDir: "./src"`, `outDir: "./dist"`, `include: ["src"]`.
- **Imports:** relative imports use the `.js` extension. `import express from 'express'` and `import knex from 'knex'`.
- **.oxlintrc.json:** plugins `typescript`, `unicorn`, `oxc`, `import`, `node`, `vitest`; categories `correctness` and `suspicious` as `error`; `options.typeAware: true`; `ignorePatterns: ["node_modules/**", "dist/**", "coverage/**"]`.
- **Vitest:** `include: ['tests/**/*.{test,spec}.ts']`, so compiled files in `dist/` are never picked up.
- **Controllers/routes:** `GET /api/hello` returns `200` with `{ "message": "Hello, Erebus" }`.
- **DI:** the container binds `HelloService` and `HelloController`; use explicit `@inject(TYPES.x)` for interfaces.
- **Persistence:** `createDatabase` configures Knex for SQLite. No database file, schema or repository yet; the factory is not bound in the container.
- **Configuration:** `PORT` environment variable, default `3000`.
- **Not included:** CORS (needed with the first app-to-API call), logging and tracing, coverage, the Engine Client.

### Code to be written

```
package.json, .gitignore (add /dist, /coverage, .env), .env.example (PORT=3000)
README.md               -> Node 26, npm install, scripts, example request
tsconfig.json, tsconfig.build.json, nodemon.json, vitest.config.ts, .oxlintrc.json

src/server.ts                        -> composition root: createContainer(), createApp(), listen
src/app.ts                           -> function createApp(container: Container): Express
src/config/env.ts                    -> function readEnv(source: NodeJS.ProcessEnv): Readonly<{ port: number }>
src/container/types.ts               -> const TYPES
src/container/index.ts               -> function createContainer(): Container
src/routes/hello.routes.ts           -> function createHelloRouter(controller: HelloController): Router
src/controllers/HelloController.ts   -> class HelloController { getHello(req: Request, res: Response): void }
src/services/HelloService.ts         -> interface IHelloService { getHello(): HelloDto }; class HelloService
src/dtos/HelloDto.ts                 -> interface HelloDto { readonly message: string }
src/database/createDatabase.ts       -> function createDatabase(filename: string): Knex
                                        (client 'better-sqlite3', useNullAsDefault: true)
src/repositories/.gitkeep

tests/unit/config/env.test.ts
tests/unit/container/index.test.ts
tests/unit/controllers/HelloController.test.ts
tests/unit/services/HelloService.test.ts
tests/unit/database/createDatabase.test.ts          -> Knex mocked
tests/integration/hello/HelloControllerService.spec.ts
tests/integration/hello/HelloRoutesController.spec.ts   -> supertest, service mocked
```

### Files/areas this block touches

- The whole `erebus-api` repository
- In `erebus-project`: `docs/hld-erebus-api.md` (add TypeScript 7 and Oxlint) and the `erebus-api` and `erebus-app` command sections of `CLAUDE.md`, which describe the old state

---

## Cross-project conflict risk

- **Shared contracts that must be agreed before parallel work starts:** none. The hello worlds are independent. Port 3000 (API) is only recorded in the app `.env.example`.
- **Blocks expected to touch overlapping files/areas:** none in the sub-projects. Both touch `erebus-project` documentation in separate files: `hld-erebus-app.md` belongs to the app block; `hld-erebus-api.md` and `CLAUDE.md` belong to the API block.
- **Suggested sequencing/sync points:** run `frontend-developer` and `backend-developer` in parallel, then `qa-engineer`. In the shared root worktree, each developer commits only its own files.

## App and API contract

N/A: the app does not call the API in this increment.

## Testing approach

- **Baseline:** neither project has tests today; record "no baseline available".
- **erebus-app (`frontend-developer`):** Vitest component and unit tests beside the code, as listed above. No E2E.
- **erebus-api (`backend-developer`):** London-style Vitest tests in `tests/unit` and `tests/integration`.
- **E2E (`qa-engineer`):** one smoke test, `tests/cypress/smoke/startup.cy.ts`, with the page object `tests/cypress/support/pages/HomePage.ts`: the app starts and `home-title` is visible. No contract tests.
- **Manual checks, recorded in the development reports:**
  - A clean `npm install` in each project, following only its README.
  - `npm run dev` in each project; `GET http://localhost:3000/api/hello` answers.
  - `node -e "require('better-sqlite3')(':memory:')"` in `erebus-api` exits without error, since the unit tests mock the database.
  - `npx cypress verify` in `erebus-app`.

## Open technical questions

- npm 11 warns that the install scripts of `cypress` and `better-sqlite3` are not in `allowScripts`. npm 12 blocks such scripts by default; review this before upgrading npm.
- `feature-review` describes a merge into `develop`, but a chore PR goes to `release` (`CLAUDE.md`, branch lifecycle). Validate against `release`.

## Version history

| Version | Date | Change | Merge review report |
| ------- | ---- | ------ | ------------------- |
| 01 | 2026-12-31 | Initial plan | n/a |

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Interview, compatibility checks, PLAN and branches (includes the push of the SPEC) | lead-engineer | claude-sonnet-5-6 | 3,821,249 | 39,197 | 49 min (includes waiting for answers) | 1.08 |
| **Total** | | | 3,821,249 | 39,197 | 49 min | 1.08 |

**Pricing source:** claude-api skill price table (cached 2026-12-10): claude-sonnet-5-6 at USD 2 input, 10 output, 0.10 cache read per million tokens; cache writes at 1.25x (5 min) and 2x (1 h) the input rate.
