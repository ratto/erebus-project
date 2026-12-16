# ADR-007: Structure erebus-app as MVVM with factory-pattern components and Domain Hooks

**Status:** Accepted
**Date:** 2026-12-13
**Deciders:** Pedro Paixão

## Context

erebus-app is a greenfield React 19 + Vite + TypeScript SPA and the exclusive consumer of erebus-api, serving as a compendium browser plus future test/combat/conversion simulators. It depends entirely on a backend (erebus-api) that is itself still scaffolding, so the frontend architecture needs to support parallel development against mocked data while keeping a clean contract boundary that can be validated once real endpoints exist (an explicit risk named in the HLD: "Full dependency on erebus-api, still in scaffolding stage"). The app also needs decoupling between UI rendering, reactive data-fetching/caching logic, and the HTTP transport layer, since catalog data flows through TanStack Query caching and PUT payloads flow through Zod validation before reaching Axios.

## Decision

Adopt MVVM adapted to React: the View is each component's TSX markup; the ViewModel is the reactive layer implemented as Domain Hooks (e.g. `useEnhancements`) plus domain entities mirroring the server's types; the Model is the framework-agnostic outer layer containing Gateways (Axios clients) that call erebus-api. Every component and hook is implemented as a factory, exposing readonly state and/or methods as a contract consumed by other factories, enforcing the flow `View <-> ViewModel <-> Model <-> erebus-api`.

## Options Considered

### Option A: MVVM with Domain Hooks and factory components (chosen)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium — adds a naming/structural convention (Domain Hooks, Gateways, factories) beyond default React idioms |
| Cost | No infra cost; purely a code-organization decision |
| Scalability | Scales well across many catalog entity types (Skill, Enhancement, Magic, MeleeWeapon, RangedWeapon, Firearm, DefensiveEquipment), since each gets a consistent Gateway + Domain Hook pair |
| Team familiarity | Factory pattern and strict View/Model decoupling are less common in idiomatic React but map cleanly onto hooks |

**Pros:** Strict decoupling between View and Model via Domain Hooks means Gateways can be mocked/stubbed while erebus-api is still scaffolding, directly mitigating the HLD's named risk around full backend dependency; a consistent per-entity Gateway/Hook contract makes it straightforward to add new catalog entity types later; Cypress contract tests can target the Gateway layer specifically, isolating "did the API contract change" failures from UI failures.
**Cons:** Factory-wrapping both components and hooks is extra ceremony compared to idiomatic React function components/hooks; imposes a convention the whole team must follow consistently to retain its benefit, with no compiler-enforced boundary preventing a View from reaching past its Domain Hook directly into a Gateway.

### Option B: Idiomatic React (hooks + data-fetching library) without an explicit MVVM/factory layer

| Dimension | Assessment |
|-----------|------------|
| Complexity | Lower — standard `useQuery`-in-component style, less naming/structural overhead |
| Cost | No infra cost |
| Scalability | Comparable for a small number of entities; less consistent as more catalog/domain entities are added without an explicit per-entity pattern |
| Team familiarity | Higher — closer to default React/TanStack Query usage patterns |

**Pros:** Faster to start, less upfront structure to agree on and enforce; smaller learning curve for contributors used to idiomatic React.
**Cons:** Without an explicit Gateway layer, it is easier for components to reach directly into Axios/TanStack Query calls, making it harder to mock the backend wholesale while erebus-api is still scaffolding, and harder to isolate contract-breakage tests (the HLD's other named risk: "Type contract breakage between frontend and erebus-api") to one clean seam.

## Trade-off Analysis

Both named architectural risks in the erebus-app HLD — contract breakage with erebus-api, and full dependency on a still-scaffolded backend — are mitigated specifically by having one clean, mockable seam (the Gateway layer) between the View/ViewModel and the network. MVVM with Domain Hooks is the structure that makes that seam explicit and enforceable by convention; a more idiomatic, hook-only approach would make the same mitigations possible in principle but without a consistent place to apply them per entity. The cost accepted is extra structural ceremony (factories, a dedicated Model layer) in exchange for a frontend that can be built and tested in parallel with a backend that does not exist yet.

## Consequences

- Easier: developing erebus-app in parallel with erebus-api, since Gateways can be swapped for mocks/stubs without touching Views or Domain Hooks.
- Easier: writing Cypress contract tests that isolate "the API changed" failures to the Gateway layer specifically.
- Easier: adding new catalog entity types, since each follows the same Gateway + Domain Hook + domain-entity-type triplet.
- Harder: keeping new contributors consistent with the factory convention for both components and hooks, since nothing in the React/TypeScript tooling enforces it structurally.
- Revisit: if the factory-pattern ceremony proves to slow down delivery without a corresponding testability/mockability payoff once erebus-api stabilizes, consider relaxing it to idiomatic hooks while keeping the Gateway seam itself.

## Action Items

1. [ ] Define the real endpoints exposed by erebus-api so Gateway mocks can be reconciled with the real contract
2. [ ] Specify Zod schemas per entity for PUT payloads
3. [ ] Implement Cypress contract tests between each Gateway and its corresponding erebus-api endpoint, wired into CI to block merges on divergence
4. [ ] Detail TSX components and Domain Hooks per feature (Compendium, Tests, Combat, Conversion Calculator) in the FDD/LLD
