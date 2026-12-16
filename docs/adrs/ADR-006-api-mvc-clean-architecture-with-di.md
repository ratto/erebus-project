# ADR-006: Structure erebus-api as MVC combined with Clean Architecture, wired via InversifyJS

**Status:** Accepted
**Date:** 2026-12-14
**Deciders:** Pedro Paixão

## Context

erebus-api is a greenfield Node.js/TypeScript backend (currently scaffolding only) that must serve two distinct flows with different shapes: read-only catalog queries against SQLite (FR-001, FR-003) and simulation/calculation requests that must resolve catalog data and then call into erebus-engine (FR-002, FR-004, via the Engine Client established in ADR-001). The HLD explicitly notes that erebus-api does not need to mirror erebus-engine's Hexagonal Architecture (ADR-002) internally; the engine already owns that abstraction at its own boundary, so erebus-api only needs to consume the engine's Node Native Adapter as an ordinary infrastructure-layer dependency.

## Decision

Layer erebus-api as MVC combined with Clean Architecture: Controllers receive HTTP requests and delegate to Services; Services contain application logic and orchestrate either Repositories (catalog reads) or the Engine Client (simulations); Repositories provide read-only, one-per-entity access to SQLite via Knex. Dependency injection/inversion across this wiring (Controllers, Services, Repositories, Engine Client) is handled by InversifyJS through a container, rather than Hexagonal/Ports-and-Adapters architecture on the API side.

## Options Considered

### Option A: MVC + Clean Architecture with InversifyJS DI (chosen)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium — more structure than a minimal Express app, but a well-understood layering (Controller → Service → Repository) familiar from most Node backends |
| Cost | No additional infrastructure cost; InversifyJS is a small added dependency |
| Scalability | N/A at the architecture-style level; this is about maintainability/testability, not runtime scaling |
| Team familiarity | Standard pattern for Node/TypeScript backends; lower ramp-up than introducing Hexagonal Architecture on both sides of the stack |

**Pros:** Clear separation between the two distinct request flows (catalog reads vs. engine-bound simulations) without needing erebus-api to re-implement Ports/Adapters that erebus-engine already provides at its own boundary; InversifyJS makes Repository/Engine-Client substitution easy for testing (Vitest unit/integration tests per the PRD); avoids duplicating an architectural style the Node Native Adapter already renders unnecessary on the API side.
**Cons:** Introduces a DI container and its wiring conventions, which carries its own onboarding cost; Clean Architecture's dependency-direction discipline must still be enforced manually by convention (TypeScript interfaces + InversifyJS bindings), since the Node ecosystem has no compiler-enforced boundary the way, say, a hard module boundary would.

### Option B: Mirror erebus-engine's Hexagonal Architecture on the API side too

| Dimension | Assessment |
|-----------|------------|
| Complexity | High — would require erebus-api to define its own Ports/Adapters for both its HTTP boundary and its engine boundary, duplicating structure the engine already provides |
| Cost | No direct infra cost, but higher ongoing maintenance cost from two parallel architectural styles doing similar jobs at different layers |
| Scalability | No benefit over Option A for this concern |
| Team familiarity | Would require consistent Ports/Adapters discipline across two different languages/stacks (TypeScript and C++) |

**Pros:** Architectural symmetry across the whole ecosystem; a single mental model (Hexagonal) to teach once.
**Cons:** The HLD is explicit that this is unnecessary: erebus-api only needs to consume the engine's adapter as a regular infrastructure dependency, so re-deriving Ports/Adapters again at the API layer adds abstraction with no corresponding flexibility need, since erebus-api (unlike the engine) is not meant to be embedded into other multiple host platforms.

## Trade-off Analysis

The decision deliberately avoids architectural symmetry for its own sake: erebus-engine needs Hexagonal Architecture because it must be portable across many future host platforms (ADR-002), while erebus-api has exactly one HTTP-facing shape and one engine dependency, so MVC + Clean Architecture's simpler Controller → Service → Repository/Engine-Client flow is sufficient and keeps the two distinct request flows (catalog vs. simulation) easy to follow. InversifyJS is accepted as the mechanism to keep Services testable and Repositories/Engine-Client swappable without over-engineering a second Ports-and-Adapters layer on top of a dependency (the engine) that already provides one.

## Consequences

- Easier: onboarding onto erebus-api's codebase, since Controller → Service → Repository is a widely recognized pattern, and the Engine Client is "just another injected dependency" from the Service layer's point of view.
- Easier: unit/integration testing with Vitest, since InversifyJS allows Repositories and the Engine Client to be substituted with test doubles.
- Harder: architectural consistency across the whole ecosystem is sacrificed — new contributors moving between erebus-engine (Hexagonal) and erebus-api (MVC + Clean) must hold two different mental models.
- Revisit: if erebus-api itself is ever expected to be embedded or ported across multiple hosting shapes (unlikely given its role as a single REST backend), reconsider whether Hexagonal Architecture would be justified there too.

## Action Items

1. [ ] Configure the InversifyJS container and bindings for Controllers, Services, Repositories, and the Engine Client
2. [ ] Define one Repository per catalog entity (Skill, Enhancement, Magic, MeleeWeapon, RangedWeapon, Firearm, DefensiveEquipment)
3. [ ] Detail REST route names and payloads for the simulation and attribute-conversion endpoints (currently TBD) in the FDD
