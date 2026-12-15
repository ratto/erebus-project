### PRD: Erebus Engine Ecosystem (erebus-api, erebus-app, erebus-engine)

Version: 1.0
Date: 2026-12-13
Owner: Pedro Paixão

---

### Summary

Erebus is a new ecosystem built to deliver a multiplatform game engine (erebus-engine) based on the rules of Sistema Daemon, a Brazilian RPG system created by Marcelo Del Debbio, whose core strength is being classless: characters are built from a free combination of skills, upgrades and traits rather than fixed classes, enabling flexibility that most class-based digital RPGs (Chrono Trigger, Final Fantasy, MMORPGs, Albion) do not offer. The initiative is delivered in two phases: Phase 1 builds a query service (erebus-api) and a client application (erebus-app) exposing a common catalog of weapons, skills, spells and upgrades; Phase 2 builds the erebus-engine itself, starting with tooling that lets users test the engine's rule calculations. The engine will be released for free to the community, while the long-term business goal is to license and distribute other products built on top of it.

---

### Context and problem

Target audience

- RPG masters and players of Sistema Daemon
- Game developers who want to integrate the engine into their own games (Unity, Unreal Engine, Roblox Studio, Web, and others)

Key use cases

- Looking up catalog data (weapons, skills, spells, upgrades) during a Daemon RPG session
- Running attribute conversion calculations and rule simulations to validate the engine
- Integrating the engine into external game projects through a platform-agnostic interface

Where this feature will be deployed

- New system (greenfield, v0.0.0): three new repositories, erebus-api, erebus-app and erebus-engine, with no prior production system to integrate with

Prioritized problems

- Hypothesis: most digital RPGs and game designers are strongly anchored to class-based character systems, which limits the flexibility Sistema Daemon's classless design could otherwise offer to game development (impact: fewer developers consider using the system; priority: high)
- No quantitative baseline exists yet for time or cost lost consulting rules manually; this gap is based on the owner's personal need for future games and informal conversations with fellow designers, and is recorded as a hypothesis (impact: unclear without measurement; priority: medium)
- Previous attempts to build a similar solution failed for reasons not detailed here, motivating this new greenfield initiative (impact: wasted prior effort, re-validated need for a clean-slate approach; priority: medium)

---

### Goals and metrics

| Goal                                                                                    | Metric                                                                                               | Target                                   |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| Make the Daemon rules catalog available for query (Phase 1)                             | Percentage of the official catalog (weapons, skills, spells, upgrades) registered in the API         | 100% of base rulebook items (hypothesis) |
| Fast catalog and simulation responses (Phase 1 and 2)                                   | Response time                                                                                        | p95 < 150 ms (hypothesis)                |
| Full coverage of official rules in the engine, including attribute conversion (Phase 2) | Percentage of official rules and calculations (Y = K x 2^(Attribute / 6)) covered by automated tests | 100% of official rules and calculations  |

---

### Scope

In scope

- Query API (erebus-api) for the Daemon catalog: weapons, skills, spells, upgrades
- Client application (erebus-app) for browsing and querying the catalog
- erebus-engine in C++, hexagonal architecture, agnostic to any external game engine, communicating through interfaces
- Engine-to-API integration via WebSocket
- Broad test coverage on both fronts, following Martin Fowler's Test Pyramid

Out of scope

- Integrations between erebus-engine and external engines/platforms (Unity, Unreal, Roblox, and others), planned for phases after the MVP
- Character creation and editing inside erebus-app during Phase 1 (catalog browsing only)
- Licensing and monetization of products built on top of the engine

---

### Functional requirements

#### FR-001 Catalog query via API

Allows the client (erebus-app) to query complete lists or specific items of the Daemon catalog (weapons, skills, spells, upgrades) through GET requests to erebus-api, which reads from the database.

**Main flow**

- User requests a list or a specific item through the app
- App sends a GET request to erebus-api
- API queries the database
- API returns the full data for the requested category or item

**Alternative flows and exceptions**

- Pagination and filtering are the client's responsibility, not the server's (lists are small, under 200 items with few columns)

**Known errors**

- 404 / Bad Request for a non-existent category or item
- 500 for server, database, or engine-access failures
- No authentication/authorization errors, since the API is public with no registration

**Priority:** High (Must have)

---

#### FR-002 Simulation and calculation via engine

Allows the client to send data for one or more characters to the API, which forwards the necessary data to erebus-engine for processing (action-RPG or tactical combat simulations, attribute conversion calculations, or rule test simulations), returning the result as JSON for display on the frontend.

**Main flow**

- Client sends character data via PUT to the API
- API forwards the necessary data to erebus-engine
- Engine processes the request (combat, attribute conversion, or rule test) and returns a result
- API builds the response as JSON and returns it to the client

**Alternative flows and exceptions**

- Action-RPG combat simulation
- Tactical combat simulation
- Attribute conversion calculation
- Rule test simulation

**Known errors**

- Loss of connection/communication with the engine
- Invalid or incomplete input data

**Priority:** High (Must have)

---

#### FR-003 Catalog browsing, search and filtering in the app

Allows the user to browse, search, filter and sort catalog items (weapons, skills, spells, upgrades) inside erebus-app, using the full data retrieved from the API.

**Main flow**

- User requests a category in the app
- App queries the API (GET), which returns the full data from the database
- App stores the data locally
- User applies search, filter and sorting on the client side

**Alternative flows and exceptions**

- Applied filter returns no matching items (empty state on the client)

**Known errors**

- 500 (server) and 400 (request) errors returned by the API
- Empty list state on the client after a filter with no results

**Priority:** High (Must have)

---

#### FR-004 Attribute conversion calculation in the engine

Allows a standalone attribute conversion calculation using the formula Y = K x 2^(Attribute / 6), using only an attribute value and a conversion factor (K) as integers, without requiring a full character.

**Main flow**

- User enters the attribute and factor K in the app
- App sends the data via PUT to the API
- API forwards the data to the engine, which applies the formula and computes the value Y
- Engine returns the result to the API, which builds the response and returns it to the client

**Alternative flows and exceptions**

- No character creation required, unlike FR-002

**Known errors**

- Invalid or incomplete input data (same as FR-002)
- Loss of connection/communication with the engine

**Priority:** High (Must have)

---

#### FR-005 Engine-to-API communication via WebSocket

The API maintains a WebSocket connection with erebus-engine, sending processing requests through ports/interfaces defined by the hexagonal architecture and receiving responses asynchronously.

**Main flow**

- API opens a WebSocket connection with the engine
- API sends a processing request through a port/interface
- Engine processes the request and returns a response asynchronously
- API receives the result and forwards it to the flow that requested it (e.g. FR-002, FR-004)

**Alternative flows and exceptions**

- Automatic reconnection with backoff on connection loss (hypothesis)

**Known errors**

- Engine response timeout, returned as 504 / Gateway Timeout (hypothesis)
- Malformed message between API and engine, discarded with an error log, without dropping the connection (hypothesis)

**Priority:** High (Must have)

---

#### FR-006 Character creation

Allows players and masters to easily create characters using Sistema Daemon rules (skills, upgrades, traits), without requiring a predefined class.

**Priority:** Low (Could have)

---

#### FR-007 Custom equipment creation

Allows players and masters to create custom equipment (e.g. a magic weapon) for use by a character. Custom data is stored only locally on the client, never persisted in the API's database.

**Priority:** Low (Could have)

---

### Non-functional requirements

Performance

- p95 response time below 150 ms for both catalog queries and engine simulations (hypothesis)

Availability

- 98% uptime target for the API

Security and authorization

- CORS configured for the app
- No authentication or authorization in this phase, since the API is public with no registration

Observability

- Structured logs, per-endpoint error metrics, and end-to-end distributed tracing between API and engine (default)

Reliability and data integrity

- Deterministic engine calculations: the same input must always produce the same output
- Integrity of the WebSocket connection between API and engine

Quality gates

- 100% of E2E smoke tests must pass
- At least 80% of all tests passing, with at least 90% code coverage (unit, integration and component tests)

Compatibility and portability

- erebus-engine must compile on Windows, with future compilation on Linux and macOS as a possibility
- erebus-api follows the REST JSON standard

Compliance

- Not applicable at this stage, since no personal data is collected and there is no user registration (hypothesis)

Accessibility

- Basic good practices on the frontend (contrast, screen reader labels) (hypothesis)

---

### Architecture and approach

Approach

- Three decoupled components communicating asynchronously, with no external integrations at this stage

Components

- erebus-api: Node.js / Express.js, TypeScript, MVC architecture combined with Clean Architecture
- erebus-app: React with TypeScript (Vite boilerplate), MVVM architecture, components following the Factory Design Pattern
- Database: SQLite, embedded within erebus-api, accessed via Knex, read-only / query-only
- erebus-engine: C++, hexagonal architecture, agnostic to any external game engine, communicating through interfaces/ports

Integrations

- erebus-app to erebus-api: asynchronous REST
- erebus-api to erebus-engine: asynchronous WebSocket
- Query results may be cached on the API side

### Decisions and trade-offs

#### Decision: Build erebus-engine in C++ with a hexagonal architecture

- **Justification:** enables a multiplatform engine that is agnostic to the external game engine or platform consuming it (Unity, Unreal, Roblox, Web, and others)
- **Trade-off:** higher development and maintenance complexity compared to a higher-level language

#### Decision: Use SQLite as the catalog database

- **Justification:** the catalog is small and read-only, so a lightweight embedded database is sufficient
- **Trade-off:** lower scalability for future scenarios with higher volume or concurrency

#### Decision: Never persist custom data (custom equipment, characters) in the database

- **Justification:** keeps the system simple and avoids the need for user accounts or authentication
- **Trade-off:** custom data does not sync across devices and can be lost if local storage is cleared

#### Decision: Public API with no authentication

- **Justification:** the service is free and intended for open community access
- **Trade-off:** higher exposure to abuse or scraping, mitigated only by CORS configuration

---

### Dependencies

No external, organizational or technical dependencies were identified for this phase.

---

### Risks and mitigation

#### Faithfully implementing all Sistema Daemon rules in the engine is highly complex

- **Probability:** High
- **Impact:** Schedule delays and incorrect calculation results, undermining trust in the product
- **Mitigation:**
  - Incremental development by rule module
  - Automated tests covering 100% of official rules
  - Cross-validation with a system specialist or the author when possible
- **Contingency plan:** Launch the MVP with a validated subset of rules and expand coverage in incremental releases

#### Low adoption by external developers due to lack of documentation or integration examples

- **Probability:** Medium
- **Impact:** The engine remains underused, undermining the long-term licensing goal
- **Mitigation:**
  - Technical documentation of the engine's interface API
  - Integration examples via WebSocket
  - Outreach within the RPG and developer community
- **Contingency plan:** Prioritize internal use (own products) as a proof of concept before pursuing external adoption

#### Insufficient WebSocket performance between API and engine under load

- **Probability:** Low
- **Impact:** Response time exceeds the target (p95 > 150 ms), degrading user experience
- **Mitigation:**
  - Load testing before launch
  - Caching of recurring results
- **Contingency plan:** Optimize the message protocol or adopt a lighter binary communication format

---

### Acceptance criteria

Objective checklist that defines when the feature is ready.

- 100% of the official catalog (weapons, skills, spells, upgrades) from the base rulebook is registered and available via the API
- GET endpoints return full data per category, with 404/400 and 500 errors handled correctly
- PUT endpoint correctly processes simulations (combat, attribute conversion, rule tests), forwarding data to the engine via WebSocket
- Attribute conversion calculation (Y = K x 2^(Attribute / 6)) is implemented and validated in the engine
- erebus-app supports browsing, searching, filtering and sorting of the catalog on the client side
- CORS is correctly configured between the app and the API
- 100% of E2E smoke tests pass
- At least 80% of all tests pass, with at least 90% code coverage
- p95 response time is below 150 ms for queries and simulations
- The engine compiles and runs correctly on Windows
- Structured logs and distributed tracing are implemented between the API and the engine

---

### Testing and validation

Required test types

- erebus-api: unit and integration tests with Vitest
- erebus-engine: unit and integration tests with GoogleTest and GMock
- erebus-app: unit and component tests with Vitest; E2E and app-to-API integration tests with Cypress, using the Page Object Model (POM)
- E2E smoke tests (100% passing)

Validation strategy

- Manual QA guided by a test script
- Exploratory testing
