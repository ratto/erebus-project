# ADR-002: Build erebus-engine in C++ with Hexagonal Architecture

**Status:** Accepted
**Date:** 2026-12-13
**Deciders:** Pedro Paixão

## Context

erebus-engine is the long-term core product of the Erebus ecosystem: a Sistema Daemon rules engine that must eventually be consumable not only by erebus-api (the MVP's only consumer) but also by external game engines and platforms (Unity, Unreal Engine, Roblox Studio, Nintendo Switch, Web, and others), none of which are built in the MVP phase. The engine owns no catalog data; it only receives fully-resolved domain data and returns computed results, acting purely as the deterministic rules authority.

The PRD states the engine must compile on Windows now, with Linux/macOS as future possibilities, and must be "agnostic to any external game engine, communicating through interfaces." The long-term business goal is to license and distribute other products built on top of the engine, which requires the engine to remain portable and embeddable across hosts that the team does not control the technology stack of (a C++/Unreal project, a C#/Unity project, a Switch SDK, a Node.js backend).

## Decision

Build erebus-engine as a standalone C++ (C++23) library using Hexagonal Architecture (Ports and Adapters). The Domain Layer (Entities, Domain Services, Domain Events) has no knowledge of any specific host platform. The Application Layer organizes Use Cases into Platform Adapters, one per consuming platform (e.g. a Node Native Adapter for erebus-api today; future Unity/Unreal/Switch adapters). Ports decouple Use Cases from Domain Services and decouple Domain Event delivery (via a dedicated `ReturnPort`/`ReturnAdapter`) from the calling system's protocol.

## Options Considered

### Option A: C++ with Hexagonal Architecture (chosen)

| Dimension | Assessment |
|-----------|------------|
| Complexity | High — requires disciplined separation of Domain/Application/Adapter layers and careful Port design before most consumers exist |
| Cost | No licensing cost; compiler toolchain (CMake + vcpkg) is free |
| Scalability | N/A (library, not a service) — "scalability" here means portability across host platforms and languages |
| Team familiarity | New native-binding surface (N-API) and architecture style for the team, but C++ itself is the natural fit for engine-level, AOT-compiled, platform-embeddable code |

**Pros:** Native interoperability with virtually any game engine or platform (C/C++ is the common denominator for Unity native plugins, Unreal, console SDKs); a pure Domain Layer with no platform dependencies can be reused unchanged as each future Platform Adapter is added; matches the PRD's explicit requirement to be "agnostic to any external game engine."
**Cons:** Higher development and maintenance complexity than a higher-level language (explicitly called out as the trade-off in the PRD); introduces an additional toolchain (CMake + vcpkg) and test stack (GoogleTest/GMock) distinct from the rest of the ecosystem (TypeScript/Vitest); the N-API native boundary with erebus-api is a real crash-isolation risk (see ADR-001); architectural overhead from Hexagonal Architecture plus Ports and Events is acknowledged as a risk when only one platform integration (erebus-api) currently justifies it.

### Option B: Higher-level language (e.g. TypeScript/Node, or C#) with a conventional layered architecture

| Dimension | Assessment |
|-----------|------------|
| Complexity | Lower — reuses the team's existing TypeScript stack and tooling, no native-binding layer needed for the MVP |
| Cost | No licensing cost |
| Scalability | Simpler to embed in erebus-api (same runtime, no N-API boundary) |
| Team familiarity | High — same language as erebus-api and erebus-app |

**Pros:** Faster MVP delivery; no native-exception-crossing-process-boundary risk; one fewer toolchain/test framework to maintain.
**Cons:** Would not be natively embeddable in Unity (C#, though closer), Unreal (C++), or console SDKs without a rewrite or a separate interop layer, directly undermining the stated long-term licensing/distribution goal across multiple external game engines; contradicts the PRD's explicit choice of C++ and the "agnostic to any external game engine" requirement.

## Trade-off Analysis

The PRD's own business goal — license and distribute engine-based products across multiple external platforms — only has a credible path if the engine is written in a language and structured in a way that embeds naturally into those platforms' native toolchains. C++ is the only option on the table that is a first-class citizen in Unreal, a standard native-plugin language for Unity, and generally portable to console SDKs. Hexagonal Architecture is the accompanying decision that makes that portability tractable: it isolates the one part of the system that must never change per platform (the Domain Layer and its rules) from the part that necessarily changes per platform (Adapters). The cost accepted is a heavier upfront architecture and an additional, less-team-familiar toolchain, which the PRD and HLD both acknowledge explicitly as the price of that future flexibility.

## Consequences

- Easier: adding a new platform integration later (Unity, Unreal, Switch) only requires writing a new Platform Adapter and Use Case group; the Domain Layer and its rules do not change.
- Easier: enforcing the "engine owns no catalog data" boundary, since Ports make the dependency direction (Use Case → Port → Domain Service) explicit and catalog resolution structurally cannot leak into the Domain Layer.
- Harder: onboarding and velocity in the MVP phase, since the team must apply an architecture style (Ports/Adapters/Events) sized for multi-platform support when only one consumer (erebus-api) exists; the HLD explicitly flags this as a risk to be mitigated by keeping the first Use Case group (attribute conversion) as a reference template before replicating the pattern.
- Harder: cross-process safety, since C++ running embedded in another host's process (Node via N-API today; potentially Unity/Unreal's own runtimes later) makes exception-boundary handling a recurring concern for every future adapter, not just the Node Native Adapter (see ADR-001).
- Revisit: simplify the Ports/Events granularity for the MVP if development velocity is significantly impacted, while preserving the Adapter boundary needed for future platforms (contingency already identified in the HLD).

## Action Items

1. [ ] Set up the initial CMake + vcpkg project, including node-addon-api and GoogleTest/GMock dependencies
2. [ ] Implement attribute conversion as the first end-to-end Use Case group (Node Native Adapter → Use Case → Port → Domain Service → Domain Event → ReturnPort/ReturnAdapter) as a reference template
3. [ ] Validate the chosen pattern is not overengineered for the MVP before replicating it across checks and both combat modes
4. [ ] Confirm Windows compilation works end-to-end before attempting Linux/macOS
