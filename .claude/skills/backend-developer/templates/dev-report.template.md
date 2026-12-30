# Backend Development Report: [Feature Name]

**Card:** [card code] · **Slug:** [slug] · **Branch:** feature/[slug]
**Sub-project:** erebus-api
**Date:** [date YYYY-MM-dd]
**Plan:** [PLAN.md](../../user%20stories/[slug]/PLAN.md)

## Summary

[One paragraph: what was implemented and the overall approach taken, in plain English.]

## Scope implemented

- [ ] [Acceptance criterion 1, copied/paraphrased from the Trello card or SPEC]
- [ ] [Acceptance criterion 2]
- [ ] [...]

## Architecture notes

[How the implementation maps onto MVC + Clean Architecture with InversifyJS (ADR-006): Controllers/routes, Services, Repositories, Engine Client, DTOs, container bindings. Call out any new abstractions and why they were necessary.]

## API contract

| Method | Route | Request | Response | Errors |
| ------ | ----- | ------- | -------- | ------ |
| [GET] | [/path] | [params/body] | [status + shape] | [status + condition] |

[Write "No public contract changes." if not applicable.]

## Files changed

Paths are relative to `erebus-api/`.

### Added

- `[path]` — [one-line purpose]

### Modified

- `[path]` — [what changed and why]

## Dependencies and configuration

[New or updated packages, npm scripts, TypeScript/Vitest/DI configuration, environment variables. Write "None." if not applicable.]

## Deviations from the PLAN

[List any point where the implementation diverged from `PLAN.md`, with the reason. Write "None — implementation follows the PLAN as written." if there were none.]

## Library/API references consulted

[Any Context7 MCP lookups made during implementation — library name and what was confirmed. Write "None." if not applicable.]

## Tests

### Baseline (before implementation)

[Summary of the test run made before any change, listing red tests. Write "No baseline available — no tests existed." if not applicable.]

### Unit tests

- `tests/unit/[path]/[Component].test.ts` — [what it covers, what is mocked]

### Integration tests

- `tests/integration/[domain]/[ComponentAComponentB].spec.ts` — [the two components under test, what is mocked]

### Fixed tests

- `[path]` — [why it was broken and how it was fixed, per the PLAN]. Write "None." if not applicable.

### Final results

```
[Paste the relevant Vitest summary output, e.g.:
 Test Files  X passed (X)
      Tests  Y passed (Y)
]
```

### Remaining red tests

[Pre-existing failures outside the PLAN's scope. Write "None." if the suite is fully green.]

## Build

[Build command and result.]

## Commits

- `[short hash]` — [commit message] (erebus-api)

## Known limitations / follow-ups

[Anything intentionally left out of scope, technical debt introduced, or suggested follow-up work. Write "None identified." if not applicable.]

## Token usage

[One row per agent or skill run, following "Token usage" in `CLAUDE.md`. Use measured figures only; write "Not available" otherwise.]

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| [what was done] | [name] | [model ID] | | | | |
| **Total** | | | | | | |

**Pricing source:** [where the rates came from, or "Not available"]
