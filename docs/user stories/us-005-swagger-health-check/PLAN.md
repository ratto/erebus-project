# PLAN: Swagger documentation and Health Check

**Card:** US-005 · **Slug:** us-005-swagger-health-check · **Branch:** feature/us-005-swagger-health-check
**Status:** Draft
**Version:** 01
**Date:** 2027-01-01
**Source:** [SPEC.md](SPEC.md)

## Summary

erebus-api gains a public API documentation and replaces its hello world with a Health Check. The OpenAPI 3.1 description is a typed TypeScript object in `src/docs/`, served by `swagger-ui-express` at `/api/docs` (page) and `/api/docs/openapi.json` (description). `GET /api/health` replaces `GET /api/hello`, following the Controller → Service flow of ADR-006. An automated test fails when a route and the document disagree, which enforces the "document every endpoint" rule. erebus-app and erebus-engine are not touched.

## Sub-projects involved

- [ ] erebus-app
- [x] erebus-api
- [ ] erebus-engine

The erebus-project documentation also changes.

## Branches

| Repository | Branch | Base | Worktree needed |
| ---------- | ------ | ---- | --------------- |
| erebus-project | feature/us-005-swagger-health-check | main | yes: already at `../erebus-worktrees/us-005-swagger-health-check/erebus-project` |
| erebus-api | feature/us-005-swagger-health-check | release | yes: already at `../erebus-worktrees/us-005-swagger-health-check/erebus-api` |

Both branches exist and are pushed. The erebus-api branch already has the version change to `0.1.0` (commit `c53f68b`). PRs: erebus-api to `develop`, erebus-project to `stage`.

## Diagrams

- [component-diagram.svg](component-diagram.svg): the components of erebus-api after this increment.
- [sequence-diagram.svg](sequence-diagram.svg): the Health Check request and the loading of the documentation.

---

## Block: erebus-api

### Description

Remove everything that is hello world, add the Health Check with the same layering, and add the documentation module. See the [component diagram](component-diagram.svg) and the [sequence diagram](sequence-diagram.svg).

### Technical details

**Endpoints**

| Method | URL | Response |
| ------ | --- | -------- |
| GET | `/api/health` | 200, `HealthDto` |
| GET | `/api/docs` | 301 to `/api/docs/` |
| GET | `/api/docs/` | 200, Swagger UI page; its assets are served by the API |
| GET | `/api/docs/openapi.json` | 200, the OpenAPI document |
| GET | `/api/hello` | removed, so 404 |

**Health Check**

- `HealthDto`: `{ readonly message: string }`.
- The message is a constant of the service: `System is up and running smoothly; grab a mug, the coffee is hot.`
- No input, no database or engine access.

**OpenAPI document**

- `openapi: '3.1.0'`, typed as `OpenAPIV3_1.Document` (`openapi-types`, type-only import).
- `info.title`: `Erebus API`. `info.version`: read from `package.json`, never written by hand. `info.description`: one short paragraph. `info.license.name`: `GPL-2.0-only`.
- `servers: [{ url: '/api' }]`, so the paths are written without the prefix and "Try it out" calls the same host that serves the page.
- One tag (`Health`), operation id `getHealth`, schema `components.schemas.HealthDto` with the exact message as `example`.
- Read the version with `readFileSync(new URL('../../package.json', import.meta.url))`. The relative path is the same from `src/docs/` and from `dist/docs/`. A JSON import would fail the build, because `package.json` is outside `rootDir`.

**Swagger UI**

- Register `/openapi.json` before `swaggerUi.serve`.
- Options: `customSiteTitle: 'Erebus API'` and `swaggerOptions: { validatorUrl: null }`, so the page never calls an external validator.
- Mount at `/api/docs` in `app.ts`, outside the API router, so the documentation does not have to document itself.

**Route aggregation and the documentation rule**

- `createApiRouter(container)` mounts every feature router with `router.use(child)`, without a path. Each child router declares its full path (`/health`).
- `tests/integration/docs/OpenApiCoverage.spec.ts` walks the stack of that router, collects `METHOD /path` (turning `:id` into `{id}`) and compares the set with the operations of the document. It fails in both directions: a route without documentation, and documentation without a route. It also asserts the set is not empty, so a change in the Express internals cannot make it pass silently.

**Dependencies**

- `swagger-ui-express` `^5.0.1` (dependency).
- `@types/swagger-ui-express` `^4.1.8` and `openapi-types` `^13.1.1` (dev dependencies).
- `swagger-ui-dist`, pulled in by `swagger-ui-express`, depends on `@scarf/scarf`, an install-time analytics package. Disable it with `"scarfSettings": { "enabled": false }` in `package.json`, **before** running `npm install`.

A prototype with Express 5.3.0, `swagger-ui-express` 5.0.1 and TypeScript 7.1.2 confirmed the type check, the redirect, the assets and the JSON route.

### Code to be written

```
src/app.ts                           -> createApp(container): mounts '/api/docs' and '/api'
src/routes/index.ts                  -> createApiRouter(container: Container): Router
src/routes/health.routes.ts          -> createHealthRouter(controller: HealthController): Router
src/routes/docs.routes.ts            -> createDocsRouter(document: OpenAPIV3_1.Document): Router
src/controllers/HealthController.ts  -> getHealth(_req: Request, res: Response): void
src/services/HealthService.ts        -> interface IHealthService { getHealth(): HealthDto }; class HealthService
src/dtos/HealthDto.ts                -> interface HealthDto { readonly message: string }
src/docs/openapi.ts                  -> createOpenApiDocument(): OpenAPIV3_1.Document
src/docs/paths/health.ts             -> healthPaths: OpenAPIV3_1.PathsObject; healthSchemas
src/container/types.ts               -> TYPES.HealthController, TYPES.HealthService (hello ones removed)
src/container/index.ts               -> bindings for the two types above
package.json                         -> new dependencies, scarfSettings
README.md                            -> Health Check example, documentation URLs, how to document an endpoint, docs/ in the layout

Delete: src/{controllers/HelloController.ts, services/HelloService.ts, dtos/HelloDto.ts, routes/hello.routes.ts}
Delete: every hello test under tests/

tests/unit/services/HealthService.test.ts
tests/unit/controllers/HealthController.test.ts
tests/unit/container/index.test.ts              (updated)
tests/unit/docs/openapi.test.ts                 (node:fs mocked for the version)
tests/integration/health/HealthControllerService.spec.ts
tests/integration/health/HealthRoutesController.spec.ts
tests/integration/health/AppRoutes.spec.ts      (/api/health exact text, /api/hello 404)
tests/integration/docs/DocsRoutes.spec.ts       (redirect, page, openapi.json)
tests/integration/docs/OpenApiCoverage.spec.ts
```

### Project documentation (erebus-project branch)

- `CLAUDE.md`, section "erebus-api (backend)": replace "`GET /api/hello` is the only endpoint." with the current endpoints and the rule: every new or changed public endpoint of erebus-api is documented in `src/docs/` in the same increment. Add `docs/` to the source layout.
- `docs/hld-erebus-api.md` and `docs/hld-erebus-api.json`: version 1.3; `swagger-ui-express` in the main technologies; an "API documentation" component; the Health Check, documentation page and OpenAPI description in the public interfaces; the same rule in the adopted patterns.

### Files/areas this block touches

- erebus-api: `src/`, `tests/`, `package.json`, `README.md`
- erebus-project: `CLAUDE.md`, `docs/hld-erebus-api.md`, `docs/hld-erebus-api.json`, the development report

---

## Cross-project conflict risk

- **Shared contracts that must be agreed before parallel work starts:** none. One developer (`backend-developer`) does the whole increment.
- **Blocks expected to touch overlapping files/areas:** none identified. The unmerged US-002 branch does not change `CLAUDE.md` or the API HLD.
- **Suggested sequencing/sync points:** `package.json` (with `scarfSettings`) and `npm install` first, then the Health Check, then the documentation, then the project documents.

## App and API contract

N/A. erebus-app does not call erebus-api.

## Testing approach

- **Unit (Vitest, London style):** service, controller, container bindings, OpenAPI document.
- **Integration (Vitest and supertest):** the files listed above; `OpenApiCoverage.spec.ts` is the guard of the permanent rule.
- **Manual check by the developer:** `npm run build` and `npm start`, then open `/api/docs/` in a browser and use "Try it out". Also `npm run dev`.
- **E2E and contract tests:** not applicable. Cypress lives in erebus-app, which does not change and does not call the API.

## Open technical questions

- None.

## Version history

| Version | Date | Change | Merge review report |
| ------- | ---- | ------ | ------------------- |
| 01 | 2027-01-01 | Initial plan | n/a |

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Proportionate check of the version change (no report) | verify | claude-sonnet-5-6 | 400,520 | 2,805 | 0.8 min | 0.09 |
| Interview, prototype, PLAN, diagrams and card | lead-engineer | claude-sonnet-5-6 | 968,657 | 18,299 | 3.5 min (includes waiting for answers) | 0.41 |
| **Total** | | | 1,369,177 | 21,104 | 4.3 min | 0.50 |

**Pricing source:** https://platform.claude.com/docs/en/about-claude/pricing (rates read 2027-01-01, as recorded for US-002). USD per million tokens, as input / 5 min cache write / 1 h cache write / cache read / output: claude-sonnet-5-6 2 / 2.50 / 4 / 0.10 / 10.
