### HLD: Erebus App (Frontend Client)

Version: 1.2 (updated 2026-12-31)
Date: 2026-12-13
Owner: Pedro Paixão

---

### Technical Objective
Deliver a client-side rendered SPA (React 19 + Vite + TypeScript) that acts as the exclusive consumer of the erebus-api, providing a unified digital compendium for the Sistema Daemon RPG (official and unofficial data), along with test/check simulators, combat simulation, and a conversion-factor calculator. The module addresses a greenfield gap: there is currently no structured client, and unofficial rule data is scattered across multiple external web sources; this app consolidates that data into a single compendium backed by the erebus-api as the source of truth.

Dependencies on other systems
- erebus-api (REST backend, source of truth for all domain entities; currently scaffolding only)
- No direct dependency on erebus-engine or external third-party data sources; all data access is centralized through erebus-api

---

### General Architecture
Client-side rendered SPA following an MVVM pattern adapted to React: the View is the TSX markup of each component, the ViewModel is the reactive layer implemented as "Domain Hooks" (e.g. `useEnhancements`) plus domain entities mirroring the server's types, and the Model is the framework-agnostic outer layer containing the Gateways (Axios clients) that call erebus-api. Every component and hook is implemented as a factory, exposing readonly state and/or methods as a contract consumed by other factories. Flow: `View <-> ViewModel <-> Model <-> erebus-api`.

Deployment Environment
- Hosting (hypothesis/pending decision): Netlify or AWS, for erebus-app and also a candidate for erebus-api
- Topology: static SPA served via CDN, no SSR/SSG

Main Technologies
- React 19 (with React Compiler via Babel)
- Vite 8 (Rolldown-based toolchain)
- TypeScript
- React Router 8 (`react-router`; DOM APIs in `react-router/dom`) (screen navigation)
- Axios (Gateways / Model layer)
- styled-components (modular styling)
- Redux, with `@reduxjs/toolkit` and `react-redux` (global state: light/dark theme, language)
- i18n, with `i18next` and `react-i18next` (internationalization)
- Zod (validation of PUT payloads)
- TanStack Query (compendium data cache on top of the Gateways)
- Vitest (unit and component tests, London style, mock-heavy), placed beside the code: `index.spec.ts` for components, `index.test.ts` for hooks and other modules
- Cypress (E2E tests: smoke, regression, functional; Page-Object-Model architecture)

Adopted Patterns
- MVVM (View / ViewModel / Model)
- Factory design pattern (TSX components and Domain Hooks)
- Strict decoupling between View and Model via Domain Hooks
- Page-Object-Model for E2E tests

---

### Components and Responsibilities
| Component | Responsibilities | Dependencies |
| ----------- | ----------------- | ------------ |
| TSX Components (View) | UI rendering, consuming state/methods exposed by Domain Hooks | Domain Hooks |
| Domain Hooks (ViewModel) | Orchestrate data flow (fetch via TanStack Query, reactive state, error handling), expose domain entities | Gateways, domain entities, TanStack Query |
| Domain Entities | Types mirroring the server's entities (`Character`, `Skill`, `Enhancement`, `Magic`, `MeleeWeapon`, `RangedWeapon`, `Firearm`, `DefensiveEquipment`) | Contract with erebus-api |
| Gateways (Model) | HTTP calls (Axios) to specific erebus-api endpoints, one per entity | erebus-api, Axios |
| Redux Store | Global UI state (theme, language), persisted in LocalStorage/SessionStorage | - |
| Validation layer (Zod) | Validates PUT request payloads before sending | Gateways |
| Axios Interceptor | Standardizes request errors before passing them to Domain Hooks | Gateways |

---

### Request and Data Flow
**Request Flow**
- User accesses a page (e.g. `EnhancementPage`)
- The page invokes a Domain Hook (e.g. `useEnhancements`), which triggers `fetchEnhancements` via TanStack Query
- The hook calls the corresponding method on the Gateway (e.g. `EnhancementsGateway.getAllEnhancements`), via Axios
- The Gateway requests the REST endpoint on erebus-api
- The response is mapped to the domain entity (e.g. `Enhancement`) and stored in the TanStack Query cache
- The state is exposed to the Domain Hook, which passes it to the View for rendering
- On PUT requests (e.g. via `CharactersGateway`), the payload is validated with Zod before being sent to the Gateway

**Data Flow**
- Origin: erebus-api (source of truth) → Gateway (Axios, Model) → mapping to domain entity (ViewModel) → TanStack Query cache → View (TSX)
- UI state (theme, language): Redux Store → persistence in LocalStorage/SessionStorage → rehydration on app startup

---

### Data Model (High Level)
Main Entities
- `Character`
- `Skill`
- `Enhancement`
- `Magic`
- `MeleeWeapon`
- `RangedWeapon`
- `Firearm`
- `DefensiveEquipment`

(List extensible as the compendium's needs grow.)

Relationships
- Catalog entities (`Skill`, `Enhancement`, `Magic`, `MeleeWeapon`, `RangedWeapon`, `Firearm`, `DefensiveEquipment`) exist independently as compendium data
- `Character` references these entities by ID where applicable, without duplicating catalog data

Source of Truth
- erebus-api; the frontend only mirrors the types (contract shared between client and server) and keeps a volatile local cache (TanStack Query)

---

### Public Interfaces
| Name | Kind | Protocol | Exposure | SLAs/Limits |
| ---- | ---- | ---------- | --------- | ------------- |
| EnhancementsGateway | API | REST (Axios) | Internal (erebus-api consumption) | p95 < 150 ms |
| SkillsGateway | API | REST (Axios) | Internal | p95 < 150 ms |
| MeleeWeaponsGateway | API | REST (Axios) | Internal | p95 < 150 ms |
| RangedWeaponsGateway | API | REST (Axios) | Internal | p95 < 150 ms |
| FirearmsGateway | API | REST (Axios) | Internal | p95 < 150 ms |
| MagicGateway | API | REST (Axios) | Internal | p95 < 150 ms |
| DefensiveEquipmentGateway | API | REST (Axios) | Internal | p95 < 150 ms |
| CharactersGateway | API | REST (Axios) | Internal | p95 < 150 ms |

Limits are the erebus-api response time targets set in the PRD, measured at the API. The network time between client and API is not included.

---

### Scalability and Availability Considerations
General Approach
- Static SPA distributed via CDN (hosting provider still pending: Netlify or AWS); scalability is primarily about asset delivery, not client-side processing

Applied Techniques
- Compendium data caching via TanStack Query, reducing repeated calls to erebus-api
- Failure handling differentiated by type: timeout/network unavailable (message + retry), route 404 (standard error page), resource-not-found 404 (toast triggered by the hook), 500/generic server error (toast + keeping stale cached data available via TanStack Query), Zod validation failure on PUT (inline form feedback without calling the API)
- No authentication, therefore no 401/403 errors to handle

Availability Target
- 99.9% for app delivery (static hosting on CDN)
- 98% for erebus-api (per PRD)

---

### Security
Authentication
- Not applicable at this stage; erebus-app does not implement login or user sessions

Authorization
- Not applicable; no role-based access control

Data Protection
- No personally identifiable information (PII) is handled; only game data (fictional character sheets, attributes, equipment)
- HTTPS is not mandatory at the current stage (possible requirement before production); app↔api communication controlled via CORS

Secrets Management
- No secrets or API keys reside on the client at this stage

---

### Observability
Logs
- Not implemented at this stage; debugging via standard development tools (console/devtools)

Metrics
- Not implemented at this stage

Tracing
- Not implemented at this stage

Dashboards and Alerts
- Not applicable at this stage; future integration with Sentry and/or Web Vitals identified as a possible next step, out of current scope

---

### Architectural Risks and Mitigation
#### Type contract breakage between frontend and erebus-api
- **Probability:** medium
- **Impact:** high (silent feature breakage when entities diverge between client and server)
- **Mitigation:**
  - Cypress integration tests validating the contract between each Gateway and its corresponding endpoint
  - CI pipeline blocks merges if contract tests fail
- **Contingency Plan:** manual contract review and type hotfix as soon as divergence is detected

#### Full dependency on erebus-api, still in scaffolding stage
- **Probability:** high
- **Impact:** high (blocks frontend functional progress)
- **Mitigation:**
  - Mocks/stubs for Gateways to allow development in parallel with the backend
  - Same Cypress contract tests reused to validate once the real API is available
- **Contingency Plan:** app development continues with mocked data until the API exposes real endpoints

#### Absence of HTTPS/authentication in production
- **Probability:** medium
- **Impact:** medium (abuse of PUT requests, data corruption without access control)
- **Mitigation:**
  - Plan for mandatory HTTPS before public launch
  - Evaluate introducing authentication if editable character sheets become publicly exposed
- **Contingency Plan:** backend rate limiting as a stopgap until HTTPS/authentication are implemented

#### Pending hosting decision (Netlify/Hostinger/AWS)
- **Probability:** medium
- **Impact:** low to medium (rework of CORS and deployment configuration)
- **Mitigation:**
  - Decide the hosting environment early in the FDD
  - Keep CORS configuration parameterized via environment variables
- **Contingency Plan:** use Netlify as the initial default for simplicity, migrate later if needed

---

### ADRs and Next Steps
Associated ADRs
- [ADR-004](adrs/ADR-004-no-server-side-persistence-for-custom-data.md): no server-side persistence of custom or transient data
- [ADR-005](adrs/ADR-005-public-api-no-authentication.md): public API with no authentication
- [ADR-007](adrs/ADR-007-app-mvvm-factory-pattern.md): MVVM with factory-pattern components and Domain Hooks

Pending Decisions
- Final hosting environment (Netlify, Hostinger, or AWS) for erebus-app and erebus-api
- Definition of mandatory HTTPS before entering production

Next Steps
- Define the real endpoints exposed by erebus-api (currently scaffolding only)
- Specify Zod schemas per entity (PUT payloads)
- Detail TSX components and Domain Hooks per feature (Compendium, Tests, Combat, Conversion Calculator) in the FDD/LLD
- Implement Cypress contract tests between Gateways and erebus-api endpoints
