# PLAN: Landing Page

**Card:** US-002 · **Slug:** us-002-landing-page · **Branch:** feature/us-002-landing-page
**Status:** Draft
**Version:** 01
**Date:** 2027-01-01
**Source:** [SPEC.md](SPEC.md)

## Summary

Replace the erebus-app "hello world" with the landing page at `/`, following the two landing mockups for
layout, colors and typography, and the SPEC for content. Only erebus-app changes. The work adds the Codex
theme as CSS custom properties switched by `data-theme`, self-hosted typefaces, English and Brazilian
Portuguese translations, and two persisted preferences (theme and language). The page has no server data and
calls no API.

## Sub-projects involved

- [x] erebus-app
- [ ] erebus-api
- [ ] erebus-engine

## Branches

| Repository | Branch | Base | Worktree needed |
| ---------- | ------ | ---- | --------------- |
| erebus-project | feature/us-002-landing-page | main | yes: already at `../erebus-worktrees/us-002-landing-page/erebus-project` |
| erebus-app | feature/us-002-landing-page | release | yes: `../erebus-worktrees/us-002-landing-page/erebus-app`, so the main checkout stays on `release` |

The app PR goes to `develop`. The erebus-project PR goes to `stage`.

## Diagrams

- [component-diagram.svg](component-diagram.svg): components, hooks, store and content of the page.
- [sequence-preferences.svg](sequence-preferences.svg): first visit and change of theme or language.

---

## Block: erebus-app

### Description

The landing page is a static, client-rendered page. Per ADR-007, Views render it, Domain Hooks own the only
logic there is (preferences and scrolling to a section) and the game values live as typed constants in the
domain layer. There is no Gateway. The HTTP client, the TanStack Query client and `.env.example` stay: they
have no consumer after this story, but they are the foundation of the HLD for the search story.

### Technical details

**Theme**

- The tokens of `design-system.md` v1.1 become CSS custom properties, under `:root[data-theme='light']` and
  `:root[data-theme='dark']` in `GlobalStyle`.
- The styled-components theme keeps a single object whose values are `var(--color-…)`. Components read
  `theme.colors.*`, and switching themes changes one attribute on `<html>`, without a new theme object.
- The API overview is an inverted band, dark in both themes, with its own `band*` tokens. Its accent text is
  `#E0563B` in both themes: the light mockup uses `#C43A22`, which gives 3.74:1 at 11px, below the 4.5:1 of
  the design system.
- Form rules: no radius, no shadow, no gradient. Serif only from 26px up.

**Typefaces**

- Self-hosted with `@fontsource/eb-garamond` (400, 500), `@fontsource/alegreya-sans` (400, 400 italic, 500,
  700) and `@fontsource/ibm-plex-mono` (400, 500), all OFL-1.1. No request goes to Google Fonts. Add them with
  `npm install`.

**Preferences**

- State: `language: 'en' | 'pt-BR'` (default `en`) and `themeChoice: 'light' | 'dark' | null` (default
  `null`).
- While `themeChoice` is `null` the effective theme follows `prefers-color-scheme`, including later changes of
  the system. The selector stores the opposite of the effective theme.
- Persisted in `localStorage` under `erebus.preferences`, validated with Zod when read. Missing, invalid or
  unavailable storage falls back to the defaults without an error.
- The storage is a parameter of `createAppStore`, so tests do not depend on the global `localStorage` (Node 26
  has its own, which differs from the one of jsdom).
- The document follows the state: `data-theme` and `lang` on `<html>`, the language of i18next and the title.
  Attributes are set in a layout effect, before the first paint.
- `index.html` declares `<meta name="color-scheme" content="light dark">`, so a dark system does not get a
  white flash before React renders. Nothing else is done about the flash.

**Navigation**

- Sections have the ids `service`, `campaigns`, `roadmap` and `api`. Header links and hero buttons are plain
  anchors.
- `useHashScroll` scrolls to the section of the URL on the first render, because the element does not exist
  when the browser first looks for the hash.

**Layout and accessibility**

- Port spacing, sizes and colors from the mockups, replacing literal colors with tokens.
- One `h1`, one `h2` per section, `header`, `nav`, `main` and `footer` landmarks, real `table` elements.
- The campaign table and the search preview scroll inside their own container. The page never scrolls
  horizontally.
- The search preview controls are not interactive and are hidden from assistive technology
  (`aria-hidden`), without being focusable. The table stays readable.
- External links use `rel="noreferrer"`.
- The Vite favicon stays: logo and iconography are out of scope.

### Content rules

- Nothing mentions source levels, traceability, a governing skill or a campaign or period filter.
- Every part that does not exist yet carries the `StatusTag` (`Planned` / `Planejado`, or `In construction` /
  `Em construção`).
- Where this table has no entry, the Portuguese text is the one of the mockup, and the developer writes the
  English translation. Titles of Daemon books and settings are not translated.
- Both locale files have exactly the same keys (a test checks it).

| Place | pt-BR | en |
| ----- | ----- | -- |
| Hero tag | Em construção | In construction |
| Hero summary | Erebus quer levar as tabelas do Sistema Daemon para o mundo digital: armas, proteções, perícias, aprimoramentos e magias servidos por uma API e navegáveis em segundos. | Erebus aims to bring the Sistema Daemon tables to the digital world: weapons, protections, skills, enhancements and spells, served by an API and browsable in seconds. |
| Second hero button | ROTEIRO | ROADMAP |
| Highlight 1 | Categorias planejadas no catálogo · **7** · armas brancas · à distância · de fogo · proteções · perícias · aprimoramentos · magias | Planned catalog categories · **7** · melee · ranged · firearms · protections · skills · enhancements · spells |
| Highlight 2 | Meta de resposta · **< 150 ms** · p95, SQLite embutido | Response target · **< 150 ms** · p95, embedded SQLite |
| Highlight 3 | Meta de cobertura · **100%** · dos itens do Módulo Básico | Coverage goal · **100%** · of the Basic Module items |
| Problem, second paragraph | Não existe uma fonte única, versionada e consultável por programa. O material está espalhado entre manual, netbooks, wiki oficial e comunidade. | There is no single, versioned source that a program can query. The material is spread across the manual, netbooks, the official wiki and the community. |
| Service intro | Somente leitura por decisão de escopo: nada de cadastro em runtime nem autenticação. Simulações e cálculos de regras chegam com o motor. | Read-only by design: no runtime editing and no authentication. Rule simulations and calculations arrive with the engine. |
| erebus-api card (tag: in construction) | Node.js + Express + TypeScript sobre SQLite, em MVC com Clean Architecture. | Node.js + Express + TypeScript on SQLite, in MVC with Clean Architecture. |
| erebus-engine card (tag: planned) | C++ em arquitetura hexagonal. Vai rodar dentro do processo da API, por ligação nativa, recebendo dela os dados de que precisa. | C++ in a hexagonal architecture. It will run inside the API process, through a native binding, receiving from it the data it needs. |
| Search preview title | COMO VAI SE PARECER UMA BUSCA · PRÉVIA ESTÁTICA | WHAT A SEARCH WILL LOOK LIKE · STATIC PREVIEW |
| Campaigns heading | Cada campanha, um orçamento. | Every campaign has its budget. |
| Campaigns intro | O tipo de campanha define os pontos de atributo, de aprimoramento e de perícia com que um personagem começa, e quantos inimigos ele carrega. | The campaign type sets the attribute, enhancement and skill points a character starts with, and how many enemies they carry. |
| Roadmap heading | Primeiro os dados, depois o motor. | Data first, then the engine. |
| Roadmap, Phase 1 (in construction) | Serviço de consulta: base de dados, endpoints do catálogo, telas de busca e publicação. | Query service: database, catalog endpoints, search screens and publication. |
| Roadmap, Phase 2 (planned) | Motor de regras, com ferramentas para testar os cálculos. | Rules engine, with tools to test its calculations. |
| Roadmap, after the MVP (planned) | Integrações com motores de jogo externos. | Integrations with external game engines. |
| API eyebrow (tag: planned) | API | API |
| API intro | Endpoints convencionais e sem esperteza, para que qualquer cliente reutilize o mesmo contrato. Erro em formato padronizado: 404 para id inexistente, 400 para parâmetro inválido. | Plain, conventional endpoints, so that any client reuses the same contract. Standard error format: 404 for an unknown id, 400 for an invalid parameter. |
| API note | Rotas ilustrativas, sujeitas a mudança. … e /:id em cada uma. | Illustrative routes, subject to change. … and /:id on each of them. |
| Footer credits | Sistema Daemon, conteúdo aberto © 1998 Daemon Editora. Autores: Marcelo Del Debbio, Norson Botrel et al. Usado sob a Licença Daemon. | Sistema Daemon, open content © 1998 Daemon Editora. Authors: Marcelo Del Debbio, Norson Botrel et al. Used under the Daemon License. |

**Page data**

- API routes (no query parameters): `/melee-weapons`, `/ranged-weapons`, `/firearms`, `/protections`,
  `/skills`, `/enhancements`, `/spells`. They are illustrative and create no contract.
- Search preview columns: weapon, damage, initiative, range. Rows and values: the table of rule 11 of the
  SPEC. No range is shown as `—`, and a range as `15 m / 30 m`.
- Campaign table: rule 10 of the SPEC. Missing values show `—`, including the examples of Espionage /
  Heroic. The note below lists the other settings.
- Header links: Service, Campaigns, Roadmap, API.
- Footer links: <https://wiki.daemon.com.br> and the four repositories under <https://github.com/ratto>.

### Code to be written

```
src/domain/content/campaignTypes.ts   -> interface CampaignType { id; attributePoints; attributeRange: [number, number];
                                           enhancementPoints: number | null; maxSkillPoints: number | null;
                                           minEnemies: number; examples: readonly string[] }
                                         CAMPAIGN_TYPES (ids of characters/campaign-types, without other-settings)
src/domain/content/previewWeapons.ts  -> interface PreviewWeapon { id; damage: string; initiative: number;
                                           range: { normal: number; maximum: number } | null }
                                         PREVIEW_WEAPONS
src/domain/content/plannedRoutes.ts   -> PLANNED_ROUTES: readonly string[]
src/domain/content/externalLinks.ts   -> DAEMON_WIKI_URL, REPOSITORIES: readonly { name; url }[]
src/domain/content/*.test.ts          -> values match the SPEC tables

src/domain/preferences/index.ts       -> type Language = 'en' | 'pt-BR'; type ThemeMode = 'light' | 'dark'
                                         interface Preferences { language; themeChoice: ThemeMode | null }
                                         preferencesSchema (Zod), DEFAULT_PREFERENCES
src/store/preferences/index.ts        -> slice with languageChanged(Language), themeChosen(ThemeMode)
src/store/preferences/storage.ts      -> loadPreferences(storage?: Storage): Preferences
                                         savePreferences(preferences, storage?: Storage): void
src/store/index.ts                    -> createAppStore(storage?: Storage): preloads and saves preferences

src/hooks/themePreference/index.ts    -> useThemePreference(): Readonly<{ theme: ThemeMode; toggleTheme(): void }>
src/hooks/languagePreference/index.ts -> useLanguagePreference(): Readonly<{ language: Language;
                                           selectLanguage(language: Language): void }>
src/hooks/documentPreferences/index.ts -> useDocumentPreferences(): void   // data-theme, lang, i18next, title
src/hooks/hashScroll/index.ts         -> useHashScroll(): void

src/theme/index.ts                    -> defaultTheme (var() values), GlobalStyle (tokens, base, links)
src/theme/tokens.ts                   -> LIGHT_TOKENS, DARK_TOKENS, BAND_TOKENS
src/theme/fonts.ts                    -> @fontsource imports, imported by main.tsx
src/theme/styled.d.ts                 -> DefaultTheme with the color and font tokens

src/i18n/index.ts                     -> createI18n(language: Language): i18n
src/i18n/locales/en.json, pt-BR.json

src/components/general/AppProviders   -> creates i18n with the stored language, renders DocumentPreferences
src/components/general/DocumentPreferences -> calls useDocumentPreferences, renders nothing
src/components/general/SectionHeading -> eyebrow, h2 and optional tag
src/components/general/StatusTag      -> status: 'planned' | 'inConstruction'
src/components/general/ThemeSelector  -> mono button "THEME · LIGHT", aria-label with the target theme
src/components/general/LanguageSelector -> "EN" and "PT-BR" buttons with aria-pressed
src/components/pages/LandingPage      -> composes the sections, calls useHashScroll
src/components/landing/SiteHeader
src/components/landing/HeroSection
src/components/landing/HighlightsPanel
src/components/landing/ProblemSection
src/components/landing/ServiceSection
src/components/landing/SearchPreview
src/components/landing/CampaignTypesSection
src/components/landing/RoadmapSection
src/components/landing/ApiOverviewSection
src/components/landing/SiteFooter
   each folder: index.tsx and index.spec.tsx

src/router/index.ts                   -> '/' renders LandingPage
src/test/setup.ts                     -> window.matchMedia stub
index.html                            -> title "Project Erebus", description, color-scheme
README.md                             -> new structure, no mention of the hello world
```

**To delete:** `src/components/pages/HomePage/`, `src/hooks/hello/`, the `home.title` key,
`tests/cypress/smoke/startup.cy.ts` and `tests/cypress/support/pages/HomePage.ts`. The developer deletes the
two Cypress files because they test the hello world. `qa-engineer` writes the new smoke test and page object.

**Test hooks (`data-cy`), shared by developer and QA:** `hero-title`, `theme-selector`, `language-en`,
`language-pt-br`, `nav-service`, `nav-campaigns`, `nav-roadmap`, `nav-api`, `campaign-table`,
`search-preview`, `site-footer`.

### Files/areas this block touches

- `src/`, `tests/cypress/`, `index.html`, `package.json`, `README.md`

---

## Cross-project conflict risk

N/A, single sub-project.

- **Shared contracts that must be agreed before parallel work starts:** none between projects. The `data-cy`
  list above is the agreement with `qa-engineer`.
- **Blocks expected to touch overlapping files/areas:** none identified. One `frontend-developer`.
- **Suggested sequencing/sync points:** preferences and theme first, then the sections, then the removal of
  the hello world.

## App and API contract

N/A: the page does not call erebus-api.

## Testing approach

- **Unit (Vitest):** preference schema and storage (empty, invalid, unavailable), slice, the four hooks
  (system theme, change of system theme, explicit choice, hash), content constants against the SPEC, equal
  keys in both locale files.
- **Component (Vitest):** each section renders its content in both languages where it has data; selectors call
  their hooks; no text of the page matches the removed promises.
- **E2E (Cypress, `qa-engineer`):** smoke of `/`; anchors; language and theme persist across a reload; system
  theme on the first visit; links of the footer; no horizontal scroll at a phone width.
- **Manual:** copy review in both languages, and visual comparison with the two mockups.
- No contract test: there is no API call.

## Open technical questions

- None. The catalog categories announced are the seven of the app HLD, as the SPEC says while its open
  question is not decided.

## Version history

| Version | Date | Change | Merge review report |
| ------- | ---- | ------ | ------------------- |
| 01 | 2027-01-01 | Initial plan | n/a |

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Interview, PLAN, diagrams, branch and card | lead-engineer | claude-sonnet-5-6 | 1,952,588 | 25,258 | 5 min (includes waiting for answers) | 0.65 |
| **Total** | | | 1,952,588 | 25,258 | 5 min | 0.65 |

**Pricing source:** https://platform.claude.com/docs/en/about-claude/pricing (read 2027-01-01): claude-sonnet-5-6 at USD 2 input, 2.50 / 4 cache write (5 min / 1 h), 0.10 cache read, 10 output per million tokens.
