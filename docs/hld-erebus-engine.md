### HLD: Erebus Engine (Rules Library)

Version: 1.0
Date: 2026-12-15
Owner: Pedro Paixão

---

### Technical Objective
Deliver a C++ library that concentrates all Sistema Daemon rules processing (attribute conversion calculations, skill/attribute checks, tactical RPG combat, and action-RPG combat), serving as the core product of the Erebus ecosystem. The engine owns no catalog data (weapons, skills, spells, upgrades); that remains the exclusive responsibility of erebus-api and its database. The engine receives already-resolved domain data as input and returns computed results, acting as the deterministic rules authority that every PUT-driven simulation or calculation request ultimately reaches.

Dependencies with other systems
- erebus-api (MVP consumer; embeds the engine as a native dependency in the same process, no network hop between api and engine)
- Future platform integrations out of scope for the MVP but architecturally anticipated: Unity, Unreal Engine, Nintendo Switch, and other platforms, each to be served by its own platform-specific adapter

---

### General Architecture
Hexagonal Architecture (Ports and Adapters), chosen specifically for the abstraction capability required to support multiple future platform integrations beyond the MVP's erebus-api consumer.

Domain Layer
- Entities, Domain Services, and Domain Events
- No Repositories: catalog data (skills, equipment, spells, upgrades) varies per game and is entirely owned by erebus-api; the engine never queries or persists catalog data

Application Layer
- Use Cases grouped by platform (e.g. a `GameChecksAdapter` group for checks, with further groups anticipated for conversion and for each combat mode)
- Each platform integration (Node/erebus-api today, Unity/Unreal/Switch in the future) owns its own Adapter containing the Use Cases relevant to that platform

Ports
- Input-side ports connect Use Cases to Domain Services (e.g. a `CheckPort` relaying a Use Case call to a `CheckService`)
- A dedicated `ReturnPort`, paired with a `ReturnAdapter`, carries Domain Events back out to the calling system at each processing step, independent of the final result

Deployment Environment
- The engine is compiled as a native library and embedded directly inside the erebus-api process for the MVP (no standalone process, no WebSocket between api and engine)
- The Node Native Adapter is compiled as a loadable `.node` shared library via N-API/node-addon-api and consumed by erebus-api as an ordinary native dependency
- Future platform adapters (Unity, Unreal, Switch) are expected to link the engine natively within their own host process, following the same pattern

Main Technologies
- C++ (latest standard, C++23)
- CMake + vcpkg (build and dependency management)
- node-addon-api / N-API (Node Native Adapter for the MVP)
- GoogleTest and GMock (unit and integration tests, per PRD)
- spdlog (hypothesis/candidate for future structured logging, see Observability)

Adopted Patterns
- Hexagonal Architecture (Ports and Adapters)
- Use Cases grouped by platform, each living inside its own platform Adapter
- Domain Events emitted at each processing step for transparency, propagated outward through a dedicated Return Port/Adapter
- Native in-process embedding instead of network-based integration for the MVP (erebus-api as host)

---

### Components and Responsibilities
| Component | Responsibilities | Dependencies |
| ----------- | ----------------- | ------------ |
| Domain Entities (hypothesis, to be refined in FDD/LLD: `Character`, `CombatSession`/`Combatant`, conversion/check results) | Model the in-memory state needed to apply Sistema Daemon rules | None (pure domain) |
| Domain Services (hypothesis: `CheckService`, `ConversionCalculator`, tactical/action combat services) | Implement rule logic (checks, conversion formula, combat resolution) using Domain Entities | Domain Entities, Ports |
| Domain Events (e.g. `BasicCheckEvent`) | Emitted at each relevant processing step, capturing the result of each internal call (Use Case to Port, Port to Service) for observability and auditing | Return Port |
| Use Cases (e.g. `BasicOpposedCheckUseCase`), grouped by platform inside each Adapter | Entry points invoked by the host system (erebus-api today) to trigger a specific rule operation | Ports |
| Ports (e.g. `CheckPort`, `ReturnPort`) | Decouple Use Cases from Domain Services, and decouple Domain Events from the outward delivery mechanism | Domain Services (via Port implementation) |
| Platform Adapters (e.g. `GameChecksAdapter`; future `UnityAdapter`, `UnrealAdapter`) | Group the Use Cases relevant to one platform and translate between that platform's protocol and the internal Ports | Use Cases |
| Node Native Adapter | N-API/node-addon-api binding exposing the engine's Use Cases to erebus-api as native function calls; compiled as a `.node` shared library | node-addon-api, Use Cases |
| Return Adapter | Converts outgoing Domain Events into messages understood by the calling system (e.g. relayed back to erebus-api through the Node Native Adapter) | Return Port |

No component persists data; the engine performs no catalog or audit storage of its own (see Data Model and Observability).

---

### Request and Data Flow
**Request Flow (generic, applies to conversion, checks, and combat)**
- erebus-api invokes the corresponding Use Case through the Node Native Adapter (e.g. `BasicOpposedCheckUseCase` inside `GameChecksAdapter`)
- The Use Case calls the corresponding Port (e.g. `CheckPort`)
- The Port relays the call to the Domain Service (e.g. `CheckService`), which processes the rule using Domain Entities
- At each relevant processing step, a Domain Event is emitted
- Events are relayed through the `ReturnPort` to the `ReturnAdapter`, which converts them into the external system's format and delivers them back to the caller for real-time observability
- The final result is returned to the Use Case, which hands it back to the caller (erebus-api)

**Data Flow**
- Input: fully resolved domain data (character attributes, skills, equipment) arrives from erebus-api, which is responsible for resolving it against the catalog and database beforehand; the engine never fetches catalog data itself
- Processing: entirely in-memory, with no persistence inside the engine
- Output: computed result(s) plus observability events, delivered either as a single synchronous call or incrementally (open decision, see Risks); audit data is emitted as a Domain Event for the host system to persist, not stored by the engine itself

Open point: whether combat simulations (tactical and action-RPG) are processed as a single synchronous call returning the full outcome, or as a stateful session spanning multiple calls with incremental events, is not yet defined (see Architectural Risks and ADRs and Next Steps).

---

### Data Model (High Level)
Main Entities (hypothesis, to be refined in FDD/LLD as the project progresses)
- `Character` (resolved representation received from erebus-api)
- `CombatSession` / `Combatant`
- Check and conversion result entities

Relationships
- Entities are transient and exist only in memory for the duration of a single processing call (or session, pending the open decision on combat statefulness)
- The engine holds no relationship to catalog entities; it only consumes data already resolved and shaped by erebus-api

Source of Truth
- erebus-api (plus its database) is the source of truth for all catalog data (skills, equipment, spells, upgrades) and for resolving that data before it reaches the engine
- The engine persists nothing; all computation is transient and discarded once the result and events are returned to the caller

Audit and Retention
- Simulation results need to be retained for audit purposes, but this is achieved by emitting the result as a Domain Event through the `ReturnPort`/`ReturnAdapter`, which the host system (erebus-api) is responsible for persisting; the engine itself implements no storage mechanism, preserving the "no Repositories" rule

---

### Public Interfaces
| Name | Kind | Protocol | Exposure | SLAs/Limits |
| ---- | ---- | ---------- | --------- | ------------- |
| Node Native Adapter | SDK (native binding) | N-API / node-addon-api (in-process function calls, no network) | Internal (erebus-api embedding only) | Shares the PRD's overall p95 < 150 ms budget for simulations/calculations (no separate engine-only budget defined) |
| Platform Use Case groups (e.g. `GameChecksAdapter`; conversion and combat groups not yet named) | SDK (native binding, grouped by platform) | N-API for the MVP; future groups to use each target platform's own native binding mechanism (Unity, Unreal, Switch) | Internal | Same as above; future platform-specific SLAs to be defined when those integrations are built |

---

### Scalability and Availability Considerations
General Approach
- The engine has no scaling or availability model of its own: it runs embedded inside the erebus-api process, so its effective scalability and availability are tied to the host process

Applied Techniques
- Concurrent execution of multiple simulations/conversions within the same process is supported (multi-threaded), to be used if and when needed
- Failure isolation: any C++ exception raised inside the engine must be caught at the Node Native Adapter boundary and converted into a controlled error returned to erebus-api, so an engine-side failure never crashes the host Node process

Availability Target
- Not applicable as an uptime metric for the engine itself (it is an embedded library, not a network service); effective availability is that of the host erebus-api (98% per PRD)

---

### Security
Authentication
- Not applicable; the engine has no network interface of its own and performs no authentication

Authorization
- Not applicable; access control, if any, is the responsibility of whichever system embeds the engine (erebus-api today)

Data Protection
- No PII flows through the engine; only game data (attributes, check/combat/conversion results)
- The engine validates incoming data before processing (e.g. invalid attribute or K values), since it does not control who calls it and must not corrupt internal state (e.g. a `CombatSession`) on malformed input

Secrets Management
- No secrets are managed by the engine

---

### Observability
Logs
- No structured logging is implemented in the MVP
- Future possibility (hypothesis): adding a logging/metrics mechanism via a dedicated port and repository-like adapter, with spdlog identified as a candidate library; spdlog supports custom sinks (extending `spdlog::sinks::base_sink`), which could forward formatted log entries to a `LogPort` following the same ports/adapters pattern already used for `ReturnPort`, and supports asynchronous logging to avoid blocking concurrent simulation threads

Metrics
- Not implemented in the MVP; the Domain Event mechanism (via `ReturnPort`/`ReturnAdapter`) is the current observability channel, with metrics/logging left to whichever system consumes those events (erebus-api)

Tracing
- erebus-api generates a correlation/trace ID and passes it into the engine through the Use Case call; Domain Events emitted during processing carry this ID, enabling end-to-end correlation across app, api, and engine

Dashboards and Alerts
- Not applicable at this stage; dashboards/alerts, if any, belong to the host system (erebus-api) consuming the engine's events

---

### Architectural Risks and Mitigation
#### Combat session model undefined (stateless vs. stateful)
- **Probability:** high
- **Impact:** blocks detailed design of `CombatSession` and the public interface contract for both tactical and action-RPG combat
- **Mitigation:**
  - Prototype a minimal `CombatSession` for both models before committing to the FDD/LLD
  - Validate against the two reference genres (tactical turn-based, action-RPG real-time) to confirm the chosen model fits both
- **Contingency Plan:** start with the simpler stateless (single synchronous call) model for the MVP and revisit statefulness if real-time action-RPG combat proves it insufficient

#### N-API/node-addon-api integration complexity
- **Probability:** medium
- **Impact:** ABI incompatibility across Node versions, or an uncaught C++ exception crossing the native boundary and crashing the host erebus-api process
- **Mitigation:**
  - Enforce exception boundary handling at every Node Native Adapter entry point, converting all C++ exceptions into controlled JS-side errors
  - Pin and test against the Node/N-API versions actually used by erebus-api
- **Contingency Plan:** isolate the native module behind a worker thread or child process if boundary crashes cannot be fully eliminated

#### Concurrency bugs in parallel simulations
- **Probability:** medium
- **Impact:** race conditions or shared-state corruption between simultaneous `CombatSession`s or check/conversion calls
- **Mitigation:**
  - Design Domain Entities and Services to be free of shared mutable state across concurrent calls
  - Cover concurrent execution paths with GoogleTest/GMock-based tests
- **Contingency Plan:** fall back to sequential processing (serialize simulation execution) if thread-safety issues cannot be resolved in time

#### Faithful implementation of Sistema Daemon rules (inherited from PRD)
- **Probability:** high
- **Impact:** schedule delays and incorrect calculation results, undermining trust in the product
- **Mitigation:**
  - Incremental development by rule module (conversion first, then checks, then each combat mode)
  - Automated tests covering 100% of official rules, per PRD
  - Cross-validation with a system specialist or the author when possible
- **Contingency Plan:** launch the MVP with a validated subset of rules and expand coverage incrementally

#### Architectural overhead from Hexagonal Architecture plus Events and Ports
- **Probability:** medium
- **Impact:** increased development and maintenance complexity in the MVP phase, when only one platform integration (erebus-api) exists to justify the abstraction
- **Mitigation:**
  - Keep the first implemented Use Case group (attribute conversion) as a reference template to validate that the pattern is not overengineered before replicating it across all groups
  - Document the pattern clearly for the team to apply consistently
- **Contingency Plan:** simplify the Ports/Events granularity for the MVP if development velocity is significantly impacted, while preserving the Adapter boundary needed for future platforms

---

### ADRs and Next Steps
Associated ADRs
- No formal ADR registered yet; architectural decisions are documented in this HLD
- Pending to be formally registered: ADR for choosing a Node Native Adapter (N-API/node-addon-api, in-process embedding) over the WebSocket-based integration described in the PRD and in the erebus-api HLD, which this HLD supersedes for the engine-api integration specifically

Pending Decisions
- Combat session model: stateless (single synchronous call) vs. stateful (multi-call session with incremental events)
- Final naming of Use Case groups and Platform Adapters beyond the `GameChecksAdapter` example (conversion and both combat modes still to be defined)
- Whether and when to introduce logging/metrics repositories and ports (spdlog identified as a candidate)

Next Steps
- Specify the Node Native Adapter contract (N-API function signatures, data serialization between JS and C++) in the FDD
- Prototype `CombatSession` to resolve the stateless vs. stateful decision before implementing both combat modes
- Set up the initial CMake + vcpkg project, including node-addon-api and GoogleTest/GMock dependencies
- Implement the simplest Use Case group (attribute conversion) first as an end-to-end proof of concept (erebus-api to Node Native Adapter to Use Case to Port to Service to Domain Event to ReturnPort/ReturnAdapter)
- Formally register the ADR for N-API vs. WebSocket between erebus-api and erebus-engine, and update the erebus-api HLD's Engine Client description to reflect the native embedding model
