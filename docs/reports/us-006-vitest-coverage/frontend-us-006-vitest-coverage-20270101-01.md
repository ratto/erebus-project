# Frontend Development Report: Vitest Coverage Report

**Card:** US-006 · **Slug:** us-006-vitest-coverage · **Branch:** chore/us-006-vitest-coverage
**Sub-project:** erebus-app
**Date:** 2027-01-01
**Plan:** [PLAN.md](../../user%20stories/us-006-vitest-coverage/PLAN.md)

## Summary

Added `npm run test:coverage`, which runs the Vitest suite with the V8 coverage provider, without the React Compiler, and writes text, HTML and JSON summary reports. It sets no thresholds.

## Scope implemented

- [x] The command runs the tests and shows a V8 coverage report
- [x] `coverage/index.html` and `coverage/coverage-summary.json` are written, and `coverage/` is not versioned
- [x] Files that no test imports appear (`src/main.tsx`)
- [x] Low coverage does not fail the command
- [x] Coverage is measured without the React Compiler; `dev`, `build` and `test` keep it
- [x] `npm test`, `npm run lint` and `npm run build` still succeed
- [x] README documents the command

## Files changed

- `package.json` — `test:coverage` script and `@vitest/coverage-v8` ^5.1.2 (same version as `vitest`)
- `vite.config.ts` — function of the mode; the compiler plugin is left out in `coverage` mode
- `vitest.config.ts` — receives the mode and holds the coverage configuration
- `README.md` — the new script and the note about the compiler

## Deviations from the PLAN

None.

## Tests

Configuration only, so no new tests.

| Check | Result |
| ----- | ------ |
| `npm test` before and after | 5 files, 6 tests, all passing |
| `npm run test:coverage` | statements 85.18% (23/27), branches 100% (0/0), functions 90% (9/10), lines 85.18% (23/27) |
| `npm run build` | succeeds; same bundle hash and compiler cache sentinel as before the change |
| `npm run lint` | succeeds |
| Plugins loaded by mode | the compiler plugin is present in `test` and absent in `coverage` |

## Commits

- `5aec85f` — chore: add the Vitest V8 coverage report (US-006) (erebus-app)

## Known limitations / follow-ups

Coverage on `release` is below the 90% target (`main.tsx`, `router/index.ts`); the US-002 branch measures 96.96%.

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Implementation and verification (report writing not included) | frontend-developer | claude-sonnet-5-6 | 270,176 | 3,940 | 1 min | 0.10 |
| **Total** | | | 270,176 | 3,940 | 1 min | 0.10 |

**Pricing source:** claude-api skill price table (cached 2026-12-10), as recorded in the US-001 PLAN.
