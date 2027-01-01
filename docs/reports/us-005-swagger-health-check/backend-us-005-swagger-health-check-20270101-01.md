# Backend Development Report: Swagger documentation and Health Check

**Card:** US-005 · **Slug:** us-005-swagger-health-check · **Branch:** feature/us-005-swagger-health-check
**Sub-project:** erebus-api
**Date:** 2027-01-01
**Plan:** [PLAN.md](../../user%20stories/us-005-swagger-health-check/PLAN.md)

## Summary

`GET /api/health` replaces the hello world. An OpenAPI 3.1 document written as typed TypeScript is served with Swagger UI at `/api/docs`, and a test fails when the routes and the document disagree. `CLAUDE.md` and the API HLD record the rule.

## Scope implemented

- [x] Documentation page and OpenAPI description, public, without login, showing version 0.1.0
- [x] `GET /api/health` answers 200 with the exact message; `GET /api/hello` answers 404
- [x] "Try it out" returns 200 and the message
- [x] Available from the build and from `npm run dev`; `/api/docs` works without the trailing slash
- [x] A test fails for an undocumented route or a documented route that does not exist
- [x] `CLAUDE.md`, API HLD and erebus-api README updated
- [x] No hello world code or test remains
- [x] Build, lint and tests succeed

## Architecture notes

Controller → Service (ADR-006), bound in the InversifyJS container. `createApiRouter` gathers the feature routers without a path, so the coverage test can read their full paths. The documentation router is mounted apart, at `/api/docs`.

## API contract

| Method | Route | Request | Response | Errors |
| ------ | ----- | ------- | -------- | ------ |
| GET | /api/health | none | 200 `{ "message": string }` | none specific |
| GET | /api/docs/ | none | 200 Swagger UI (`/api/docs` and `/api/docs/index.html` answer 301 to it) | none |
| GET | /api/docs/openapi.json | none | 200 OpenAPI 3.1 | none |

## Files changed

Paths are relative to `erebus-api/`.

### Added

- `src/docs/openapi.ts`, `src/docs/paths/health.ts`: OpenAPI document
- `src/routes/index.ts`, `src/routes/health.routes.ts`, `src/routes/docs.routes.ts`: routes
- `src/controllers/HealthController.ts`, `src/services/HealthService.ts`, `src/dtos/HealthDto.ts`: Health Check
- Tests listed below

### Modified

- `src/app.ts`, `src/container/`: mount the documentation and bind the Health Check
- `package.json`, `README.md`

### Removed

- The hello controller, service, DTO, route and tests

## Dependencies and configuration

`swagger-ui-express` ^5.0.1; dev: `@types/swagger-ui-express` ^4.1.8, `openapi-types` ^13.1.1. `scarfSettings.enabled: false` disables the install analytics of `@scarf/scarf`.

## Deviations from the PLAN

- `HEALTH_MESSAGE` lives in `dtos/HealthDto.ts`, not in the service, so the documentation does not import a decorated class.
- `/api/docs/index.html` redirects to `./`. Without it, the assets of `swagger-ui-dist` served their sample page, which loads a document from an external site. Found while verifying.
- `AppRoutes.spec.ts` stubs the controller (an integration test covers two components only); the exact message is asserted in the service and controller-service tests.

## Library/API references consulted

No Context7 lookup returned documentation for `swagger-ui-express`; its behaviour was confirmed with a prototype during planning and on the running API.

## Tests

### Baseline (before implementation)

7 files, 13 tests, all passing.

### Unit tests

- `tests/unit/services/HealthService.test.ts`: exact message
- `tests/unit/controllers/HealthController.test.ts`: status and body, service mocked
- `tests/unit/container/index.test.ts`: bindings, container mocked
- `tests/unit/docs/openapi.test.ts`: version and paths, `node:fs` mocked

### Integration tests

- `tests/integration/health/HealthControllerService.spec.ts`: controller and service
- `tests/integration/health/HealthRoutesController.spec.ts`: routes and controller, service mocked
- `tests/integration/health/AppRoutes.spec.ts`: app and routes, controller stubbed
- `tests/integration/docs/DocsRoutes.spec.ts`: documentation routes and Swagger UI
- `tests/integration/docs/OpenApiCoverage.spec.ts`: routes and document

### Fixed tests

None.

### Final results

```
 Test Files  11 passed (11)
      Tests  24 passed (24)
```

### Remaining red tests

None.

## Build

`npm run build` and `npm run lint` succeed.

## Commits

- `c53f68b` chore: set the API version to 0.1.0 (erebus-api)
- `594b95f` feat: add Swagger documentation and replace hello world with a Health Check (erebus-api)

## Known limitations / follow-ups

- The Health Check does not check the database or the engine (out of scope).

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Reading, implementation, tests, documents and report | backend-developer | claude-sonnet-5-6 | 525,353 | 15,897 | 1.6 min | 0.24 |
| **Total** | | | 525,353 | 15,897 | 1.6 min | 0.24 |

**Pricing source:** https://platform.claude.com/docs/en/about-claude/pricing (rates read 2027-01-01, as recorded for US-002). USD per million tokens, as input / 5 min cache write / 1 h cache write / cache read / output: claude-sonnet-5-6 2 / 2.50 / 4 / 0.10 / 10.
