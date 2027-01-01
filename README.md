# ☕🐉 Erebus

> *Hear ye, weary traveler. Sit by the fire, pour yourself a mug of something dark and bitter, and hear of a quest to turn a tabletop rulebook into a game engine.*
>
> *Roll for Caffeine. On a failure, you are not allowed to open a pull request.*

**Erebus** is an ecosystem built around **Sistema Daemon**, a Brazilian tabletop RPG created by Marcelo Del Debbio and published by Daemon Editora. Its superpower is being **classless**: no "you are a Paladin, deal with it". You build a character from any mix of skills, enhancements and traits. A barista-necromancer is a perfectly valid life choice.

This repository is the **grand library** of the kingdom: the shared scrolls (docs), the guild rules ([CLAUDE.md](CLAUDE.md)) and the agent skills. The actual code lives in separate repositories.

---

## 📜 Table of contents

- [The quest](#-the-quest)
- [The three artifacts](#-the-three-artifacts)
- [The map of the realm](#-the-map-of-the-realm)
- [State of the kingdom](#-state-of-the-kingdom)
- [High-Level Designs, in three sips](#-high-level-designs-in-three-sips)
- [Laws carved in stone (ADRs)](#-laws-carved-in-stone-adrs)
- [The guild of agents](#-the-guild-of-agents)
- [Branches, the roads of the realm](#-branches-the-roads-of-the-realm)
- [Bestiary (risks)](#-bestiary-risks)
- [The library](#-the-library)
- [Setting up camp](#-setting-up-camp)
- [Licenses and tributes](#-licenses-and-tributes)
- [Support this project](#-support-this-project)

---

## 🗺️ The quest

Every game master knows this curse: the party finds a strange sword, someone asks what it does, and the session halts for ten minutes while you flip through the sacred tome. Immersion dies. Your coffee goes cold. **A tragedy.**

Meanwhile, most digital RPGs are chained to class-based characters, and a flexible system like Daemon sits mostly unexplored by game developers.

Erebus answers in two phases:

| Phase | The deed | The reward |
|---|---|---|
| **1. The Compendium** | A query API and a client app for weapons, skills, spells and enhancements | Look things up without breaking immersion |
| **2. The Engine** | A C++ rules engine, starting with tools to test its calculations | Developers plug Daemon rules into their own games |

The engine will be released **for free** to the community. The long-term plan is to license and distribute products built on top of it (dragons need gold, developers need coffee beans).

### Heroes we are building for

- 🧙 **Rafael, the apprentice (16):** just joined a Daemon campaign and wants to create a character without drowning in tables and point pools.
- 👑 **Eduardo, the veteran game master (42):** wants to simulate a fight before the session, so it is neither a total party kill nor a nap.
- 🛠️ **Camila, the artificer (38):** game developer looking for a small, reliable engine that does not demand her wedding weekend.

---

## ⚔️ The three artifacts

| Artifact | What it is | Forged with | Repository |
|---|---|---|---|
| 🖥️ **erebus-app** | The tavern: a web compendium, test and combat simulators, conversion calculator | React 19, Vite 8, TypeScript | [ratto/erebus-app](https://github.com/ratto/erebus-app) |
| 🏰 **erebus-api** | The castle: a public REST API over the catalog, and host of the engine | Node.js, TypeScript, Express | [ratto/erebus-api](https://github.com/ratto/erebus-api) |
| 🔥 **erebus-engine** | The forge: every Daemon rule and calculation | C++23, CMake, vcpkg | No source code yet |

---

## 🏔️ The map of the realm

```mermaid
graph LR
    User([Player or game master]) --> App
    CDN[CDN] -. static files .-> App
    subgraph Browser
        App["erebus-app<br/>React, MVVM"]
        LS[("Local storage<br/>preferences, homebrew")]
        App --- LS
    end
    subgraph Process["Single Node.js process"]
        API["erebus-api<br/>Express, MVC + Clean Architecture"]
        ENG["erebus-engine<br/>C++, hexagonal, .node library"]
        API -->|"N-API function call"| ENG
    end
    DB[("SQLite<br/>read-only catalog")]
    App -->|"REST / JSON"| API
    API -->|Knex| DB
```

**Who guards what:**

| Project | Owns | Is forbidden to |
|---|---|---|
| `erebus-app` | UI, search, filter and sort, client cache, custom data | Call the engine or the database directly |
| `erebus-api` | Catalog, input validation, hosting the engine | Implement Daemon rules, or store characters and custom equipment |
| `erebus-engine` | Every Daemon rule and calculation | Read or store catalog data, or know who is hosting it |

### A simulation's journey

1. The app validates your request and sends it to the API.
2. The API reads the needed catalog data from SQLite.
3. The API hands the fully resolved data to the engine, as a native function call.
4. The engine applies the rules and returns the result, along with Domain Events telling the tale of what happened.
5. You receive JSON. You celebrate. You refill your mug.

### The sacred formula

Attribute conversion, recited by the elders around the espresso machine:

```
Y = K × 2^(Attribute / 6)
```

---

## 🕯️ State of the kingdom

Honesty is a lawful good trait, so here it is: **the adventure has just left the tavern.**

| Project | Current state |
|---|---|
| `erebus-app` | Vite + React scaffold. The architecture below is designed, not yet built |
| `erebus-api` | Configuration only, no source files yet |
| `erebus-engine` | Empty scaffold. The forge is cold |
| Documentation | PRD, system design, HLDs and ADRs written |

Everything in the sections below describes **the plan**. The coffee, however, is already real.

---

## 🍵 High-Level Designs, in three sips

### First sip: [erebus-app](docs/hld-erebus-app.md), the tavern

A client-side rendered SPA and the only consumer of the API.

- **Architecture:** MVVM adapted to React. TSX is the View, *Domain Hooks* (such as `useEnhancements`) are the ViewModel, and Axios *Gateways* are the Model. Components and hooks are built as factories.
- **Gear:** React 19 with React Compiler, Vite 8, React Router, styled-components, Redux (theme and language), i18n, Zod, TanStack Query.
- **Behavior:** fetches a whole category once, caches it, then searches, filters and sorts in your browser.
- **Trials:** Vitest beside the code, Cypress with Page Object Model for end-to-end and contract tests.

### Second sip: [erebus-api](docs/hld-erebus-api.md), the castle

The single source of truth for the catalog, and the engine's landlord.

- **Architecture:** MVC + Clean Architecture, wired with InversifyJS. `Controller → Service → Repository` for the catalog, `Controller → Service → Engine Client` for simulations.
- **Vault:** embedded, read-only SQLite through Knex.
- **Catalog:** skills, enhancements, magics, melee weapons, ranged weapons, firearms and defensive equipment.
- **Watchtower:** structured logs, per-endpoint metrics and a trace ID that follows each request into the engine.
- **Gate:** public, no login. Bring your own mug.

### Third sip: [erebus-engine](docs/hld-erebus-engine.md), the forge

A deterministic rules library: same input, same output, even if the GM insists otherwise.

- **Architecture:** Hexagonal (Ports and Adapters). Each platform gets its own adapter: Node today, maybe Unity, Unreal or Switch someday.
- **Domain:** attribute conversion, skill and attribute checks, tactical combat and action-RPG combat.
- **No repositories:** the engine owns no catalog and persists nothing. It receives data, does math, returns results.
- **Trials:** GoogleTest and GMock.
- **Order of battle:** conversion first, then checks, then each combat mode.

The full picture of how they fit together is in the [system design](docs/system-design.md).

### 🎯 The vows (quality targets)

| Vow | Target |
|---|---|
| Response time | p95 < 150 ms (still a hypothesis, not measured) |
| API availability | 98% |
| Tests passing | 100% of E2E smoke tests, at least 80% of all tests |
| Coverage | At least 90% |
| Portability | Engine compiles on Windows first, Linux and macOS later |
| Coffee availability | 100%. This one is non-negotiable |

---

## 🪨 Laws carved in stone (ADRs)

| ADR | The law | The price |
|---|---|---|
| [001](docs/adrs/ADR-001-engine-api-integration-via-native-binding.md) | The engine lives inside the API process (N-API) | A native crash can take the castle down with it |
| [002](docs/adrs/ADR-002-engine-cpp-hexagonal-architecture.md) | C++ with Hexagonal Architecture | More complexity for a single consumer today |
| [003](docs/adrs/ADR-003-sqlite-embedded-catalog-database.md) | Embedded, read-only SQLite | A single API instance |
| [004](docs/adrs/ADR-004-no-server-side-persistence-for-custom-data.md) | No server-side storage of custom data | Your homebrew sword does not follow you across devices |
| [005](docs/adrs/ADR-005-public-api-no-authentication.md) | Public API, no authentication | Exposed to goblins with scripts |
| [006](docs/adrs/ADR-006-api-mvc-clean-architecture-with-di.md) | API uses MVC + Clean Architecture | Differs in style from the engine |
| [007](docs/adrs/ADR-007-app-mvvm-factory-pattern.md) | App uses MVVM with factories | Extra structure to maintain |

When documents disagree, an accepted ADR wins.

---

## 🧙‍♂️ The guild of agents

This project is developed with AI agents (Claude Code), each a specialist with a skill of its own. The human is the Guild Master: they approve, test and hold the keys to production. The agents do not drink the coffee. More for us.

### The main quest line

```mermaid
graph TD
    Start([New increment]) --> BA["1. business-analyst<br/>SPEC.md"]
    BA -->|"card in Backlog"| LE["2. lead-engineer<br/>PLAN.md and branches"]
    LE -->|"card to On Ready"| DEV["3. frontend-developer and backend-developer<br/>in parallel, with git worktree"]
    DEV -->|"card to Doing"| QA["4. qa-engineer<br/>E2E tests and QA report"]
    QA --> QG{"Defect in the<br/>new work?"}
    QG -->|yes| DEV
    QG -->|no| FR{"5. feature-review<br/>clean merge?"}
    FR -->|"yes: card to Done"| Done([Ready for develop])
    FR -->|no| REV["lead-engineer<br/>revised PLAN.md"]
    REV --> DEV
    GD["game-designer"] -.-> BA
    GD -.-> LE
```

### The party

| Skill | Class | Loot dropped |
|---|---|---|
| `business-analyst` | 📣 Bard: interviews you until the story makes sense | `SPEC.md` |
| `lead-engineer` | 🗺️ Strategist: turns the SPEC into a battle plan | `PLAN.md`, diagrams, branches |
| `frontend-developer` | 🎨 Illusionist: React sorcery in `erebus-app` | Code, tests, dev report |
| `backend-developer` | 🛡️ Guardian: TypeScript and Express in `erebus-api` | Code, tests, dev report |
| `qa-engineer` | 🔍 Inquisitor: trusts no one, runs in a fresh agent | E2E tests, QA report |
| `feature-review` | ⚖️ Judge: checks that the branches merge cleanly | Merge review report |

### Side characters

| Skill | When they show up |
|---|---|
| `game-designer` | 📚 The sage of Sistema Daemon, summoned whenever a rule or table is needed |
| `architecture` | 🏛️ When a decision deserves its own ADR |
| `verify` | 🧪 Runs the real application and tries to break it |
| `garbage-collector` | 🧹 Hunts code smells before deployment, and never fixes them itself |

The engine developer has not joined the party yet.

### The bug hunt

Bugs skip the ceremony: `lead-engineer` plans straight from the bug card, the developers fix and test it, `qa-engineer` inspects it, and the human does the rest.

### Every report pays a tax

Project skills (all but `architecture`) record model, tokens, duration and approximate cost in a **Token usage** chapter. Measured numbers only. Inventing token counts is a crime punishable by decaf.

---

## 🛤️ Branches, the roads of the realm

`erebus-app`, `erebus-api` and `erebus-engine` have three main roads: `main` (production), `release` (staging) and `develop` (here be dragons).

| Work | Branch from | Pull request to |
|---|---|---|
| Feature | `release` | `develop` |
| Bug | `main` | `main` |
| Chore, docs, test | `release` | `release` |

This repository has its own path, with `main` as its only main branch: branch from `main`, and at the end of the task the agent opens a PR to `main` for the human to review and merge.

Branch names follow `type/slug` (`feature`, `bugfix`, `chore`, `docs`, `test`), and each project is versioned on its own as `major.minor.patch`.

> ⚠️ **The one commandment:** agents never commit, push or merge directly into `main`, `release` or `develop`. They only open pull requests.

---

## 🐲 Bestiary (risks)

| Monster | Threat | Our weapon |
|---|---|---|
| **The Rulebook Hydra:** implementing every Daemon rule faithfully | Delays and wrong results | Module by module, tests for every official rule, specialist validation |
| **The Segfault Wyrm:** an uncaught C++ exception | The whole API goes down | Catch everything at the native boundary, worker threads as a fallback |
| **The Contract Doppelgänger:** app and API types drift apart | Features fail silently | Cypress contract tests |
| **The Empty Hall:** no developer adopts the engine | The engine gathers dust | Documentation and integration examples |

---

## 📚 The library

| Scroll | What you will find |
|---|---|
| [PRD](docs/prd-erebus-ecosystem.md) | What to build, for whom, and the targets |
| [System design](docs/system-design.md) | How the three projects work together, and the open questions |
| [HLD: app](docs/hld-erebus-app.md) · [HLD: API](docs/hld-erebus-api.md) · [HLD: engine](docs/hld-erebus-engine.md) | How each project is built |
| [ADRs](docs/adrs/) | Why each decision was made |
| [Design system](docs/design%20system/design-system.md) | How it should look |
| [CLAUDE.md](CLAUDE.md) | The guild rules |

The Sistema Daemon rules knowledge base (`docs/sistema daemon/`) is kept **out of version control**, so it will not appear in your clone.

---

## 🏕️ Setting up camp

Clone the library, then place each project inside it (they are independent repositories, not submodules):

```bash
git clone git@github.com:ratto/erebus-project.git
cd erebus-project
git clone git@github.com:ratto/erebus-app.git
git clone git@github.com:ratto/erebus-api.git
```

Light the tavern's fireplace:

```bash
cd erebus-app
npm install
npm run dev       # start the dev server
npm run build     # type-check and build
npm run lint      # inspect your armor
```

There is no root-level build. Brew one cup, then `cd` into a project.

---

## ⚖️ Licenses and tributes

- The code is distributed under the [GNU GPL v2](LICENSE).
- **Daemon System**, RPGQuest and Universe Trevas/Arkanun open content are Copyright © 1998 Daemon Editora, authors Marcelo Del Debbio, Norson Botrel et al. Used under the [Daemon License](DaemonLicense-en.md) ([versão em português](DaemonLicense-pt.md)).

Forged by **Pedro Paixão**, fueled by coffee. ☕

---

## ☕💛 Support this project

If this quest made you smile, or one day saves you from flipping through the sacred tome at 2 a.m., consider buying the maintainer a coffee:

[![Donate with PayPal](https://img.shields.io/badge/PayPal-Donate-blue.svg)](https://www.paypal.com/donate/?hosted_button_id=8RE442ASFC2PS)

A star on GitHub works too: it is free, warms the heart and helps other adventurers find the project.

> *May your rolls be low, your builds be green, and your mug never be empty.*
>
> *(Yes, low. It is a percentile system.)*
