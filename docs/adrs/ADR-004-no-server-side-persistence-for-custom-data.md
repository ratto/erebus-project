# ADR-004: Never persist custom/transient data (characters, custom equipment, simulation payloads) server-side

**Status:** Accepted
**Date:** 2026-12-13
**Deciders:** Pedro Paixão

## Context

Phase 1 of the PRD excludes character creation/editing from erebus-app (catalog browsing only), and marks character creation (FR-006) and custom equipment creation (FR-007) as low-priority ("Could have") future features. Even when those features exist, the PRD states custom data (e.g. a custom magic weapon) must be stored only locally on the client, never persisted in the API's database. Separately, simulation/calculation inputs and outputs (FR-002, FR-004) flow through erebus-api and erebus-engine but are explicitly not stored by either: erebus-engine performs no persistence of its own, and the API's data flow for simulations shows no database write step. The PRD's security section also notes there is no authentication or user registration in this phase, which removes any natural owner for per-user persisted data.

## Decision

erebus-api's database (SQLite) stores only the read-only catalog entities (Skill, Enhancement, Magic, MeleeWeapon, RangedWeapon, Firearm, DefensiveEquipment). `Character` entities, custom equipment, and simulation/calculation payloads are treated as transient: they exist only in memory for the duration of a single request/response cycle (erebus-api, erebus-engine) or in the client's local storage (erebus-app). No server-side table or mechanism is built to persist any of these.

## Options Considered

### Option A: No server-side persistence for custom/transient data (chosen)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low — no user accounts, no per-user data model, no migration path for user-owned data |
| Cost | Low — no additional storage or backup requirements beyond the static catalog |
| Scalability | High for this constraint — stateless request handling, nothing to shard or replicate per user |
| Team familiarity | N/A — this is an omission of a capability, not a new technology |

**Pros:** Eliminates the need for authentication/authorization entirely (directly enables the "public API with no auth" decision, see ADR-005); keeps erebus-api stateless between requests, consistent with the single-instance SQLite topology (ADR-003); avoids building and securing a user-data model before there is any validated demand for cross-device sync.
**Cons:** Custom data (a player's homebrewed magic weapon, or eventually a saved character) does not sync across devices and is lost if local storage is cleared — an explicit, accepted trade-off in the PRD; forecloses features like "share my custom character with a friend" without a later, separate persistence feature.

### Option B: Persist custom data server-side, scoped per user

| Dimension | Assessment |
|-----------|------------|
| Complexity | High — requires user accounts/authentication, authorization checks, and a mutable per-user data model layered onto an otherwise read-only, public database |
| Cost | Higher — ongoing storage growth tied to user count, plus auth infrastructure |
| Scalability | Lower initially — introduces write concurrency and per-user state that the SQLite/single-instance choice (ADR-003) is not suited for |
| Team familiarity | Would require new tooling (auth, session/user management) not otherwise needed in this phase |

**Pros:** Enables cross-device sync and sharing of custom characters/equipment; a more conventional long-term product shape if monetized features are added later.
**Cons:** Directly conflicts with the PRD's explicit goal of keeping the system simple and avoiding user accounts; would require solving authentication/authorization before Phase 1 ships, which the PRD explicitly scopes out; adds write-concurrency pressure that compounds the SQLite scalability trade-off (ADR-003).

## Trade-off Analysis

The PRD's own justification is direct: "keeps the system simple and avoids the need for user accounts or authentication." This decision is a prerequisite for ADR-005 (public API with no auth) — without it, a public endpoint accepting arbitrary writes to shared storage would be an open abuse vector with no way to attribute or rate-limit by user. The accepted cost (no sync, data loss on cleared storage) is judged acceptable because Phase 1 explicitly excludes character creation/editing, and the features that would need this (FR-006, FR-007) are themselves only "Could have."

## Consequences

- Easier: no authentication/authorization system needs to be designed, built, or maintained in this phase.
- Easier: erebus-api and erebus-engine remain fully stateless per request, simplifying reasoning about concurrency and the single-instance deployment topology.
- Harder: any future feature requiring cross-device continuity (shared characters, saved custom equipment, campaign state shared between a GM and players) will require revisiting this decision together with authentication — it cannot be bolted on without first solving user identity.
- Revisit: if FR-006 (character creation) or FR-007 (custom equipment) are promoted beyond "Could have" and cross-device sync becomes a real user need, this ADR and ADR-005 (no-auth public API) must be reopened together.

## Action Items

1. [ ] Ensure erebus-app's local storage strategy for custom equipment/characters (once FR-006/FR-007 are built) is documented in the erebus-app FDD
2. [ ] Confirm no simulation/calculation payload (FR-002, FR-004) is logged in a way that constitutes de facto persistence (structured logs should capture metadata/trace IDs, not full payload bodies, unless a retention policy is explicitly defined)
