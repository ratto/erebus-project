# Development Report: Landing Page

**Card:** US-002 · **Slug:** us-002-landing-page · **Branch:** feature/us-002-landing-page
**Sub-project:** erebus-app
**Date:** 2027-01-01
**Plan:** [PLAN.md](../../user%20stories/us-002-landing-page/PLAN.md)

## Summary

The hello world of erebus-app was replaced by the landing page at `/`, following the two landing mockups for layout, colors and typography and the SPEC and PLAN for content. The Codex tokens are CSS custom properties switched by `data-theme`, the typefaces are self-hosted, all copy exists in English and Brazilian Portuguese, and the language and theme choices are persisted. Commit 0ae194e in erebus-app, pushed. Verification: [health-check-202701011106.md](../general/health-check-202701011106.md).

## Scope implemented

- [x] `/` shows the landing page; no hello world page, text or test remains
- [x] The nine sections exist; header links and hero buttons scroll to them
- [x] No source levels, traceability claims, governing-skill field or campaign/period filter
- [x] What is not built is marked as planned or in construction (the highlights say "planned", "target" and "goal" in their labels); no dates, durations or "< 200ms"
- [x] Campaign table and search preview match the SPEC values
- [x] English first; Portuguese translates the copy and survives a reload
- [x] First visit follows the system theme; the choice survives a reload
- [ ] Both languages read correctly (human copy review)
- [x] Readable from 320 to 2560 px, both themes, without horizontal page scroll
- [x] No request to Google Fonts or erebus-api
- [x] A URL with a section hash opens at that section
- [x] Footer credits, license and links (URLs checked, not followed)
- [ ] `npm run build`, `lint` and `test` succeed (done); the Cypress smoke test is still to be written by qa-engineer

## Architecture notes

Views are one component per section (`components/landing/`) composed by `LandingPage`. The ViewModel is four hooks: theme preference, language preference, document preferences and hash scroll. The Model has no Gateway: game values are typed constants in `domain/content/`, preference types and their Zod schema are in `domain/preferences/`. The HTTP client, TanStack Query client and `.env.example` are kept, as planned.

The API overview band redefines the color variables locally, so the shared heading and status tag work inside it without extra props.

## Files changed

### Added

- `src/domain/content/`, `src/domain/preferences/`: page data, preference types and schema
- `src/store/preferences/storage.ts`: reading and writing `localStorage`
- `src/hooks/{themePreference,languagePreference,documentPreferences,hashScroll}/`
- `src/components/general/{DocumentPreferences,SectionHeading,StatusTag,ThemeSelector,LanguageSelector}/`
- `src/components/landing/` (ten sections) and `src/components/pages/LandingPage/`
- `src/theme/{tokens.ts,fonts.ts,layout.ts}`, `src/i18n/locales/pt-BR.json`
- `src/test/{matchMedia.ts,memoryStorage.ts,renderWithProviders.tsx}`: test helpers

### Modified

- `src/store/`, `src/theme/`, `src/i18n/`, `AppProviders`, `router`, `main.tsx`, `src/test/setup.ts`
- `index.html` (title, description, color scheme), `README.md`, `package.json` (three Fontsource packages)

### Deleted

- `src/components/pages/HomePage/`, `src/hooks/hello/`, `tests/cypress/smoke/startup.cy.ts`, `tests/cypress/support/pages/HomePage.ts`

## Deviations from the PLAN

1. Problem section, last paragraph: the mockup says the engine will consume the same contracts. SPEC rule 6 and ADR-001 say it does not use the REST endpoints, so the copy now says "before the engine depends on that same data".
2. erebus-app card: the mockup says the Model is the types coming from the API. The copy says the Model talks to the API, as in the HLD and ADR-007.
3. Immortals / Heroes enhancement points show "1 / 20 years" instead of "—": the catalog gives a rule, not a missing value (SPEC rule 10). `CampaignType` has an extra `yearsPerEnhancementPoint` field for it.
4. Enemies show "at least N" for every type (the catalog `initialEnemies.min`), instead of the mixed wording of the mockup.
5. The note on other settings also lists the Vietnam War, which the catalog includes.
6. The level and period controls of the mockup's search preview were left out (SPEC rules 8 and 9). The preview has a "planned" tag besides its "static preview" title.
7. The theme button's accessible name is the visible text followed by the target theme, so it keeps the visible label.
8. Small files not listed in the PLAN: `src/theme/layout.ts` (shared styles) and the test helpers.

## Library/API references consulted

None.

## Tests

### Unit tests

- `src/domain/`: constants against the SPEC and catalog values, preference schema
- `src/store/preferences/`: slice, persistence, empty, invalid, unavailable and blocked storage
- `src/hooks/`: system theme and its changes, explicit choice, language, document attributes, hash
- `src/i18n/`: same keys in both locale files; `src/theme/`: CSS variables

### Component tests

- `index.spec.tsx` beside every component: content in both languages, selectors calling their hooks, stored preferences at startup, landmarks, and no removed promise in the page text

### Results

```
 Test Files  31 passed (31)
      Tests  72 passed (72)
```

`npm run lint`: no findings. `npm run build`: succeeds, JavaScript bundle 552.07 kB (175.66 kB gzip). Baseline before the story: 6 tests passing.

> End-to-end (E2E) tests are explicitly out of scope for this report - none were written.

## Known limitations / follow-ups

- The build now warns that the chunk is over 500 kB (release: 450.34 kB, 144.85 kB gzip). No code splitting was added: the app has one page.
- `npm run e2e` has no spec until qa-engineer writes the smoke test and page object.
- Unknown routes show the React Router default error page, as before this story: https://trello.com/c/yJRUqIOw (Backlog).
- On a direct load with a section hash, the section can sit a few pixels above the top, because the web fonts load after the scroll.
- The preference is not synchronized between open tabs.

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Reading, implementation and tests | frontend-developer | claude-sonnet-5-6 | 950,884 | 54,497 | 6.6 min | 1.08 |
| Verification (measured up to the writing of the health check report) | verify | claude-sonnet-5-6 | 4,610,964 | 18,321 | 4.8 min | 0.75 |
| **Total** | | | 5,561,848 | 72,818 | 11.4 min | 1.83 |

The figures stop when the reports were written; the commits and the final answer are not included.

**Pricing source:** https://platform.claude.com/docs/en/about-claude/pricing (rates as given to this run): claude-sonnet-5-6, USD per million tokens: input 2, cache write 2.50 (5 min) / 4 (1 h), cache read 0.10, output 10.
