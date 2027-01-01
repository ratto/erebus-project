# Backend Development Report: Swagger documentation and Health Check (QA fix)

**Card:** US-005 · **Slug:** us-005-swagger-health-check · **Branch:** feature/us-005-swagger-health-check
**Sub-project:** erebus-api
**Date:** 2027-01-01
**Plan:** [PLAN.md](../../user%20stories/us-005-swagger-health-check/PLAN.md)

## Summary

Fixes defect QA-01 of the [QA report 01](qa-us-005-swagger-health-check-20270101-01.md): `/api/docs/%69ndex.html`, `index%2Ehtml` and `//index.html` still served the sample page of `swagger-ui-dist`. The documentation router now allows only the exact paths the page needs and answers 404 to everything else. The rest of report 01 of the developer still holds.

## API contract

`/api/docs/index.html` now answers 404 instead of 301. No other change.

## Files changed

- `src/routes/docs.routes.ts`: allowlist of page paths, redirect removed
- `tests/integration/docs/DocsRoutes.spec.ts`: seven spellings answer 404, page assets answer 200
- `tests/integration/health/AppRoutes.spec.ts`: the documentation is mounted by the application (a gap noted by QA)

## Deviations from the PLAN

Only the allowlisted files of `swagger-ui-express` are served.

## Tests

Before the fix: 24 of 24. After: 11 files, 36 of 36. `npm run build` and `npm run lint` succeed.

## Verification

On the built API: the spellings of `index.html` above, a trailing dot, the 8.3 short name and an encoded backslash answer 404; `/api/docs` answers 301; the page, the OpenAPI document and the style sheet answer 200. In headless Edge the page lists the Health Check and "Try it out" returns the message, with no external request and no console error.

During this check, the browser script first attached to a headless Chrome that another session had opened on debugging port 9333, and navigated its tab twice. It was left running. The results above come from a rerun on a browser of this session.

## Commits

- `513fa94` fix: serve only the files the documentation page needs (erebus-api)

## Known limitations / follow-ups

- The route coverage test does not see a route declared directly in `app.ts`. Routes belong in `routes/index.ts`.
- No test builds the application with the real container.

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| QA fix, tests, verification and report | backend-developer (includes verify) | claude-sonnet-5-6 | 832,828 | 4,815 | 1.7 min | 0.16 |
| **Total** | | | 832,828 | 4,815 | 1.7 min | 0.16 |

**Pricing source:** https://platform.claude.com/docs/en/about-claude/pricing (rates read 2027-01-01, as recorded for US-002). USD per million tokens, as input / 5 min cache write / 1 h cache write / cache read / output: claude-sonnet-5-6 2 / 2.50 / 4 / 0.10 / 10.
