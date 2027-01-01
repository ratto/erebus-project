# SPEC: Swagger documentation and Health Check

**Card:** US-005 · **Slug:** us-005-swagger-health-check · **Branch:** feature/us-005-swagger-health-check
**Status:** Draft
**Date:** 2027-01-01

## User Story

As a game developer who wants to integrate Erebus (persona Camila Rezende),
I want the Erebus API to publish its own interactive documentation and to tell me whether it is up,
so that I can learn and try its endpoints without reading its source code, and quickly rule out an outage when my integration fails.

## Business context

erebus-api has a single endpoint, the `GET /api/hello` placeholder created by US-001. It carries no business value, and the API has no documentation a consumer can open.

The PRD lists the lack of documentation as a risk for adoption by external developers, and Camila's pain point is engines with no documentation or quality guarantee. Publishing documentation now, while there is only one endpoint, means every catalog, simulation and calculation endpoint of FR-001, FR-002 and FR-004 is born documented instead of being documented afterwards.

The Health Check replaces the placeholder with an endpoint that has a purpose: anyone (a consumer, the team, a future hosting monitor) can confirm that the API is serving requests, which supports the 98% uptime target of the PRD.

References: `docs/prd-erebus-ecosystem.md`, `docs/hld-erebus-api.md`, ADR-005 (public API with no authentication), ADR-006 (API architecture).

## Goal and success criteria

- A developer opens the documentation of a running API in a browser, finds every public endpoint described and calls it from that page.
- `GET /api/health` answers status 200 with the JSON body `{ "message": "System is up and running smoothly; grab a mug, the coffee is hot." }`, with that exact text.
- No trace of the hello world endpoint remains: route, code, tests and README example.
- From this increment on, an endpoint of erebus-api is only done when it is documented.

## Scope

### In scope

- Install and configure Swagger in erebus-api.
- Interactive documentation page, public in every environment, production included.
- The machine-readable API description behind that page is also public, so that consumers can generate clients from it.
- Documentation of the Health Check: purpose, response status and response body.
- Replace `GET /api/hello` with `GET /api/health`.
- Record the permanent rule "document every new or changed endpoint" in the project documentation.
- Update the erebus-api README: Health Check example and where to find the documentation.

### Out of scope

- Checking the database or erebus-engine in the Health Check. It only states that the API process is serving requests; deeper checks are a future user story.
- Any change to erebus-app, including a link from the landing page to the documentation.
- Catalog, simulation or calculation endpoints.
- Authentication, rate limiting and CORS.
- Monitoring, alerting, logging, hosting and deployment.

## Business rules

- No Sistema Daemon rules are involved.
- The documentation is public and needs no authentication (ADR-005).
- The Health Check message is fixed and reproduced character by character: `System is up and running smoothly; grab a mug, the coffee is hot.`
- The Health Check reports availability of the API process only. A successful answer says nothing about the database or the engine.
- The documentation is written in English (project language rule).
- Every new or changed public endpoint of erebus-api must be reflected in the documentation in the same increment.
- `GET /api/hello` is removed, not deprecated: the API is not released and erebus-app does not call it.

## Dependencies and risks

- **Dependencies:** US-001 (development environment), ADR-005, ADR-006. Only erebus-api and the documents of erebus-project are affected; no app/API contract changes.
- **Risks:**
  - The public documentation exposes the whole API surface and lets anyone call it from the page. ADR-005 already accepts open access with no rate limiting.
  - Documentation that drifts from the real behaviour misleads consumers more than having none; the permanent rule above is the mitigation.
  - A Health Check that ignores the database can report a healthy system while catalog queries fail, once the catalog exists.

## Open questions

- Path of the documentation page and of the API description: for the PLAN (suggested: `/api/docs`).
- Where the permanent rule is recorded (`CLAUDE.md`, API HLD or both): for the PLAN.
- `erebus-api/package.json` declares version `1.0.0`, while `CLAUDE.md` says a major version marks the MVP, which has not been delivered. The documentation page normally shows an API version: the human decides which one, since only the human changes the major version.

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Interview, SPEC and card | business-analyst | claude-sonnet-5-6 | 709,359 | 8,571 | 5 min (includes waiting for answers) | 0.40 |
| **Total** | | | 709,359 | 8,571 | 5 min | 0.40 |

**Pricing source:** https://platform.claude.com/docs/en/about-claude/pricing (rates read 2027-01-01, as recorded for US-002). USD per million tokens, as input / 5 min cache write / 1 h cache write / cache read / output: claude-sonnet-5-6 2 / 2.50 / 4 / 0.10 / 10.
