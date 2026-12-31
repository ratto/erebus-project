### PRD: Erebus Engine Ecosystem (erebus-api, erebus-app, erebus-engine)

Version: 1.1 (updated 2026-12-30)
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

### Proto-personas

#### Rafael Andrade — Beginner Daemon tabletop player

- **Age:** 16
- **Background:** High school student who splits his time between school, home, and occasional tabletop sessions, both in-person and online. Has played a handful of sessions in other systems and was recently invited to join a Sistema Daemon campaign.
- **Goals and motivations:** His prior experience with D&D left him frustrated by the sheer amount of rules and tables to juggle; he felt far more comfortable after finding an online character generator for that system. He wishes something similar existed for Daemon, even if it were just a quick-reference compendium.
- **Pain points:** Character creation is his main struggle, especially "spending" the point pools most sheets require. He also struggles with Daemon's percentage-based test rolls, since he's used to d20 rolls from other systems. On top of that, he lacks a quick-reference tool that would make him feel more confident during sessions.
- **Definition of success:** A fast way to look up Daemon's tables so character creation takes far less effort and guesswork.
- **Quote:** *"Is there a way to quickly look up Daemon's tables to speed up making my character? That would save me soooo much work!"*

#### Eduardo Martins — Experienced Daemon game master

- **Age:** 42
- **Background:** Runs 2–3 systems proficiently, but has roughly 20 years of experience specifically with Sistema Daemon. Usually narrates online, but also keeps an in-person group with friends. Splits his time between his job at a book publisher, his family (wife and kids), home responsibilities, and whatever time he can carve out to plan and play sessions.
- **Goals and motivations:** Wants to deliver well-prepared, well-paced sessions without losing excessive time to manual lookups. Also needs to simulate encounters ahead of time to gauge their difficulty, since he's careful to avoid both a TPK and a trivially easy challenge for his group.
- **Pain points:** Campaign and session planning already takes a lot of his time, mostly due to rule lookups, and simulating an encounter to predict its difficulty is still a manual, time-consuming process. During sessions, when a player needs to check an item's data (e.g., a weapon the group just found), it breaks immersion because it requires stopping to consult the books.
- **Definition of success:** A tool that speeds up his own planning and that his players can use to look things up on their own during sessions, without breaking immersion or depending on him.
- **Quote:** *"If I had a tool where I could simulate a fight before the session to calibrate its difficulty, and my players could look up items and rules on their own during the game, I'd get back half the time I spend preparing each session."*

#### Camila Rezende — Game developer seeking a new engine

- **Age:** 38
- **Background:** Game programmer experienced with Unity, Unreal Engine, and Web stacks, working on games and simulators for the studio that employs her, fully remote. Balances her job with home life, her fiancé, and the preparations for her upcoming wedding — time is a precious asset for her. She is currently building a new mobile MMORPG that will run on the Web, and needs a small, lean engine to accelerate that project.
- **Goals and motivations:** Wants ready-made, reliable rule systems and validators — since this will run in production — with easy integration into a Web-based stack.
- **Pain points:** Existing off-the-shelf engines tend to be too large and still require significant adjustments to integrate into her project; many also lack documentation or any real quality guarantee.
- **Definition of success:** Finding an engine that is reliable and flexible enough to fit her game without requiring extensive adjustments.
- **Quote:** *"I'd like to find an engine that's reliable and flexible enough to fit my game without needing a lot of adjustments — that would give me more time to worry about my personal life."*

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
- Engine-to-API integration via in-process native binding (N-API), per [ADR-001](adrs/ADR-001-engine-api-integration-via-native-binding.md)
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

- Engine failure, caught at the native binding boundary and returned as 500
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
- Engine failure, caught at the native binding boundary and returned as 500

**Priority:** High (Must have)

---

#### FR-005 Engine-to-API communication via in-process native binding

erebus-engine is compiled as a native `.node` library and embedded in the erebus-api process via N-API/node-addon-api. The API calls the engine's Use Cases as native function calls, with no network between them. Decided in [ADR-001](adrs/ADR-001-engine-api-integration-via-native-binding.md), which superseded the original WebSocket integration.

**Main flow**

- API resolves the catalog data the request needs
- API calls the engine's Use Case through the Node Native Adapter
- Engine processes the request in the same process and returns the result
- API forwards the result to the flow that requested it (e.g. FR-002, FR-004)

**Alternative flows and exceptions**

- If exceptions at the native boundary cannot be fully contained, engine calls are isolated in a worker thread or child process (contingency)

**Known errors**

- C++ exception inside the engine, caught at the native binding boundary and returned as a controlled error (500), without crashing the API process
- Invalid or malformed payload, rejected by input validation in the API and, as a second layer, in the engine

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
- Failure isolation at the native boundary: no C++ exception may cross into the API process uncaught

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

- Three decoupled components with no external integrations at this stage: erebus-app calls erebus-api over REST, and erebus-engine runs embedded in the erebus-api process

Components

- erebus-api: Node.js / Express.js, TypeScript, MVC architecture combined with Clean Architecture
- erebus-app: React with TypeScript (Vite boilerplate), MVVM architecture, components following the Factory Design Pattern
- Database: SQLite, embedded within erebus-api, accessed via Knex, read-only / query-only
- erebus-engine: C++, hexagonal architecture, agnostic to any external game engine, communicating through interfaces/ports

Integrations

- erebus-app to erebus-api: asynchronous REST
- erebus-api to erebus-engine: in-process native function calls via N-API/node-addon-api (ADR-001)
- Query results may be cached on the API side

### Decisions and trade-offs

#### Decision: Build erebus-engine in C++ with a hexagonal architecture

- **Justification:** enables a multiplatform engine that is agnostic to the external game engine or platform consuming it (Unity, Unreal, Roblox, Web, and others)
- **Trade-off:** higher development and maintenance complexity compared to a higher-level language

#### Decision: Embed erebus-engine in the erebus-api process via N-API

- **Justification:** removes the network hop and connection management, which bring no benefit while the API runs as a single instance (ADR-001)
- **Trade-off:** an uncaught native exception can crash the API process, and the engine cannot be deployed or scaled independently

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
  - Integration examples for the engine's native interface
  - Outreach within the RPG and developer community
- **Contingency plan:** Prioritize internal use (own products) as a proof of concept before pursuing external adoption

#### Uncaught native exception from erebus-engine crashing the erebus-api process

- **Probability:** Medium
- **Impact:** The whole API goes down instead of a single request failing
- **Mitigation:**
  - Catch every C++ exception at the Node Native Adapter boundary and convert it into a controlled error
  - Defensive error handling around every engine call in the API
- **Contingency plan:** Isolate engine calls in a worker thread or child process

#### Insufficient engine performance under load

- **Probability:** Low
- **Impact:** Response time exceeds the target (p95 > 150 ms), degrading user experience
- **Mitigation:**
  - Load testing before launch
  - Caching of recurring results
- **Contingency plan:** Run engine calls in worker threads, or reopen ADR-001 if the engine needs to scale independently

---

### Acceptance criteria

Objective checklist that defines when the feature is ready.

- 100% of the official catalog (weapons, skills, spells, upgrades) from the base rulebook is registered and available via the API
- GET endpoints return full data per category, with 404/400 and 500 errors handled correctly
- PUT endpoint correctly processes simulations (combat, attribute conversion, rule tests), forwarding data to the engine through the native binding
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
