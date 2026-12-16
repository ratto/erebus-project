# ADR-003: Use embedded, read-only SQLite as the catalog database

**Status:** Accepted
**Date:** 2026-12-13
**Deciders:** Pedro Paixão

## Context

erebus-api needs a source of truth for the Sistema Daemon catalog (weapons, skills, spells, upgrades). Per the PRD, the catalog is small (each category under 200 items, few columns), read-only from the API's perspective (all writes are out of scope — no character creation/editing or custom-equipment persistence in Phase 1), and there is no existing production system to migrate from. The PRD also sets a 98% uptime target and a p95 < 150 ms response budget for catalog queries, with pagination/filtering deliberately pushed to the client rather than the server.

## Decision

Use SQLite, embedded directly within the erebus-api process, accessed via Knex as the query builder, as the catalog database. The database is treated as read-only/query-only by the application: no runtime write paths for catalog data are built. The deployment topology is a single erebus-api instance with no horizontal replication, since SQLite's file-based model does not support easy multi-instance concurrency.

## Options Considered

### Option A: Embedded SQLite via Knex (chosen)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low — no separate database server to provision, configure, or operate |
| Cost | Effectively zero — no managed database service fees |
| Scalability | Low — file-based, single-writer model; does not support easy multi-instance concurrency |
| Team familiarity | Knex is already an established dependency; SQLite's SQL surface is familiar |

**Pros:** Matches the catalog's actual shape (small, read-only, no concurrent-write contention); zero infrastructure to stand up or pay for; trivially fast for sub-200-row, few-column tables, which helps meet the p95 < 150 ms target; ships inside the same deployable artifact as erebus-api, simplifying the MVP's single-instance topology.
**Cons:** Explicitly accepted lower scalability for any future scenario with higher volume or write concurrency; rules out horizontal replication of erebus-api without first replacing the database layer, which also shaped the decision to run erebus-engine embedded in-process rather than as an independently scalable service (see ADR-001).

### Option B: Managed/networked relational database (e.g. PostgreSQL, MySQL)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium-high — requires provisioning, connection pooling, migrations tooling, and a managed-service or self-hosted operational burden |
| Cost | Ongoing hosting cost, even for a tiny read-only dataset |
| Scalability | High — supports multi-instance concurrent access and horizontal scaling of the API tier |
| Team familiarity | Comparable; Knex supports both equally |

**Pros:** Would allow erebus-api to scale horizontally without a database-layer rework; natural fit if write-heavy features (character persistence, custom equipment) are added later.
**Cons:** Pure operational overkill for a catalog that is small, static per release, and explicitly read-only in this phase; adds latency (network round-trip to the database) and cost with no corresponding benefit for the MVP's actual access pattern; contradicts the PRD's own reasoning that "the catalog is small and read-only, so a lightweight embedded database is sufficient."

## Trade-off Analysis

The decision optimizes for the MVP's actual workload — a small, static, read-only catalog served by a single API instance — rather than for hypothetical future scale. The PRD names this trade-off explicitly: lower scalability for higher-volume or higher-concurrency scenarios is accepted in exchange for near-zero operational complexity and cost today. This decision is coupled to ADR-001 (engine embedded natively rather than over the network) and to the overall single-instance topology: none of erebus-api, erebus-engine, or SQLite is designed to scale horizontally in this phase, and all three decisions reinforce each other rather than being independent choices.

## Consequences

- Easier: zero database operations burden (no server to patch, back up, or scale) for the MVP.
- Easier: meeting the p95 < 150 ms catalog-query budget, since reads are local file I/O with no network hop.
- Harder: scaling erebus-api horizontally, since multiple instances cannot safely share one SQLite file for concurrent access; this must be revisited together with the engine-embedding decision (ADR-001) if load grows.
- Harder: introducing write-heavy features later (e.g. persisted character sheets, if FR-006/FR-007 are ever promoted out of "Could have"), since SQLite's single-writer model is a poor fit for that workload and would likely force a database migration.
- Revisit: if the 98% uptime target or p95 latency budget is missed under real load, or if any future requirement needs multi-instance write concurrency, replace SQLite with a networked database as part of a broader scaling pass (not a drop-in swap, since the single-instance topology assumption runs through multiple other decisions).

## Action Items

1. [ ] Define SQLite table schemas per catalog entity (Skill, Enhancement, Magic, MeleeWeapon, RangedWeapon, Firearm, DefensiveEquipment)
2. [ ] Confirm the chosen hosting environment (Netlify or AWS, still pending per both HLDs) supports a persistent, writable-at-build-time but read-only-at-runtime SQLite file
3. [ ] Document that catalog pagination/filtering is intentionally a client responsibility, not a server one, so this is not mistaken for a missing feature later
