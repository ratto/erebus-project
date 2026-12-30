# Development Report: [Feature Name]

**Card:** [card code] · **Slug:** [slug] · **Branch:** [type]/[slug]
**Sub-project:** erebus-app
**Date:** [date YYYY-MM-dd]
**Plan:** [PLAN.md](../../user%20stories/[slug]/PLAN.md)

## Summary

[One paragraph: what was implemented and the overall approach taken, in plain English.]

## Scope implemented

- [ ] [Acceptance criterion 1, copied/paraphrased from the Trello card or SPEC]
- [ ] [Acceptance criterion 2]
- [ ] [...]

## Architecture notes

[How the implementation maps onto the MVVM + factory pattern (ADR-007): Views, Domain Hooks (ViewModel), Gateways/domain entities (Model). Call out any new abstractions and why they were necessary.]

## Files changed

### Added

- `[path]` — [one-line purpose]

### Modified

- `[path]` — [what changed and why]

## Deviations from the PLAN

[List any point where the implementation diverged from `PLAN.md`, with the reason. Write "None — implementation follows the PLAN as written." if there were none.]

## Library/API references consulted

[Any Context7 MCP lookups made during implementation — library name and what was confirmed. Write "None." if not applicable.]

## Tests

### Unit tests

- `src/[hooks / gateways / ...]/[module]/index.test.ts` — [what it covers]

### Component tests

- `src/components/[group]/[Component]/index.spec.ts` — [what it covers]

### Results

```
[Paste the relevant Vitest summary output, e.g.:
 Test Files  X passed (X)
      Tests  Y passed (Y)
]
```

> End-to-end (E2E) tests are explicitly out of scope for this report — none were written.

## Known limitations / follow-ups

[Anything intentionally left out of scope, technical debt introduced, or suggested follow-up work. Write "None identified." if not applicable.]

## Token usage

[One row per agent or skill run, following "Token usage" in `CLAUDE.md`. Use measured figures only; write "Not available" otherwise.]

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| [what was done] | [name] | [model ID] | | | | |
| **Total** | | | | | | |

**Pricing source:** [where the rates came from, or "Not available"]
