# Development Report: Development Environment Setup

**Card:** US-001 · **Slug:** us-001-dev-environment-setup · **Branch:** chore/us-001-dev-environment-setup
**Sub-project:** erebus-app
**Date:** 2026-12-31
**Plan:** [PLAN.md](../../user%20stories/us-001-dev-environment-setup/PLAN.md)

## Summary

The Vite boilerplate was replaced by an MVVM skeleton with a static hello world page. The stack of the app HLD was installed with `npm install`, Vitest and Cypress were configured (no E2E specs), and the README now describes the setup. Commit `089a73d` in `erebus-app`.

## Scope implemented

Acceptance criteria of the card, app side only:

- [x] On a fresh clone, `npm install` finishes without errors
- [x] `npm run dev` starts the app and the hello world page opens in the browser
- [x] `npm run build` succeeds
- [x] `npm run lint` succeeds
- [x] `npm test` runs and passes
- [ ] The example Cypress smoke test passes against the running app (the test is written by `qa-engineer`)
- [x] The libraries of the app HLD are listed in `package.json`
- [x] The folders follow MVVM
- [x] The README states the setup steps and the Node.js version

No baseline available: the project had no tests.

## Architecture notes

- **View:** `AppProviders` composes Redux, TanStack Query, the styled-components theme and i18n. `HomePage` renders the message with `data-cy="home-title"`.
- **ViewModel:** `useHello` returns the translated message.
- **Model:** `createHttpClient` creates an Axios instance. There are no Gateways per entity, domain entities or interceptors yet.

## Files changed

### Added

- `src/components/general/AppProviders/`, `src/components/pages/HomePage/` — Views and their tests
- `src/hooks/hello/` — ViewModel and its test
- `src/gateways/httpClient/` — Axios factory and its test
- `src/store/`, `src/router/`, `src/query/`, `src/i18n/`, `src/theme/` — application factories, the `preferences` slice and its test
- `src/domain/entities/.gitkeep`, `src/test/setup.ts`
- `vitest.config.ts`, `cypress.config.ts`, `tests/cypress/tsconfig.json`, `tests/cypress/support/e2e.ts`, `.env.example`

### Modified

- `package.json` — dependencies, scripts, `engines`
- `src/main.tsx` — renders `AppProviders` and `RouterProvider`
- `eslint.config.js`, `tsconfig.json`, `tsconfig.node.json`, `.gitignore`, `README.md`

### Deleted

- `src/App.tsx`, `src/App.css`, `src/index.css`, `src/assets/`, `public/icons.svg`

### In erebus-project

- `docs/hld-erebus-app.md` and `docs/hld-erebus-app.json` — React Router 8, Redux and i18n packages; version 1.2

## Deviations from the PLAN

- `createAppRouter` returns `DataRouter`: in React Router 8, `Router` is a component, and `DataRouter` is the type of the object that `createBrowserRouter` returns.
- Added `GlobalStyle` (in `src/theme`, rendered by `AppProviders`). Deleting `index.css` left the default body margin, so the full-height page scrolled. The defect was found in a browser screenshot, fixed and checked again.
- Added `.env` to `.gitignore`: the existing rules did not ignore it, and `.env.example` invites creating one.
- The HLD JSON mirror was updated with the Markdown file.
- The `verify` pass is recorded here instead of in a separate health check report on a new branch.

## Library/API references consulted

None. Types of `i18next` and `react-router` were checked in the installed packages.

## Tests

### Unit tests

- `src/hooks/hello/index.test.tsx` — translated message
- `src/gateways/httpClient/index.test.ts` — Axios instance with the base URL
- `src/store/preferences/index.test.ts` — initial state and registration in the store

### Component tests

- `src/components/general/AppProviders/index.spec.tsx` — children receive store, query client, theme and translations
- `src/components/pages/HomePage/index.spec.tsx` — renders the message of its mocked ViewModel

### Results

```
 Test Files  5 passed (5)
      Tests  6 passed (6)
```

`npm run lint` and `npm run build` passed.

### Manual checks

Run on Windows with Node.js 26.15.1 and npm 11.21.3.

| Check | Result |
|---|---|
| Fresh clone of the pushed branch: `npm install`, `lint`, `build`, `test` | Passed, 0 vulnerabilities. npm warns that the `cypress` install script is not in `allowScripts` |
| `npx cypress verify` | Passed. The binary was already in the local cache, so `npx cypress install` on a machine without it was not tested |
| `npm run dev` and `npm run preview` in headless Chrome: first load, five reloads, query string and hash, unknown route, 5,000-character path | Greeting shown on `/`; no console errors on `/`. Unknown paths show the default 404 page of React Router and log an error |
| `npm run e2e` without the dev server | Loads the configuration and stops because the server is not running |

Not tested: a Cypress run against the running app (there are no specs), browsers other than Chrome, interactive mode (`e2e:open`, `test:watch`). Forms, repeated submissions and cancelled requests do not apply: the page has no input and makes no request. The servers started for these checks were stopped.

> End-to-end (E2E) tests are explicitly out of scope for this report — none were written.

## Known limitations / follow-ups

- `npm run e2e` has no specs until `qa-engineer` writes the smoke test.
- There is no error page of the app's own for unknown routes, which the HLD calls for.
- The `preferences.language` state is not connected to i18n, and the theme is a single placeholder.
- `npm` 12 blocks install scripts by default; review `cypress` before upgrading (open question of the PLAN).

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Implementation, tests, verification, docs (includes the `verify` run) | frontend-developer | claude-sonnet-5-6 | 2,620,361 | 25,152 | 9 min | 0.82 |
| **Total** | | | 2,620,361 | 25,152 | 9 min | 0.82 |

**Pricing source:** rates given by the orchestrating session for claude-sonnet-5-6: USD 2 input, 10 output, 0.10 cache read per million tokens; cache writes at 1.25x (5 min) and 2x (1 h) the input rate. Figures come from the subagent transcript, up to the moment this report was saved.
