# PLAN: Vitest Coverage Report

**Card:** US-006 · **Slug:** us-006-vitest-coverage · **Branch:** chore/us-006-vitest-coverage
**Status:** Approved
**Version:** 01
**Date:** 2027-01-01
**Source:** [Trello card](https://trello.com/c/kvLWvMZq) (type `Infra`)

## Summary

Add a `test:coverage` command to `erebus-app` and `erebus-api` that runs the Vitest suite with the V8 coverage provider (`@vitest/coverage-v8`) and writes a terminal, HTML and JSON summary report. The command reports only: it sets no thresholds, and `qa-engineer` compares the numbers with the 90% target of the system design. The app runs coverage without the React Compiler, which otherwise distorts the numbers.

## Sub-projects involved

- [x] erebus-app
- [x] erebus-api
- [ ] erebus-engine

## Branches

| Repository | Branch | Base | Worktree needed |
| ---------- | ------ | ---- | --------------- |
| erebus-project | chore/us-006-vitest-coverage | main | yes: other stories are in progress |
| erebus-app | chore/us-006-vitest-coverage | release | yes: other stories are in progress |
| erebus-api | chore/us-006-vitest-coverage | release | yes: other stories are in progress |

Worktrees are in `../erebus-worktrees/us-006-vitest-coverage/`. `Infra` cards use `chore` branches.

## Diagrams

- [activity-diagram.svg](activity-diagram.svg) — how `npm test` and `npm run test:coverage` differ

## Decisions

| Decision | Choice |
| -------- | ------ |
| Thresholds | None; report only (human decision) |
| Reporters | `text`, `html`, `json-summary`, in `coverage/` (already git-ignored and lint-ignored) |
| Files measured | Everything under `src/`, including files no test imports |
| React Compiler | Off in the coverage run only |

### Why coverage runs without the React Compiler

The compiler adds memoization branches that do not exist in the source. Measured on 2027-01-01 on throwaway copies:

| Code | With the compiler (statements / branches) | Without it |
| ---- | ----------------------------------------- | ---------- |
| app, `release` | 78.84% / 50% | 85.18% / 100% (no branches in the source) |
| app, US-002 review branch | 81.32% / 57.46% | 96.96% / 95.74% |

The trade-off: the coverage run does not exercise compiled output. `npm test`, `dev` and `build` keep the compiler.

### Baseline (not a target of this increment)

| Code | Statements | Branches | Functions | Lines |
| ---- | ---------- | -------- | --------- | ----- |
| app, `release` | 85.18% | 100% | 90% | 85.18% |
| app, US-002 review branch | 96.96% | 95.74% | 95.39% | 96.89% |
| api, `release` | 76.47% | 81.81% | 80% | 76.47% |
| api, US-005 review branch | 91.22% | 89.47% | 93.75% | 91.22% |

---

## Block: erebus-app

### Description

Add the coverage tooling and make the Vite config drop the React Compiler in `coverage` mode.

### Technical details

- **Dependency:** `npm install -D @vitest/coverage-v8`, in the same version as `vitest`.
- **Script:** `"test:coverage": "vitest run --coverage --mode coverage"`.
- **`vite.config.ts`:** becomes `defineConfig(({ mode }) => ({ ... }))`; the `babel({ presets: [reactCompilerPreset()] })` plugin is included unless `mode === 'coverage'`. Everything else stays.
- **`vitest.config.ts`:** `defineConfig((env) => mergeConfig(viteConfig(env), { test: { ... } }))`, so it keeps reusing the Vite config. Add:

```ts
coverage: {
  provider: 'v8',
  include: ['src/**/*.{ts,tsx}'],
  exclude: ['src/**/*.{test,spec}.{ts,tsx}', 'src/**/*.d.ts', 'src/test/**'],
  reporter: ['text', 'html', 'json-summary'],
},
```

- **`README.md`:** add `npm run test:coverage` to the Scripts table, with the report path and the note about the compiler.

### Files/areas this block touches

- `package.json`, `vite.config.ts`, `vitest.config.ts`, `README.md`

---

## Block: erebus-api

### Description

Add the coverage tooling.

### Technical details

- **Dependency:** `npm install -D @vitest/coverage-v8`, in the same version as `vitest`.
- **Script:** `"test:coverage": "vitest run --coverage"`.
- **`vitest.config.ts`:** add to `test`:

```ts
coverage: {
  provider: 'v8',
  include: ['src/**/*.ts'],
  reporter: ['text', 'html', 'json-summary'],
},
```

- **`README.md`:** add `npm run test:coverage` to the Scripts table, with the report path.
- **`CLAUDE.md` (erebus-project):** add `npm run test:coverage` to the commands of both projects; add `Infra` to the type labels in "Card labels", and say in "Branch lifecycle" that `Infra` cards use `chore` branches.

No source, route or DTO changes, so nothing to add to `src/docs/`.

### Files/areas this block touches

- `package.json`, `vitest.config.ts`, `README.md`; `CLAUDE.md` in `erebus-project`

---

## Cross-project conflict risk

- **Shared contracts:** none; the blocks can run in parallel.
- **Overlap with work not yet merged:** `erebus-api` US-005 adds lines to `devDependencies` next to where `@vitest/coverage-v8` goes, so expect a small conflict in `package.json` when both reach `release`; keep both sets of lines. Both projects' `README.md` and `erebus-app`'s `package.json` are also touched by US-002 or US-005.
- **Sequencing:** none required.

## App and API contract

N/A: app and API do not communicate in this increment.

## Testing approach

Configuration only, so no new unit or E2E tests. In each project: `npm run test:coverage` passes and writes `coverage/index.html` and `coverage/coverage-summary.json`; a source file that no test imports (`src/main.tsx`, `src/server.ts`) appears in the report; `npm test`, `npm run lint` and `npm run build` still succeed. In the app, also confirm that the built bundle still contains the compiler output (`react/compiler-runtime`).

## Open technical questions

- None.

## Version history

| Version | Date | Change | Merge review report |
| ------- | ---- | ------ | ------------------- |
| 01 | 2027-01-01 | Initial plan | n/a |

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Card, baseline measurements, interview, PLAN and branches | lead-engineer | claude-sonnet-5-6 | 925,750 | 17,074 | 9 min (includes waiting for answers) | 0.59 |
| **Total** | | | 925,750 | 17,074 | 9 min | 0.59 |

**Pricing source:** claude-api skill price table (cached 2026-12-10), as recorded in the US-001 PLAN: claude-sonnet-5-6 at USD 2 input, 10 output, 0.10 cache read per million tokens; cache writes at 1.25x (5 min) and 2x (1 h) the input rate.
