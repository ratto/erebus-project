# System Design: Erebus Ecosystem

Version: 1.0
Date: 2026-12-30
Owner: Pedro Paixão

How `erebus-app`, `erebus-api` and `erebus-engine` work together: requirements, architecture, end-to-end flows, limits and trade-offs. Each project's internal design is in its own HLD.

| Document | Answers |
|---|---|
| [PRD](prd-erebus-ecosystem.md) | What to build, for whom, and the targets |
| This document | How the three projects fit together and where the design stops scaling |
| HLDs: [app](hld-erebus-app.md), [api](hld-erebus-api.md), [engine](hld-erebus-engine.md) | How each project is built internally |
| [ADRs](adrs/) | Why each decision was made, and the alternatives rejected |

If documents disagree, an accepted ADR prevails. Report the divergence to the human and fix the outdated document.

---

## 1. Requirements

### Functional

| Requirement | Projects |
|---|---|
| FR-001 Catalog query | api |
| FR-002 Simulation and calculation (combat, rule tests, conversion) | app, api, engine |
| FR-003 Catalog browsing, search, filter and sort | app, api |
| FR-004 Attribute conversion: `Y = K x 2^(Attribute / 6)` | app, api, engine |
| FR-005 Engine-to-API communication | api, engine |
| FR-006 Character creation, FR-007 custom equipment (Could have) | app |

### Non-functional

| Attribute | Target | Applies to |
|---|---|---|
| Response time | p95 < 150 ms, for queries and simulations | erebus-api, engine time included, client network time excluded |
| Availability | 98% | erebus-api, and therefore erebus-engine |
| Availability | 99.9% | Delivery of the app's static files by the CDN |
| Determinism | Same input, same output | erebus-engine |
| Tests | 100% of E2E smoke tests and at least 80% of all tests passing; at least 90% coverage | All projects |
| Portability | Compiles on Windows; Linux and macOS later | erebus-engine |

The response time target is a hypothesis in the PRD and has not been measured yet.

### Constraints

- The catalog is small and read-only: under 200 items per category.
- The API is public, with no accounts and no personal data.
- Outside the MVP: integrations with Unity, Unreal, Roblox and other platforms.

---

## 2. Architecture

```mermaid
graph LR
    User([Player, game master]) --> App
    CDN[CDN] -. static files .-> App
    subgraph Browser
        App["erebus-app<br/>React, MVVM"]
        LS[("Local storage<br/>preferences, custom data")]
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

| Project | Owns | Must not |
|---|---|---|
| `erebus-app` | UI, client-side search, filter and sort, client cache, custom data in local storage | Call the engine or the database directly |
| `erebus-api` | Catalog, input validation, resolving catalog data for simulations, hosting the engine | Implement Sistema Daemon rules, or store characters or custom equipment |
| `erebus-engine` | All Sistema Daemon rules and calculations | Read or store catalog data, or know its host platform |

There are two boundaries between projects:

1. **App and API:** REST/JSON. Types that cross it have the same name and attributes on both sides, and `qa-engineer` checks them with contract tests.
2. **API and engine:** in-process native calls through the Node Native Adapter. Data arrives at the engine already resolved.

---

## 3. End-to-end flows

### Catalog query (FR-001, FR-003)

1. A Domain Hook asks its Gateway for a category. If TanStack Query has it cached, the flow ends here.
2. The Gateway sends a `GET`. Controller, Service and Repository read SQLite and return the whole category.
3. The app caches the response and does search, filter, sort and pagination locally.

### Simulation or conversion (FR-002, FR-004)

```mermaid
sequenceDiagram
    participant App as erebus-app
    participant API as erebus-api
    participant DB as SQLite
    participant Eng as erebus-engine
    App->>App: Validate payload (Zod)
    App->>API: PUT (JSON)
    API->>API: Validate input, create trace ID
    API->>DB: Read the catalog data needed
    DB-->>API: Catalog data
    API->>Eng: Native call: resolved payload and trace ID
    Eng->>Eng: Validate, apply the rules, emit Domain Events
    Eng-->>API: Result and Domain Events, or controlled error
    API-->>App: JSON result, or error
```

---

## 4. Data

| Data | Source of truth | Lifetime |
|---|---|---|
| Catalog (`Skill`, `Enhancement`, `Magic`, `MeleeWeapon`, `RangedWeapon`, `Firearm`, `DefensiveEquipment`) | SQLite in erebus-api | Changes only with a new version of the API |
| Catalog copy in the app | erebus-api | Volatile cache (TanStack Query) |
| `Character` and simulation payloads | The client that sent them | One request |
| Custom characters and equipment (future) | Client local storage | Until the user clears it; not synchronized between devices |
| UI preferences | Client local or session storage | Until the user clears it |

Catalog entities are flat, with no foreign keys between them. Logs hold metadata and trace IDs, never full simulation payloads (ADR-004).

---

## 5. Scalability

The MVP runs **one erebus-api instance**. The database, the API and the engine scale together or not at all.

| Limit | Why | When it is reached |
|---|---|---|
| No horizontal scaling | The design assumes one instance with an embedded SQLite file | Move the catalog to a networked database (reopens ADR-003) |
| Engine cannot scale alone | It lives in the API process | Isolate it in its own process or service (reopens ADR-001) |
| A long simulation can block other requests | A synchronous native call occupies the Node.js event loop | Run engine calls asynchronously, in worker threads |
| Request bursts reach the API directly | No rate limiting (ADR-005) | Add reactive rate limiting |

What keeps the load low: a small catalog, whole-category responses, client-side filtering and client cache. The API has no cache in this phase; the PRD allows one if it becomes necessary.

---

## 6. Failures

| Failure | Effect | Handling |
|---|---|---|
| C++ exception in the engine | Without containment, the whole API goes down | Caught at the Node Native Adapter; the API's Engine Client is a second layer. Contingency: worker thread or child process |
| Invalid payload | One request fails | Validated in the app (Zod), the API and the engine |
| API unavailable or timeout | No new data in the app | Message and retry; cached data stays available |
| Category or item not found | One request fails | 404, shown as a toast |
| App and API contract mismatch | Silent failure in a feature | Contract tests with Cypress |
| Node.js version change breaks the native library | The engine doesn't load | Pin and test the Node.js and N-API versions |

---

## 7. Security and observability

- **Access:** public API, no authentication. CORS restricts browsers only; other clients can call the API freely. This risk is accepted (ADR-005).
- **Transport:** HTTPS is not mandatory yet. It should be decided before production.
- **Tracing:** erebus-api creates a trace ID per request and passes it to the engine, whose Domain Events carry it.
- **Logs and metrics:** structured logs per request and per engine call; latency and error rate per endpoint; duration and error rate of engine calls. The app and the engine have no logging of their own in the MVP.

---

## 8. Deployment

- `erebus-app`: static files on a CDN.
- `erebus-api`: one Node.js process that includes the SQLite file and the engine's `.node` library. The library must be compiled for the server's operating system and Node.js version.
- **Hosting is undecided** (Netlify, Hostinger or AWS). It must support a long-lived Node.js process, native libraries and a local SQLite file. Confirm these three points before choosing.
- Each project is versioned and released independently. A contract change must be planned across the projects it affects. The branch flow is in `CLAUDE.md`.

---

## 9. Decisions and trade-offs

| Decision | Gains | Costs | ADR |
|---|---|---|---|
| Engine embedded through N-API | No network hop, one process to operate | A native crash can bring the API down; no independent scaling | [001](adrs/ADR-001-engine-api-integration-via-native-binding.md) |
| Engine in C++, hexagonal | Portable to other game platforms | More complexity, with a single consumer today | [002](adrs/ADR-002-engine-cpp-hexagonal-architecture.md) |
| Embedded, read-only SQLite | No database to operate | Single instance | [003](adrs/ADR-003-sqlite-embedded-catalog-database.md) |
| No server-side custom data | No accounts, stateless API | No synchronization between devices | [004](adrs/ADR-004-no-server-side-persistence-for-custom-data.md) |
| Public API | No barrier for the community | Exposed to abuse | [005](adrs/ADR-005-public-api-no-authentication.md) |
| API in MVC + Clean Architecture | Testable, familiar | Different style from the engine | [006](adrs/ADR-006-api-mvc-clean-architecture-with-di.md) |
| App in MVVM with factories | API can be mocked at the Gateways | Extra structure to maintain | [007](adrs/ADR-007-app-mvvm-factory-pattern.md) |
| API documented by an OpenAPI document in TypeScript | Typed, public, checked against the routes by a test | Schemas repeat the DTOs by hand | [008](adrs/ADR-008-api-openapi-document-in-typescript.md) |

ADRs 001, 003, 004 and 005 depend on each other. Accounts or server-side characters would reopen 003, 004 and 005 together; more than one API instance would reopen 001 and 003.

---

## 10. Open questions

| Question | Affects |
|---|---|
| Must simulation results be kept for audit? The engine HLD expects the API to store them, which ADR-004 forbids | api, engine |
| Does `CharactersGateway` need a `GET`, if the server stores no characters? | app, api |
| Is a combat simulation one stateless call or a session with several calls? A session would need state between requests | api, engine |
| Where will the app and the API be hosted, and is HTTPS mandatory? | app, api |
| Which routes and payloads do the simulation and conversion endpoints use? | app, api, engine |
