# SPEC: Landing Page

**Card:** US-002 · **Slug:** us-002-landing-page · **Branch:** feature/us-002-landing-page
**Status:** Draft
**Date:** 2027-01-01

## User Story

As a visitor of Project Erebus (a Sistema Daemon player or game master, or a game developer),
I want a landing page that presents the project, what it will offer and what stage it is in,
so that I can understand what Erebus is and where to follow it, without reading its internal documents.

## Business context

erebus-app currently opens on the "hello world" page delivered by US-001: the product has no public face.
The landing page is its first feature and its showcase. It presents the whole ecosystem (the app, the API
and the future engine), in the "Codex" visual identity chosen in
[design-system.md](<../../design system/design-system.md>).

It speaks to the three proto-personas of the [PRD](../../prd-erebus-ecosystem.md): the beginner player and
the game master, who need to look rules up quickly, and the game developer looking for a reliable engine.

**Design sources** (`docs/design system/`):

- `design-system.md` (v1.1): tokens, typography, form rules.
- `Erebus Landing.dc.html` and `Erebus Landing Dark.dc.html`: layout and draft copy of the page in the light and dark themes.

The mockups give the layout, the colors and the typography, and prevail over `design-system.md` on those
(decided 2027-01-01; the document was updated to match, Emenda 3). Their copy is not final: where it
conflicts with this SPEC, this SPEC wins.

## Goal and success criteria

- A visitor understands what Erebus is, who it is for, what it will offer and its current stage.
- Nothing on the page presents as available something that does not exist yet.
- The page is available in English and Brazilian Portuguese, in the light and dark themes.
- erebus-app keeps no trace of the "hello world".

## Scope

### In scope

- The landing page as the home page of erebus-app (route `/`), replacing the "hello world".
- Page sections:
  1. Header: project name, links to the sections, language selector and theme selector.
  2. Hero: headline, summary and buttons that scroll to sections.
  3. Highlights: three key facts about the catalog.
  4. The problem.
  5. The service: erebus-api, erebus-app and erebus-engine, plus a static preview of a search.
  6. Campaign types.
  7. Roadmap.
  8. API overview.
  9. Footer: project summary, credits, license and external links.
- The visual foundation of the Codex design system that the page needs (tokens of both themes and typefaces).
- English and Brazilian Portuguese versions of all the copy.
- Light and dark themes.
- Layout that works from mobile to wide desktop screens.
- Removal of the "hello world" from erebus-app: page, text, tests and everything that exists only for it.

### Out of scope

- The mockup sections "Proveniência" (source levels) and "Taxonomia" (weapon taxonomy).
- The search screen (`Erebus Busca*.dc.html`), any working search or filter, and any catalog data served by the API.
- Any change to erebus-api, including `GET /api/hello`.
- Hosting and deployment.
- Logo, illustrations and iconography.

## Business rules

### Truthfulness of the content

1. The copy follows the PRD, the HLDs and the ADRs, not the mockup, where they differ.
2. What does not exist yet is visibly marked as planned or in construction. Today no catalog feature exists.
3. The roadmap shows phases and their status, **without dates or durations**: Phase 1, the query service
   (erebus-api and erebus-app); Phase 2, the rules engine (erebus-engine). Integrations with external game
   engines come after the MVP. The "11 weeks" button and heading are removed.
4. The response time is presented as a target: p95 under 150 ms (PRD). The "< 200ms" of the mockup is wrong.
5. The catalog coverage is presented as a goal (all the items of the base rulebook), not as an achievement.
   The "100% traceable records" highlight is removed.
6. The engine is described as embedded in the API process through a native binding
   ([ADR-001](../../adrs/ADR-001-engine-api-integration-via-native-binding.md)). The mockup says it will
   consume the REST endpoints, which is wrong.
7. The API overview shows what is planned to be queryable, marked as planned and subject to change. It shows
   no filter parameters, because filtering happens in the app (PRD, FR-001 and FR-003).

### Removed promises

8. The page does not mention source levels (N1 to N4), the traceability of records or a field for the skill
   that governs a weapon. None of them is in the PRD or the ADRs. This covers every place of the mockup, not
   only the two removed sections: navigation, hero, highlights, problem, search preview, API overview,
   roadmap and footer.
9. For the same reason, the page does not promise filtering by campaign type or by period. The campaign types
   section presents the rules data only.

### Sistema Daemon data

10. The campaign types table follows `characters/campaign-types`, ids `realistic-terror`,
    `adventure-fantasy`, `medieval-horror`, `espionage-heroic`, `immortals-heroes` and `other-settings`
    (manual section "Tipos de Campanha"). "Contemporary" is the setting of Espionage / Heroic, not an example
    title: the catalog gives no examples for it.
11. The search preview is static, labelled as a preview, and uses only real catalog values. The values of the
    mockup are wrong and are replaced by these, from `equipment/melee-weapons` (manual section "Armas Brancas
    e de Arremesso"):

    | id | Name (pt) | Damage | Initiative | Range (normal / maximum) |
    | -- | --------- | ------ | ---------- | ------------------------ |
    | `long-sword` | Espada Longa | 1d10 | -5 | none |
    | `rapier` | Florete | 1d6+2 | -3 | none |
    | `military-axe` | Machado Militar | 1d6+2 | -7 | none |
    | `hunting-spear` | Lança de Caça | 1d6 | -6 | 15 m / 30 m |

    Bows and crossbows are left out of the preview because of the divergence `ranged-initiative-dual-value`.
12. In English, game terms use the English names of the catalog. Titles of Daemon books and settings stay in
    Portuguese.

### Language and theme

13. The visitor switches between English and Brazilian Portuguese in the header. The first visit is in
    English, and the choice is remembered.
14. The visitor switches between light and dark in the header. The first visit follows the operating system,
    and the choice is remembered.

### Credits, license and links

15. The footer credits the open content of Sistema Daemon: Copyright (C) 1998, Daemon Editora, authors Marcelo
    Del Debbio, Norson Botrel et al., under the Daemon License, with a link to <https://wiki.daemon.com.br>
    (see [DaemonLicense-en.md](../../../DaemonLicense-en.md)).
16. The page links to the public GitHub repositories of the project: `ratto/erebus-project`,
    `ratto/erebus-app`, `ratto/erebus-api` and `ratto/erebus-engine`.
17. No art or visual identity from Daemon Editora publications is reproduced (design system, section 5).

## Dependencies and risks

- **Dependencies:**
  - US-001 (development environment), merged.
  - [ADR-007](../../adrs/ADR-007-app-mvvm-factory-pattern.md) and the [app HLD](../../hld-erebus-app.md).
  - No dependency on erebus-api or erebus-engine: the page has no server data.
- **Risks:**
  - **License:** the Daemon License requires citing the original sources, and allows the name "Sistema Daemon"
    only for derived works substantially compatible with its rules.
  - **Outdated content:** a showcase ages as the project advances. Each delivery that changes the project's
    stage has to update the page.
  - **Privacy:** the mockups load the typefaces from Google Fonts, which exposes the visitor's IP address to a
    third party. The PRD assumes no personal data is collected. The PLAN decides how to serve the fonts.

## Open questions

- **Catalog categories:** the PRD lists weapons, skills, spells and upgrades; the HLDs also list defensive
  equipment. The Basic Module has no spell list. Which categories does the page announce? Until decided, it
  announces those of the app HLD, all marked as planned.
- **Route names:** no HLD or ADR names the catalog routes, so the ones in the mockup are not a contract. The
  PLAN decides whether the API overview shows resource names or paths.
- **Design system and PRD:** `design-system.md` cites documents that are not in this repository (a "PRD Fase
  1" and a weapon taxonomy ADR) and defines source levels and the governing skill field. Should they enter the
  PRD and the ADRs?
- **Foundation without consumers:** removing the "hello world" may leave shared parts of US-001 unused (such
  as the HTTP client). The PLAN decides what stays.

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Interview, SPEC and card | business-analyst | claude-sonnet-5-6 | 2,318,497 | 24,487 | 8 min (includes waiting for answers) | 0.95 |
| Pricing lookup | web-fetch agent | claude-haiku-5-5 | 28,708 | 1,333 | 7 s | 0.00 |
| Pricing lookup | web-fetch agent | claude-haiku-5-5 | 28,575 | 878 | 4 s | 0.00 |
| Revision: design system aligned to the mockups (measured since the previous row) | business-analyst | claude-sonnet-5-6 | 953,964 | 8,625 | Not available | 0.27 |
| **Total** | | | 3,329,744 | 35,323 | Not available | 1.23 |

**Pricing source:** https://platform.claude.com/docs/en/about-claude/pricing (read 2027-01-01). USD per million tokens, as input / 5 min cache write / 1 h cache write / cache read / output: claude-sonnet-5-6 2 / 2.50 / 4 / 0.10 / 10; claude-haiku-5-5 0.10 / 0.125 / 0.20 / 0.01 / 0.50.
