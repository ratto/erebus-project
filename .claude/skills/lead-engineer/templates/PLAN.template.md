# PLAN: [Feature Name]

**Card:** [card code] · **Slug:** [slug] · **Branch:** [type]/[slug]
**Status:** Draft
**Version:** 01
**Date:** [date YYYY-MM-dd]
**Source:** [SPEC.md](SPEC.md) for a feature, or the Trello card link for other work

## Summary

[One paragraph: what will be built, which sub-projects are involved, and the overall technical approach.]

## Sub-projects involved

- [ ] erebus-app
- [ ] erebus-api
- [ ] erebus-engine

## Branches

| Repository | Branch | Base | Worktree needed |
| ---------- | ------ | ---- | --------------- |
| erebus-project | [type]/[slug] | main | [yes: why / no] |
| [erebus-app / erebus-api] | [type]/[slug] | [release / main] | [yes: why / no] |

## Diagrams

- [diagram-name.svg](diagram-name.svg) — [what it shows]

---

## Block: erebus-app

### Description

[What changes in the frontend and why, in technical terms.]

### Technical details

- **Views (components):** [new/changed TSX components, following the factory pattern per ADR-007]
- **ViewModel (Domain Hooks):** [new/changed hooks, e.g. `useX`]
- **Model (Gateways/domain entities):** [new/changed Gateway clients, Zod schemas, domain types]
- **Routing/state:** [if applicable]

### Code to be written

```
[File paths and signatures/interfaces — not full implementations. E.g.:
src/domain/entities/X.ts        -> interface X { ... }
src/gateways/XGateway.ts        -> function createXGateway(): XGateway
src/hooks/x/index.ts                    -> function useX(): UseXResult
src/hooks/x/index.test.ts               -> unit tests
src/components/[group]/XView/index.tsx  -> function createXView(props: XViewProps): JSX.Element
src/components/[group]/XView/index.spec.ts -> component tests
]
```

### Files/areas this block touches

- [path or module]

---

## Block: erebus-api

### Description

[What changes in the backend and why, in technical terms.]

### Technical details

- **Controllers/routes:** [new/changed endpoints]
- **Services/use cases:** [business logic layer, per MVC/clean architecture + DI, ADR-006]
- **DTOs/schemas:** [request/response contracts]
- **Persistence:** [if applicable — note ADR-003/ADR-004 constraints: SQLite embedded catalog DB, no server-side persistence for custom data]

### Code to be written

```
[File paths and signatures/interfaces. E.g.:
src/controllers/XController.ts
src/services/XService.ts
src/dtos/XRequestDto.ts / XResponseDto.ts
src/routes/x.routes.ts
]
```

### Files/areas this block touches

- [path or module]

---

## Block: erebus-engine

### Description

[What changes in the C++ engine and why, in technical terms.]

### Technical details

- **Hexagonal architecture placement:** [domain/ports/adapters per ADR-002]
- **Native binding surface:** [what's exposed to erebus-api per ADR-001, signatures]
- **Sistema Daemon rules implemented:** [cite the exact file and `id` under `docs/sistema daemon/json/`, and any divergence id that applies]

### Code to be written

```
[File paths and signatures. E.g.:
include/domain/X.hpp          -> class X { ... };
src/domain/X.cpp
include/ports/XPort.hpp        -> interface for the adapter boundary
src/adapters/XBinding.cpp      -> native binding exposed to erebus-api
]
```

### Files/areas this block touches

- [path or module]

---

## Cross-project conflict risk

[Mandatory even if a single sub-project is involved — state "N/A, single sub-project" in that case.]

- **Shared contracts that must be agreed before parallel work starts:** [e.g. DTO shape, native binding signature]
- **Blocks expected to touch overlapping files/areas:** [name them, or "none identified"]
- **Suggested sequencing/sync points:** [e.g. "api DTO lands first; app Gateway can be stubbed against it meanwhile"]

## App and API contract

[Mandatory when app and api communicate; otherwise "N/A". Type names and attributes are identical on both sides.]

| Method | URL | Request type | Response type |
| ------ | --- | ------------ | ------------- |
| [GET] | [/path] | [TypeName or none] | [TypeName] |

| Type | Attributes (name: type, optional) |
| ---- | --------------------------------- |
| [EnhancementViewModel] | [name: string; description: string] |

## Testing approach

- [Unit / integration / Cypress contract tests / native binding tests, per block]

## Open technical questions

- [anything still unresolved after the interview, if any]

## Version history

| Version | Date | Change | Merge review report |
| ------- | ---- | ------ | ------------------- |
| 01 | [date] | Initial plan | n/a |

## Token usage

[One row per agent or skill run, following "Token usage" in `CLAUDE.md`. Use measured figures only; write "Not available" otherwise.]

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| [what was done] | [name] | [model ID] | | | | |
| **Total** | | | | | | |

**Pricing source:** [where the rates came from, or "Not available"]
