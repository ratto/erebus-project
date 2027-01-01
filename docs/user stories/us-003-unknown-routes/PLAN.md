# PLAN: Error page for unknown routes

**Card:** US-003 · **Slug:** us-003-unknown-routes · **Branch:** bugfix/us-003-unknown-routes
**Status:** Draft
**Version:** 01
**Date:** 2027-01-01
**Source:** [Trello card US-003](https://trello.com/c/yJRUqIOw) (bug, no SPEC)

## Summary

The router of `erebus-app` has no error element, so an unknown URL shows the default React Router screen ("Unexpected Application Error! 404 Not Found"), in English and without the theme. The fix adds a pathless root route with an `ErrorBoundary` that renders an application error page with a link to the home page. The same page covers unexpected render errors, with a different text. Only `erebus-app` changes.

## How this bug differs from the standard bug flow

Decided by the human on 2027-01-01, for this card only:

- `bugfix/us-003-unknown-routes` was created from **`release`**, not from `main`. The `main` branch of `erebus-app` is still the initial scaffold and has no router, so the bug does not exist there.
- The pull request goes **directly to `release`**, not to `main`. The developer opens it after the implementation, once lint, tests and build pass. Nobody commits, pushes or merges into `release` directly.
- `main` receives the fix later, with `release`.

## Sub-projects involved

- [x] erebus-app
- [ ] erebus-api
- [ ] erebus-engine

## Branches

| Repository | Branch | Base | Worktree needed |
| ---------- | ------ | ---- | --------------- |
| erebus-project | bugfix/us-003-unknown-routes | main | yes: other agents have worktrees open (`../erebus-worktrees/us-003-unknown-routes/erebus-project`, already created) |
| erebus-app | bugfix/us-003-unknown-routes | release (`b96663e`) | yes: other work is in progress on the app (`../erebus-worktrees/us-003-unknown-routes/erebus-app`, to be created by the developer) |

## Diagrams

- [component-diagram.svg](component-diagram.svg): router, error page, ViewModel and what they depend on.

---

## Block: erebus-app

### Description

`createAppRouter` declares only `{ path: '/', Component: HomePage }`. When no route matches, React Router 8.5.5 assigns a 404 error response to the root route and, with no error element, renders its default boundary. Render errors reach the same boundary.

The routes are wrapped in a **pathless root route** that owns the `ErrorBoundary`. Every current and future page is a child of it, so one boundary handles both the unmatched URL and errors thrown by any page. No `path: '*'` route is needed: with a single pathless root route, React Router assigns the 404 to it (checked in `getShortCircuitMatches` of the installed version).

### Technical details

- **Views (components):** new `ErrorPage`. It shows a title and a message for the kind of error, and a link to `/`. It never shows the raw error, status text or stack.
- **ViewModel (Domain Hooks):** new `useRouteErrorKind`, the only place that reads `useRouteError` and `isRouteErrorResponse`. A route error response with status 404 is `notFound`; anything else is `unexpected`.
- **Model (Gateways/domain entities):** none.
- **Routing:** export the route list as `APP_ROUTES`, so tests can build a memory router from the real configuration.
- **State:** none.

**Design decisions**

- The home link is a plain `<a href="/">`, not a router `Link`. After a render error a full page load restarts the application with clean state, including when the failing page is `/` itself.
- The page uses only the theme tokens that exist in `release` (`colors.background`, `colors.text`) and `system-ui`, as `HomePage` does. No new tokens: US-002 rewrites the theme, and new tokens here would conflict with it.
- Typography follows the `ErrorState` entry of `docs/design system/design-system.md` where it does not depend on missing tokens: title 16px, weight 500; message 15px. The title is an `h1`, the only heading of the page. The accent and muted colors are applied only when the tokens exist (see "Cross-project conflict risk").
- No explicit logging: React already writes caught render errors to the console.

**Texts** (added to `src/i18n/locales/en.json`)

| Key | English | pt-BR (only if US-002 is already in `release`) |
| --- | ------- | ---------------------------------------------- |
| `error.notFound.title` | Page not found | Página não encontrada |
| `error.notFound.message` | The address you opened does not exist in Erebus. | O endereço acessado não existe no Erebus. |
| `error.unexpected.title` | Something went wrong | Algo deu errado |
| `error.unexpected.message` | This page could not be displayed. | Não foi possível exibir esta página. |
| `error.backHome` | Back to the home page | Voltar para a página inicial |

### Code to be written

```
src/hooks/routeError/index.ts
  export type RouteErrorKind = 'notFound' | 'unexpected'
  export function useRouteErrorKind(): Readonly<{ kind: RouteErrorKind }>

src/hooks/routeError/index.test.ts
  unit tests; mock useRouteError, keep the real isRouteErrorResponse

src/components/pages/ErrorPage/index.tsx
  export function ErrorPage(): JSX.Element
  data-cy: error-page (with data-kind), error-title, error-message, error-home-link

src/components/pages/ErrorPage/index.spec.tsx
  component tests; mock useRouteErrorKind

src/router/index.ts
  export const APP_ROUTES: RouteObject[] = [
    { ErrorBoundary: ErrorPage, children: [{ path: '/', Component: HomePage }] },
  ]
  export function createAppRouter(): DataRouter   // createBrowserRouter(APP_ROUTES)

src/router/index.test.tsx
  routing tests with createMemoryRouter

src/i18n/locales/en.json
  new "error" block (table above)
```

### Files/areas this block touches

- `src/router/index.ts` (changed)
- `src/i18n/locales/en.json` (changed)
- `src/hooks/routeError/` (new)
- `src/components/pages/ErrorPage/` (new)
- `src/router/index.test.tsx` (new)

---

## Cross-project conflict risk

Single sub-project, but **US-002 (Done, not yet in `release`)** changes the same area of `erebus-app`. It was checked against `origin/feature/us-002-landing-page` at `19bfe1e`.

- **Shared contracts that must be agreed before parallel work starts:** none.
- **Blocks expected to touch overlapping files/areas:** `src/router/index.ts` and `src/i18n/locales/en.json`.
- **Suggested sequencing:** let US-002 enter `release` first, then implement US-003 on top of it. This avoids every item below. It is a suggestion: the fix does not depend on US-002.

Whichever of the two enters `release` second has to handle:

| Area | Effect | What to do |
| ---- | ------ | ---------- |
| `src/router/index.ts` | Text conflict: US-002 replaces `HomePage` with `LandingPage` | Keep the pathless root route, with `LandingPage` as the child of `/` |
| `src/i18n/locales/en.json` | Text conflict | Keep both blocks |
| `src/i18n/locales/pt-BR.json` | New in US-002; its test requires the same keys in both locales | Add the `error` block in pt-BR |
| Theme | US-002 removes `colors.background` and `colors.text`, so `ErrorPage` fails the type check | Use `colors.bg` and `colors.ink`; title in `colors.accentText`, message in `colors.inkMuted`, font `fonts.body` |
| `createI18n` | US-002 makes the language a required argument | Update the tests that create an instance, or use `src/test/renderWithProviders.tsx` |
| Router tests | `HomePage` no longer exists | Point the home route assertion at `LandingPage` |

A clean text merge is not enough here: the theme and `createI18n` changes only show up in `npm run build` and `npm test`. Bringing a newer `release` into the bugfix branch needs the human's go-ahead.

## App and API contract

N/A. The error page calls no endpoint.

## Testing approach

All in Vitest, beside the code, London style.

| Test | Cases |
| ---- | ----- |
| `useRouteErrorKind` | 404 response returns `notFound`; 500 response returns `unexpected`; thrown `Error` returns `unexpected` |
| `ErrorPage` | texts for `notFound`; texts for `unexpected`; home link points to `/` |
| Router (`APP_ROUTES`) | `/does-not-exist` renders the error page as `notFound`; a nested unknown URL (`/a/b`) does too; `/` does not render it; a child page that throws renders it as `unexpected` (keep the root route, replace its children, silence `console.error`) |

- Wrap the router tests in `AppProviders`, which keeps them independent of how the theme and translations are created.
- Manual check by the developer, with the card's repro steps, in `npm run dev` and `npm run build && npm run preview`.
- `npm run lint`, `npm test` and `npm run build` must pass before the pull request.
- No Cypress test in this plan: developers do not write E2E tests and `qa-engineer` is not part of the bug cycle. The existing startup smoke test must keep passing.

## Open technical questions

- The production host (still undecided, see the app HLD) must serve `index.html` for unknown paths. Otherwise the host's own 404 page appears and this one is never loaded. `vite dev` and `vite preview` already do it. Out of scope for this card.

## Version history

| Version | Date | Change | Merge review report |
| ------- | ---- | ------ | ------------------- |
| 01 | 2027-01-01 | Initial plan | n/a |

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Card reading, interview, branches and PLAN (up to the writing of this document) | lead-engineer | claude-sonnet-5-6 | 1,065,459 | 18,051 | 3 min | 0.61 |
| **Total** | | | 1,065,459 | 18,051 | 3 min | 0.61 |

The first version of this table was measured from another session's transcript and was corrected on 2027-01-01.

**Pricing source:** claude-api skill price table (cached 2026-12-10), as recorded in the US-001 PLAN: claude-sonnet-5-6 at USD 2 input, 10 output, 0.10 cache read per million tokens; cache writes at 1.25x (5 min) and 2x (1 h) the input rate.
