# ADR-008: Document erebus-api with an OpenAPI document written in TypeScript, served by Swagger UI

**Status:** Accepted
**Date:** 2027-01-01
**Deciders:** Pedro Paixão

Card: [US-005](https://trello.com/c/6VU1tlfV).

## Context

erebus-api is public (ADR-005) and aims at external developers, for whom the PRD lists missing documentation as an adoption risk. Only one endpoint exists, but the catalog, simulation and calculation endpoints are still to come, so how the API is documented is decided once and repeated for each of them. Documentation that drifts from the code misleads more than none.

## Decision

- The API is described by an OpenAPI 3.1 document written as typed TypeScript objects in `src/docs/`, and served by `swagger-ui-express`: the page at `/api/docs`, the document at `/api/docs/openapi.json`.
- Both are public in every environment, production included.
- Every new or changed public endpoint is documented in the same increment. A test compares the routes with the document and fails when they differ.
- Only the files the page needs are served, by exact path. The rest of `swagger-ui-dist`, including its sample page, answers 404.
- The install analytics of `@scarf/scarf`, brought by `swagger-ui-dist`, stays disabled.

## Options Considered

### Option A: Typed TypeScript document (chosen)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low: plain objects and one library to serve them |
| Cost | One runtime dependency |
| Scalability | One module per feature in `src/docs/paths/` |
| Team familiarity | TypeScript only |

**Pros:** The compiler checks the structure; works the same from `src/` and `dist/`; no comment parsing.
**Cons:** The description lives apart from the route; request and response schemas repeat the DTOs by hand.

### Option B: JSDoc annotations read by swagger-jsdoc

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low to medium: file globs must match source and build |
| Cost | One more dependency |
| Scalability | Comments grow next to each route |
| Team familiarity | YAML inside comments |

**Pros:** Documentation sits beside the route.
**Cons:** No type checking; indentation mistakes silently drop content.

### Option C: Schemas in Zod, document generated (zod-to-openapi)

| Dimension | Assessment |
|-----------|------------|
| Complexity | Medium: a registry and a validation library |
| Cost | Two more dependencies |
| Scalability | One schema validates input and documents it |
| Team familiarity | Zod is used in erebus-app, not in the API |

**Pros:** Documentation and input validation cannot diverge.
**Cons:** No endpoint takes input yet, so it would be cost without use today.

## Trade-off Analysis

Option A trades proximity to the route for type safety and simplicity, and covers the proximity gap with a test. The test checks that each route is documented, not that the schemas match what the route returns. Option C closes that gap and becomes attractive once endpoints receive payloads (the simulation `PUT` endpoints).

## Consequences

- Easier: consumers read and try the API, and generate clients from the document.
- Harder: every endpoint now costs a documentation module, and schema accuracy depends on review.
- Harder: upgrading `swagger-ui-express` may change the files the page needs; the list of served paths must follow. Source maps answer 404.
- The whole API surface is visible to anyone, consistent with ADR-005.
- The coverage test only sees routes mounted without a path in `src/routes/index.ts`; routes declared in `app.ts` escape it.
- Revisit: Option C when the first endpoint with a request body is planned.

## Action Items

1. [x] Serve the document and add the coverage test (US-005)
2. [ ] Reassess Option C when planning the simulation endpoints
