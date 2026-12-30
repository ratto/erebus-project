# Full System QA Report

**Tests started at:** [YYYY-MM-dd HH:mm] · **Finished at:** [HH:mm]
**Branch:** chore/[slug]
**Environment:** [OS, Node, compiler/CMake versions, browser used by Cypress]

## Executive summary

**Overall status: [HEALTHY / AT RISK / FAILING / INCOMPLETE]**

[One paragraph: the general state of quality, the most serious problems and what could not be verified.]

## Versions tested

| Repository | Branch | Commit |
| ---------- | ------ | ------ |
| erebus-project | | |
| erebus-app | | |
| erebus-api | | |
| erebus-engine | | |

## Overall results

| Project | Suite | Total | Passed | Failed | Skipped | Pass rate | Duration | Status |
| ------- | ----- | ----- | ------ | ------ | ------- | --------- | -------- | ------ |
| erebus-app | Vitest (unit/component) | | | | | | | [PASS / FAIL / NOT RUN] |
| erebus-app | Cypress e2e | | | | | | | |
| erebus-app | Cypress smoke | | | | | | | |
| erebus-app | Cypress regression | | | | | | | |
| erebus-api | Vitest (unit) | | | | | | | |
| erebus-api | Vitest (integration) | | | | | | | |
| erebus-engine | GoogleTest (unit/integration) | | | | | | | |
| **Total** | | | | | | | | |

## Static checks and builds

| Project | Check | Result | Details |
| ------- | ----- | ------ | ------- |
| erebus-app | lint | | |
| erebus-app | build | | |
| erebus-api | build | | |
| erebus-engine | build | | |

## Coverage

| Project | Lines | Branches | Functions | Statements |
| ------- | ----- | -------- | --------- | ---------- |
| erebus-app | | | | |
| erebus-api | | | | |
| erebus-engine | | | | |

[Use "Not measured" with the reason. Then list the least covered modules.]

## Quality gates

| Gate | Target | Result | Status |
| ---- | ------ | ------ | ------ |
| E2E smoke tests passing | 100% | | [PASS / FAIL / NOT EVALUATED] |
| All tests passing | ≥ 80% | | |
| Code coverage | ≥ 90% | | |

## Test pyramid

| Level | Tests | Share |
| ----- | ----- | ----- |
| E2E | | |
| Integration / component | | |
| Unit | | |

[Assessment of the shape and any anti-pattern found.]

## Failures

| Project | Test | Error | Probable cause | Severity |
| ------- | ---- | ----- | -------------- | -------- |

[Write "No failures." if not applicable.]

## Test health

- **Flaky tests:** [list, or "None observed."]
- **Skipped / disabled tests:** [list with reason, or "None."]
- **Slowest tests:** [top entries]
- **Stubbed endpoints:** [endpoints stubbed with `cy.intercept()`, or "None."]

## Coverage gaps

[Features or use cases without adequate tests, by project.]

## Not run

| Project / suite | Reason |
| --------------- | ------ |

[Write "Every suite ran." if not applicable.]

## Comparison with the previous full report

[Link and changes in totals, pass rate, coverage and duration. Write "No previous report." if this is the first.]

## Recommendations

[Prioritized actions, each with the project concerned.]

## Token usage

[One row per agent or skill run, following "Token usage" in `CLAUDE.md`. Use measured figures only; write "Not available" otherwise.]

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| [what was done] | [name] | [model ID] | | | | |
| **Total** | | | | | | |

**Pricing source:** [where the rates came from, or "Not available"]
