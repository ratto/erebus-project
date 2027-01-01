# Development Report: Error page for unknown routes

**Card:** US-003 · **Slug:** us-003-unknown-routes · **Branch:** bugfix/us-003-unknown-routes
**Sub-project:** erebus-app
**Date:** 2027-01-01
**Plan:** [PLAN.md](../../user%20stories/us-003-unknown-routes/PLAN.md)

## Summary

An unknown URL and a page that fails to render now show an application error page with a link to the home page, instead of the default React Router screen. The work is in commit `277e609`, with a pull request to `release`: https://github.com/ratto/erebus-app/pull/2

## Scope implemented

- [x] An unknown URL shows the error page with a "page not found" message
- [x] An unexpected render error shows the same page with a "something went wrong" message
- [x] The page has a link that leads back to the home page
- [x] The page uses the theme of `release` and translated texts (English only, the single language in `release`), with no raw error or stack
- [x] The default React Router screen no longer appears in `vite dev` and `vite preview`
- [x] Unit and component tests cover both cases; lint, tests and build pass
- [x] The pull request targets `release`

## Architecture notes

- **View:** `ErrorPage`.
- **ViewModel:** `useRouteErrorKind`, the only reader of the route error.
- **Model:** nothing; no endpoint is called.
- **Routing:** `APP_ROUTES` has a pathless root route that owns the error boundary; pages are its children.

## Files changed

### Added

- `src/components/pages/ErrorPage/index.tsx` and `index.spec.tsx`: error page and its tests.
- `src/hooks/routeError/index.ts` and `index.test.ts`: error classification and its tests.
- `src/router/index.test.tsx`: routing tests.

### Modified

- `src/router/index.ts`: exports `APP_ROUTES` with the root error boundary.
- `src/i18n/locales/en.json`: new `error` block.

## Deviations from the PLAN

- The root route also declares `Component: Outlet`. Without it, React Router logged "Matched leaf route ... does not have an element or Component" in development for every unknown URL. Found during verification; the router test now fails if a warning is logged.
- The page container declares `box-sizing: border-box`. Without it, `100vh` plus padding produced a vertical scrollbar. Found during verification.

## Library/API references consulted

Context7, `/remix-run/react-router` (data mode error boundaries), and the installed `react-router` 8.5.5 source for the assignment of the 404 to the root route.

## Tests

- `src/hooks/routeError/index.test.ts`: 404, 500 and thrown error.
- `src/components/pages/ErrorPage/index.spec.tsx`: texts of both kinds and the home link.
- `src/router/index.test.tsx`: unknown and nested URLs, the home page, and a page that throws.

```
 Test Files  8 passed (8)
      Tests  16 passed (16)
```

> End-to-end (E2E) tests are explicitly out of scope for this report; none were written.

## Known limitations / follow-ups

- US-002 is not in `release` yet. Whichever of the two is merged second needs the adjustments listed in the PLAN.
- The production host must serve `index.html` for unknown paths.

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Implementation and tests, up to the start of verification | frontend-developer | claude-sonnet-5-6 | 876,277 | 5,807 | 2 min | 0.20 |
| **Total** | | | 876,277 | 5,807 | 2 min | 0.20 |

The verification run, including the two fixes, is recorded in the health check report.

**Pricing source:** claude-api skill price table (cached 2026-12-10), as recorded in the US-001 PLAN: claude-sonnet-5-6 at USD 2 input, 10 output, 0.10 cache read per million tokens; cache writes at 1.25x (5 min) and 2x (1 h) the input rate.
