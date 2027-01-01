# QA Report: Landing Page

**Card:** US-002 · **Slug:** us-002-landing-page · **Branch:** feature/us-002-landing-page
**Date:** 2027-01-01 · **Tests started at:** 11:13 · **Version:** 01
**Spec:** [SPEC.md](../../user%20stories/us-002-landing-page/SPEC.md) · **Plan:** [PLAN.md](../../user%20stories/us-002-landing-page/PLAN.md)
**Development reports:** [frontend](frontend-us-002-landing-page-20270101-01.md)

## User Story summary

A visitor of Project Erebus needs to understand what the project is, what it will offer and what stage it is in, without reading internal documents. erebus-app now shows a static landing page at `/` in place of the "hello world", in English (first visit) and Brazilian Portuguese, in light and dark themes, with both choices remembered. It calls no API, so there is no contract test.

## Verdict

**APPROVED WITH REMARKS** - no defect was caused by this increment and every suite passes. The remarks are two defects that also exist on `release` (QA-01, QA-02) and the human copy review, which QA cannot do.

## Test results

### Versions tested

| Repository | Branch | Commit |
| ---------- | ------ | ------ |
| erebus-app (code under test) | feature/us-002-landing-page | 0ae194e |
| erebus-app (with the E2E tests) | feature/us-002-landing-page | 19bfe1e |
| erebus-project | feature/us-002-landing-page | e1f9d06 |
| erebus-app (base, for defect origin) | origin/release | b96663e |

erebus-api and erebus-engine are not touched by the PLAN and were not tested.

### Results by suite

| Project | Suite | Total | Passed | Failed | Skipped | Duration | Status |
| ------- | ----- | ----- | ------ | ------ | ------- | -------- | ------ |
| erebus-app | Vitest (31 files) | 72 | 72 | 0 | 0 | 18.7 s | PASS |
| erebus-app | Cypress smoke | 1 | 1 | 0 | 0 | 1 s | PASS |
| erebus-app | Cypress e2e | 34 | 34 | 0 | 0 | 21 s | PASS |
| erebus-app | Cypress contract | - | - | - | - | - | Not applicable: no API call |
| erebus-api | Vitest | - | - | - | - | - | NOT RUN: not touched |
| erebus-engine | CTest | - | - | - | - | - | NOT RUN: not touched, no source |

`npm run lint` (no findings), `npm run build` and `tsc -p tests/cypress/tsconfig.json` succeed. The build warns that the JavaScript chunk is over 500 kB (552.07 kB, 175.66 kB gzip), as the development report says.

Cypress ran in Electron against the dev server. Before the last change to the tests (the wait for the web fonts and the output folders), the 35 tests also passed twice on the dev server and once against the production build (`vite preview`).

**Coverage** (Vitest, `@vitest/coverage-v8` 5.1.2 installed with `--no-save`; `src/` without tests and test helpers):

| Measurement | Statements | Branches | Functions | Lines |
| ----------- | ---------- | -------- | --------- | ----- |
| Project configuration (with the React Compiler) | 81.32% | 57.46% | 95.20% | 97.95% |
| Same tests, without the React Compiler (temporary config) | 96.96% | 95.74% | 95.39% | 96.89% |

The first row counts the memoization code the compiler generates; the second measures the source as written.

**Stubbed endpoints:** None.

### Quality gates

| Gate | Target | Result | Status |
| ---- | ------ | ------ | ------ |
| E2E smoke tests passing | 100% | 1/1 | PASS |
| All tests passing | >= 80% | 107/107 (100%) | PASS |
| Code coverage | >= 90% | 95% or more on every metric of the source as written; 97.95% of lines with the project configuration | PASS (see the note above on the compiled figures) |

### Acceptance criteria

| Criterion | Covered by | Status |
| --------- | ---------- | ------ |
| `/` shows the landing page; no hello world page, text or test remains | smoke; `git grep -i "hello\|HomePage\|home.title"` has no match | PASS |
| Nine sections; header links and hero buttons scroll to them | smoke, `landing-navigation`, component tests | PASS |
| No source levels, traceability, governing skill or campaign/period filter | `LandingPage/index.spec.tsx` (both languages); review of both locale files | PASS |
| What is not built is marked as planned; no dates, durations or "< 200ms" | component tests, `landing-content`, screenshots | PASS |
| Campaign table and search preview match the SPEC | `landing-content`, domain unit tests; checked against the catalog files | PASS |
| English first; Portuguese translates all copy and survives a reload | `landing-preferences`, same-keys unit test, Portuguese screenshot | PASS |
| First visit follows the system theme; selector works; choice survives a reload | `landing-preferences` | PASS |
| Both languages read correctly (human copy review) | Not covered: human task | NOT VERIFIED |
| Readable on phone and wide screen, both themes, no horizontal page scroll | `landing-layout` (320 to 2560 px), screenshots at 390 and 1280 px | PASS |
| No request to Google Fonts or erebus-api | `landing-content` | PASS |
| `/#roadmap` opens at that section | `landing-navigation` (all four sections; offset under 1 px on the production build) | PASS |
| Footer credits and license; wiki and GitHub links open | `landing-content` (addresses); `curl` returned 200 for the five URLs | PASS |
| `build`, `lint`, `test` and the Cypress smoke succeed | this run | PASS |

## E2E tests written

The SPEC and PLAN name no use cases; these were derived from the acceptance criteria and the PLAN's "Testing approach". All passed.

| Use case | Type | Tests | Spec file |
| -------- | ---- | ----- | --------- |
| Open the home page | Happy path (smoke) | shows the landing page at the home address, without console errors | `smoke/startup.cy.ts` |
| UC1 Go to a section | Happy path | header links; hero buttons | `e2e/landing-navigation.cy.ts` |
| UC2 Open a URL with a hash | Happy path and edge case | each of the four sections; unknown hash opens at the top | `e2e/landing-navigation.cy.ts` |
| UC3 Choose the language | Happy path and edge case | English in a Portuguese browser; Portuguese survives a reload; back to English | `e2e/landing-preferences.cy.ts` |
| UC4 Choose the theme | Happy path and edge case | light and dark system; system change with no choice; choice survives reload; choice kept when system changes | `e2e/landing-preferences.cy.ts` |
| UC3/UC4 Unusable storage | Edge case | invalid JSON; invalid values; blocked storage | `e2e/landing-preferences.cy.ts` |
| UC5 Consult the rules data | Happy path and edge case | campaign table; search preview; preview has no control and is marked planned | `e2e/landing-content.cy.ts` |
| UC6 Sources and credits | Happy path | footer credits and links | `e2e/landing-content.cy.ts` |
| UC7 No third-party data | Happy path | every resource from the own origin; no API call | `e2e/landing-content.cy.ts` |
| UC8 Phone and wide screen | Happy path and edge case | five widths in two language/theme pairs; wide table scrolls inside its container | `e2e/landing-layout.cy.ts` |

### Supporting files

- `tests/cypress/support/pages/LandingPage.ts` - page object, including system theme emulation (Chromium only).

### Setup and configuration changes

`cypress.config.ts` now writes screenshots, videos and downloads under `tests/cypress/`, which is git-ignored (the defaults created an untracked `cypress/` folder). No dependency or script changed.

## Validation of developer tests

No `.only` or `.skip`; tests isolate storage and system theme. Criteria are covered at unit or component level. Minor, for `frontend-developer`: `theme/index.ts` global styles are only partly exercised, and `@vitest/coverage-v8` is not a dev dependency, so the coverage gate cannot be measured by a project script.

## Declared departures from the SPEC and PLAN

| Departure | Judgement |
| --------- | --------- |
| Reworded last paragraph of the Problem section | Accepted: SPEC rule 6 and ADR-001 make the mockup sentence wrong |
| App card says the Model talks to the API | Accepted: it describes the HLD architecture on a card tagged "In construction"; today the app calls no API |
| Immortals / Heroes enhancements show "1 / 20 years" | Accepted: the catalog gives `enhancementPointsRule`, "1 per 20 years of life" |
| "at least N" enemies | Accepted: the catalog gives `initialEnemies.min` |
| Vietnam War among the other settings | Accepted: it is in the catalog |
| Search preview has a Planned tag, without level and period controls | Accepted: SPEC rules 2, 8 and 9 |
| Theme button accessible name includes the target theme | Accepted |
| `src/theme/layout.ts` and test helpers | Accepted |

## Defects found

| ID | Severity | Origin | Description | Steps to reproduce | Expected | Actual | Failing test | Record |
| -- | -------- | ------ | ----------- | ------------------ | -------- | ------ | ------------ | ------ |
| QA-01 | Low | Unrelated (reproduced on `release`); dev server only | The Vite DevTools script (`/__devtools/embedded.js`) raises an unhandled rejection when the browser blocks storage | `npm run dev`; make `window.localStorage` throw; open `/` | No error | Unhandled `SecurityError`. The page works; the production build has no such script | None: the blocked-storage test ignores unhandled rejections with that message | No card or erebus-app issue found; bug card in Backlog suggested, not created |
| QA-02 | Low | Unrelated | Unknown routes show React Router's default error page | Open an unknown path | An app page | Default error page | None | [US-003](https://trello.com/c/yJRUqIOw) |

## Flaky tests

None observed.

## Not tested and risks

- Human copy review of both languages.
- Side-by-side comparison with the rendered mockups: screenshots were checked for layout and content only.
- Firefox, Safari and real mobile devices: only Electron (Chromium) ran.
- Screen reader and full keyboard walkthrough.
- A white or wrong-theme flash before React renders, and preferences across open tabs (both accepted by the PLAN).
- erebus-api and erebus-engine: not touched.

## Commits

- `19bfe1e` - test: add the landing page smoke and E2E tests (US-002) (erebus-app, pushed)

## Version history

| Version | Date | Change |
| ------- | ---- | ------ |
| 01 | 2027-01-01 | Initial report |

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Validation, E2E tests, test runs and report | qa-engineer | claude-sonnet-5-6 | 3,350,188 | 35,777 | 13 min | 1.04 |
| **Total** | | | 3,350,188 | 35,777 | 13 min | 1.04 |

Figures stop when the report was saved; the report commit and the final answer are not included.

**Pricing source:** https://platform.claude.com/docs/en/about-claude/pricing (rates as given to this run): claude-sonnet-5-6, USD per million tokens: input 2, cache write 2.50 (5 min) / 4 (1 h), cache read 0.10, output 10.
