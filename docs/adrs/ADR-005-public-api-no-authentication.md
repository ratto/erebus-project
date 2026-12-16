# ADR-005: Ship erebus-api as a public, unauthenticated API

**Status:** Accepted
**Date:** 2026-12-13
**Deciders:** Pedro Paixão

## Context

erebus-api serves a free, community-facing catalog and simulation service for Sistema Daemon, a tabletop RPG. There is no business model in this phase requiring user identity (the PRD's long-term monetization goal is licensing the engine to other products, not gating API access), and no personal data is collected. The PRD explicitly scopes "no authentication/authorization errors" as a known-error category for FR-001, and both the erebus-api and erebus-app HLDs independently confirm "not applicable" for authentication and authorization, relying only on CORS as an access boundary.

## Decision

erebus-api is public and requires no authentication or authorization. Access control is limited to CORS configuration between erebus-app and erebus-api. No rate limiting is implemented in this phase; the resulting abuse/scraping exposure is explicitly accepted as a risk rather than mitigated.

## Options Considered

### Option A: Public, unauthenticated API (chosen)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low — no auth middleware, token issuance, or session management to build |
| Cost | Low — no identity provider or auth infrastructure |
| Scalability | Simplifies caching and client integration (no per-user state to key cache entries on) |
| Team familiarity | N/A — this is the absence of a capability |

**Pros:** Matches the stated goal of a free, open-access community service; removes an entire category of implementation work (auth flows, token refresh, session storage) from the MVP; keeps the API trivially embeddable by third-party game developers (PRD's second target audience) without an onboarding/credentialing step.
**Cons:** Explicitly accepted exposure to abuse or scraping, mitigated only by CORS, which does not stop non-browser clients; no rate limiting means a request surge (malicious or accidental) can directly threaten the p95 < 150 ms target and the embedded SQLite/engine's single-instance capacity; this decision is also what makes ADR-004 (no server-side persistence of custom data) necessary, since authenticated ownership would otherwise be required to safely allow writes.

### Option B: API-key-gated public API

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium — requires key issuance/storage and per-request validation, but no full user accounts |
| Cost | Low-medium — key management infrastructure |
| Scalability | Enables basic abuse mitigation (per-key rate limiting) without full user identity |
| Team familiarity | Comparable; a smaller lift than full authentication |

**Pros:** Would allow basic rate limiting and abuse attribution per key without the complexity of full user accounts; still keeps the service free and open, just with lightweight friction.
**Cons:** Adds onboarding friction for the exact audience (RPG masters/players, external game developers) the PRD wants frictionless access for; contradicts the PRD's explicit "no registration" framing; still requires building and operating key-issuance infrastructure that has no other use in this phase.

## Trade-off Analysis

The PRD frames this as a direct trade: openness and simplicity now, accepted abuse exposure as the cost, with CORS as the only (acknowledged-insufficient against non-browser clients) mitigation. Given the 98% uptime target and p95 < 150 ms budget are hypotheses rather than contractually binding, and given the catalog data itself has no confidentiality requirement, the decision prioritizes the PRD's actual goal (frictionless community and developer access) over defensive posture. The risk is explicitly tracked in the PRD's own risk register ("Insufficient WebSocket performance... under load" and general abuse exposure) with a named contingency (reactive rate limiting) rather than a built-in safeguard.

## Consequences

- Easier: both erebus-app and any third-party integration (Unity, Unreal, Roblox developers per the PRD's target audience) can call erebus-api with zero credentialing step.
- Easier: no session or identity state to reason about across the single erebus-api instance.
- Harder: defending against request-volume abuse, since there is no rate limiting or per-caller attribution; a scraping run or malformed-retry loop can degrade latency for all users simultaneously, including legitimate ones.
- Harder: ever safely enabling writes (e.g. persisted custom characters) without first revisiting this decision together with ADR-004.
- Revisit: introduce reactive rate limiting if abuse is detected in production (already the PRD's own named contingency plan); revisit HTTPS-mandatory and authentication together if editable/shareable character sheets are ever exposed publicly (flagged as a risk in the erebus-app HLD).

## Action Items

1. [ ] Configure CORS correctly between erebus-app and erebus-api per the PRD's acceptance criteria
2. [ ] Decide whether HTTPS becomes mandatory before production (pending decision flagged in both erebus-api and erebus-app HLDs)
3. [ ] Define a monitoring signal (request volume per endpoint) that would trigger the reactive-rate-limiting contingency, even though it is not built proactively
