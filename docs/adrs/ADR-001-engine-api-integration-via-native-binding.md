# ADR-001: Integrate erebus-engine into erebus-api via N-API native embedding, superseding WebSocket

**Status:** Accepted
**Date:** 2026-12-15
**Deciders:** Pedro Paixão

## Context

The PRD (FR-005, Architecture and approach) originally specified that erebus-api would communicate with erebus-engine asynchronously over WebSocket, with the API opening a persistent connection, sending processing requests through ports/interfaces, and receiving responses asynchronously, including reconnection-with-backoff and timeout handling (504 Gateway Timeout) as open hypotheses.

Both the erebus-api HLD and the erebus-engine HLD, written one day after the PRD, converge on a different integration model: erebus-engine is compiled as a native `.node` shared library via N-API/node-addon-api and embedded directly inside the erebus-api Node.js process. Calls from the API to the engine become in-process native function calls (synchronous/async function invocation) rather than messages over a network socket. Both HLDs explicitly flag this as a pending ADR that supersedes the PRD's WebSocket decision for the engine-api integration specifically.

Deployment topology for the MVP is a single erebus-api instance with no horizontal replication (driven independently by the SQLite choice, see ADR-003), which removes the main reason a network-based integration would be needed between API and engine at this stage.

## Decision

erebus-engine is embedded as an in-process native dependency inside erebus-api via N-API/node-addon-api, exposed through a Node Native Adapter compiled as a `.node` shared library. erebus-api's Engine Client calls the engine's Use Cases as ordinary native function calls. This replaces the WebSocket-based integration described in the PRD for the MVP's engine-api channel.

Any future platform (Unity, Unreal, Nintendo Switch, and others) continues to embed the engine natively within its own host process via a platform-specific adapter, following the same in-process pattern rather than a network protocol.

## Options Considered

### Option A: WebSocket between erebus-api and erebus-engine (original PRD decision)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium-high — requires connection lifecycle management, reconnection/backoff, message framing, and timeout handling (504) |
| Cost | Low infra cost, but added latency from network/socket overhead |
| Scalability | Engine could run as an independently deployable process, open to horizontal scaling of the engine tier later |
| Team familiarity | Requires building and maintaining a bespoke request/response correlation protocol over WebSocket |

**Pros:** Engine and API are deployable and scalable independently; aligns with the "future platform adapters" story if the engine were ever hosted as a standalone service.
**Cons:** Adds a full network boundary (serialization, connection drops, backoff, timeouts) for a single-instance MVP that does not yet need independent scaling; duplicates failure modes already handled by the SQLite-driven single-instance topology.

### Option B: N-API native embedding (chosen)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium — requires careful exception-boundary handling at the native binding and ABI/Node-version pinning, but no connection/session management |
| Cost | No extra infrastructure; no network hop |
| Scalability | Tied entirely to the host erebus-api process; cannot scale the engine independently of the API |
| Team familiarity | New surface area (N-API/node-addon-api), but no protocol design needed |

**Pros:** Removes network latency and connection-management complexity for the MVP; matches the single-instance deployment topology already implied by SQLite; simpler request/response flow (direct function call, no correlation-by-ID needed for the request/response itself).
**Cons:** A C++ exception crossing the native boundary without being caught could crash the entire Node.js process, not just fail one request; couples engine and API lifecycle (cannot deploy/restart/scale independently); revisiting this decision later to split them out requires rework of the Engine Client.

## Trade-off Analysis

The WebSocket approach buys independent deployability and scaling of the engine at the cost of protocol complexity (framing, reconnection, backoff, timeouts) that has no payoff while the system runs as a single erebus-api instance with an embedded SQLite database. The native-embedding approach trades that independent scalability away in exchange for a simpler, lower-latency MVP that is easier to reach the PRD's p95 < 150 ms target with, since no network hop is involved. The key new risk introduced is process-crash blast radius: an uncaught native exception can take down erebus-api entirely, which did not exist with a separately-deployed engine process reachable over a socket.

## Consequences

- Easier: request/response flow between API and engine (plain function calls, no connection state, no reconnection logic); latency budget is easier to meet since there is no network hop.
- Easier: deployment — one process to run and monitor for the MVP instead of two.
- Harder: isolating a native-boundary crash — every Node Native Adapter entry point must defensively catch C++ exceptions and convert them to controlled JS errors, and the API's Engine Client must add a second layer of defensive handling around every call.
- Harder: scaling the engine independently of erebus-api, or deploying them on different cadences/infrastructure, should that become necessary later (e.g. if engine compute becomes a bottleneck).
- Revisit: if boundary crashes cannot be fully eliminated through exception handling, isolate engine calls behind a worker thread or child process (contingency already identified in both HLDs).
- Revisit: if the engine's compute load grows to the point where it needs independent scaling, this decision should be reopened in favor of a network-based integration (WebSocket or otherwise).

## Action Items

1. [ ] Formally close the gap between the PRD (FR-005, WebSocket) and the implemented model by updating the PRD or marking FR-005 as superseded by this ADR
2. [ ] Implement the Engine Client as a thin wrapper around the Node Native Adapter, including native exception handling at the boundary
3. [ ] Pin and test the Node/N-API version combination actually used by erebus-api
4. [ ] Define the fallback plan (worker thread or child process isolation) as a tracked follow-up if boundary crashes are observed
