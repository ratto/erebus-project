### HLD: Erebus API (Backend Service)

Version: 1.3 (updated 2027-01-01)
Date: 2026-12-14
Owner: Pedro Paixão

---

### Technical objective
Deliver a REST service (Node.js + TypeScript, ES modules) that exposes the read-only Sistema Daemon catalog (weapons, skills, spells, upgrades) backed by an embedded SQLite database, and acts as the host process for erebus-engine, resolving catalog data and forwarding rule simulations and calculations to the engine through an in-process native binding. The module addresses a greenfield gap: no backend currently exists beyond scaffolding, so there is no centralized source of truth for catalog data and no bridge between the client and the engine.

Dependencies with other systems
- erebus-app (REST consumer; source of all inbound HTTP requests)
- erebus-engine (embedded as a native dependency in the same Node.js process via N-API/node-addon-api; invoked through synchronous/async native function calls, not network communication)

---

### General architecture
Layered backend following MVC combined with Clean Architecture: Controllers receive HTTP requests, delegate to Services, which contain application logic and orchestrate either catalog reads (via Repositories) or simulation requests (via the Engine Client). Dependency injection/inversion is handled by InversifyJS, wiring Controllers, Services, Repositories and the Engine Client through a container. No hexagonal/ports-and-adapters architecture is applied on the erebus-api side; erebus-engine itself follows Hexagonal Architecture internally (see its own HLD), and erebus-api only consumes the engine's Node Native Adapter as a regular infrastructure-layer dependency within the same Clean Architecture layering, without needing to know about the engine's internal ports/adapters.

Deployment environment
- Cloud (hypothesis, pending decision): Netlify or AWS
- Topology: single backend instance, no horizontal replication planned for this phase (SQLite file-based database does not support easy multi-instance concurrency)

Main technologies
- Node.js 26, TypeScript 7 (ES modules, `module: nodenext`, `target: esnext`)
- Express.js
- Knex (query builder) over SQLite (embedded, read-only)
- InversifyJS (dependency injection/inversion)
- nodemon (dev-loop runner)
- erebus-engine Node Native Adapter (N-API/node-addon-api, compiled as a `.node` shared library) for in-process engine communication
- Vitest (unit and integration tests)
- swagger-ui-express, serving an OpenAPI 3.1 document written as typed TypeScript objects
- Oxlint with type-aware rules (`oxlint-tsgolint`); `typescript-eslint` does not support TypeScript 7

Adopted patterns
- MVC + Clean Architecture
- Dependency injection via InversifyJS
- Controller → Service → Repository flow (catalog reads)
- Documented endpoints: Every new or changed public endpoint is documented in `src/docs/` in the same increment; `npm test` fails when the routes and the OpenAPI document disagree.
- Controller → Service → Engine Client flow (simulations/calculations), calling the engine's native binding directly in-process; no request/response correlation by ID is needed since the call is a regular synchronous/async native function call, not a message over a network connection

---

### Components and responsibilities
| Component | Responsibilities | Dependencies |
| ----------- | ----------------- | ------------ |
| Controllers | Receive HTTP requests (GET/PUT), validate basic input, delegate to Services, build JSON responses | Services |
| Services | Application logic: orchestrate catalog queries or simulation/calculation requests, resolving all catalog data needed before calling the engine | Repositories, Engine Client |
| Repositories | Read-only access to SQLite via Knex, one per catalog entity | SQLite, Knex |
| Engine Client | Thin wrapper around erebus-engine's Node Native Adapter; invokes the engine's Use Cases as in-process native function calls and catches/translates any native exception into a controlled error | erebus-engine (embedded native dependency) |
| API Documentation | Describes every public endpoint in an OpenAPI document and serves it with Swagger UI | openapi-types, swagger-ui-express |
| Inversify Container | Resolves and wires dependencies between Controllers, Services, Repositories and the Engine Client | InversifyJS |

No server-side caching component exists; catalog caching is the client's responsibility (erebus-app, via TanStack Query).

---

### Request and data flow
**Request flow (catalog query, FR-001/FR-003)**
- erebus-app sends GET to a catalog endpoint
- Controller validates the request and delegates to the corresponding Service
- Service calls the Repository, which queries SQLite via Knex
- Service builds the response payload
- Controller returns the full JSON for the requested category/item

**Request flow (simulation/calculation, FR-002/FR-004)**
- erebus-app sends PUT with the simulation or conversion payload
- Controller validates input, delegates to the Service
- Service resolves any catalog data the simulation needs (via Repositories) and forwards the fully resolved payload to the Engine Client
- Engine Client calls the corresponding Use Case on erebus-engine's Node Native Adapter as an in-process native function call, tagged with a correlation/trace ID
- erebus-engine processes the request synchronously within the same process and returns the result (and any Domain Events) directly to the Engine Client
- Service builds the JSON response from the result; Controller returns it to the client

**Data flow**
- Catalog: SQLite (source of truth) → Repository → Service → Controller → erebus-app
- Simulation: erebus-app → Controller → Service (resolves catalog data) → Engine Client → erebus-engine Node Native Adapter (in-process call) → Engine Client → Service → Controller → erebus-app (no persistence of simulation input/output by either erebus-api or erebus-engine)

---

### Data model (high level)
Main entities (persisted, read-only, SQLite)
- `Skill`
- `Enhancement`
- `Magic`
- `MeleeWeapon`
- `RangedWeapon`
- `Firearm`
- `DefensiveEquipment`

Transient entities (in-memory only, not persisted)
- `Character`
- Simulation payloads (combat simulation, attribute conversion, rule test)

Relationships
- Each catalog entity is independent and flat; there are no foreign-key relationships between catalog tables
- `Character` and simulation payloads are transient and not stored; they only exist in memory during request processing

Source of truth
- The embedded SQLite database is the source of truth for all catalog entities

---

### Public interfaces
| Name | Kind | Protocol | Exposure | SLAs/Limits |
| ---- | ---- | ---------- | --------- | ------------- |
| Health Check `GET /api/health` (the API process is serving requests; database and engine are not checked) | API | REST/JSON | External (public, no auth) | p95 < 150 ms |
| API documentation `GET /api/docs` and `GET /api/docs/openapi.json` | Documentation | HTML and JSON (OpenAPI 3.1) | External (public, no auth) | None defined |
| Catalog GET endpoints (skills, enhancements, magics, melee weapons, ranged weapons, firearms, defensive equipment) | API | REST/JSON | External (public, no auth) | p95 < 150 ms |
| Simulation PUT endpoint (route TBD) | API | REST/JSON | External (public, no auth) | p95 < 150 ms |
| Attribute conversion PUT endpoint (route TBD) | API | REST/JSON | External (public, no auth) | p95 < 150 ms |
| Engine Client (erebus-engine Node Native Adapter) | SDK (native binding) | N-API / node-addon-api (in-process function calls, no network) | Internal (API ↔ erebus-engine, same process) | Shares the PRD's overall p95 < 150 ms budget for simulations/calculations |

---

### Scalability and availability considerations
General approach
- Single instance for this MVP phase; no horizontal scaling or SQLite replication across instances

Applied techniques
- No server-side caching (delegated entirely to the client)
- No rate limiting in this phase; abuse risk from the public, unauthenticated API is accepted and mitigated only by CORS configuration
- No partitioning/sharding; catalog volume is small (under 200 items per category)

Availability target
- 98% uptime for erebus-api (per PRD)

---

### Security
Authentication
- Not applicable in this phase; no login or user sessions

Authorization
- Not applicable; no role-based access control

Data protection
- No PII is handled; only game catalog and simulation data
- HTTPS not mandatory yet (hypothesis, possible requirement before production); access controlled via CORS

Secrets management
- No secrets managed in this phase

---

### Observability
Logs
- Structured (JSON) logs per HTTP request (Controller) and per engine call (Engine Client), with metadata and trace ID only, never full payloads (ADR-004)

Metrics
- Latency and error rate per endpoint (catalog and simulation)
- Duration and error rate of the in-process calls to erebus-engine

Tracing
- Distributed tracing correlating HTTP request → in-process engine call → engine response, via a correlation/trace ID generated by erebus-api and passed into the engine call

Dashboards and alerts
- Not implemented in this phase

---

### Architectural risks and mitigation
#### Uncaught native exception from erebus-engine crashing the erebus-api process
- **Probability:** medium
- **Impact:** since the engine is embedded in-process via N-API, an unhandled C++ exception could crash the entire Node.js process instead of just failing one request
- **Mitigation:**
  - Engine Client wraps every native call and ensures the engine itself catches exceptions at its Node Native Adapter boundary, converting them into controlled errors before they cross into JS
  - Defensive error handling around every Engine Client call as a second layer of protection
- **Contingency plan:** if boundary crashes cannot be fully eliminated, isolate engine calls behind a worker thread or child process

#### Invalid or malformed payload sent to the engine
- **Probability:** low
- **Impact:** corrupted or incorrect simulation response
- **Mitigation:**
  - Validate and fully resolve the payload (catalog data included) in the Service layer before calling the Engine Client
  - Engine-side input validation as a second layer (see erebus-engine HLD)
- **Contingency plan:** client receives a generic error and may retry

#### Exposure to abuse via a public API with no authentication or rate limiting
- **Probability:** medium
- **Impact:** overload of SQLite or erebus-engine from request volume
- **Mitigation:**
  - None in this phase; CORS is the only barrier
- **Contingency plan:** introduce reactive rate limiting if abuse is detected in production

---

### ADRs and next steps
Associated ADRs
- [ADR-001](adrs/ADR-001-engine-api-integration-via-native-binding.md): erebus-engine embedded through N-API, superseding WebSocket
- [ADR-003](adrs/ADR-003-sqlite-embedded-catalog-database.md): embedded, read-only SQLite as the catalog database
- [ADR-004](adrs/ADR-004-no-server-side-persistence-for-custom-data.md): no server-side persistence of custom or transient data
- [ADR-005](adrs/ADR-005-public-api-no-authentication.md): public API with no authentication
- [ADR-006](adrs/ADR-006-api-mvc-clean-architecture-with-di.md): MVC with Clean Architecture, wired via InversifyJS
- [ADR-008](adrs/ADR-008-api-openapi-document-in-typescript.md): OpenAPI document written in TypeScript, served by Swagger UI

Pending decisions
- Final hosting environment (Netlify or AWS)
- Whether HTTPS becomes mandatory before production

Next steps
- Detail REST route names and payloads for simulation and attribute conversion endpoints in the FDD
- Define SQLite table schemas per catalog entity
- Implement the Engine Client as a thin wrapper around erebus-engine's Node Native Adapter, including native exception handling at the boundary
- Configure the InversifyJS container and bindings
