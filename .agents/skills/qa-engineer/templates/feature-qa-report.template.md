# QA Report: [Feature Name]

**Card:** [card code] · **Slug:** [slug] · **Branch:** [type]/[slug]
**Date:** [date YYYY-MM-dd] · **Tests started at:** [HH:mm] · **Version:** [01]
**Spec:** [SPEC.md](../../user%20stories/[slug]/SPEC.md) · **Plan:** [PLAN.md](../../user%20stories/[slug]/PLAN.md)
**Development reports:** [links]

## User Story summary

[At most one paragraph: who needs what and why, and what was delivered.]

## Verdict

**[APPROVED / APPROVED WITH REMARKS / REJECTED / INCOMPLETE]** - [one or two sentences justifying it. Use INCOMPLETE when a relevant suite could not run.]

## Test results

### Versions tested

| Repository | Branch | Commit |
| ---------- | ------ | ------ |
| [erebus-app] | [branch] | [short hash] |

### Results by suite

| Project | Suite | Total | Passed | Failed | Skipped | Duration | Status |
| ------- | ----- | ----- | ------ | ------ | ------- | -------- | ------ |
| [erebus-app] | [Vitest / Cypress contract / Cypress e2e / Cypress regression / Cypress smoke] | | | | | | [PASS / FAIL / NOT RUN] |

**Coverage:** [lines / branches / functions per project, or "Not measured" with the reason]

**Stubbed endpoints:** [endpoints stubbed with `cy.intercept()`, or "None."]

### Quality gates

| Gate | Target | Result | Status |
| ---- | ------ | ------ | ------ |
| E2E smoke tests passing | 100% | | [PASS / FAIL / NOT EVALUATED] |
| All tests passing | ≥ 80% | | |
| Code coverage | ≥ 90% | | |

### Acceptance criteria

| Criterion | Covered by | Status |
| --------- | ---------- | ------ |
| [criterion from the card/SPEC] | [test file(s) and level, or "Not covered"] | [PASS / FAIL / NOT VERIFIED] |

## E2E tests written

[If none were written, say why.]

| Use case | Type | Test | Spec file | Result |
| -------- | ---- | ---- | --------- | ------ |
| [use case] | [Happy path / Edge case] | [test name] | `tests/cypress/[e2e / regression / smoke]/[...].cy.ts` | [PASS / FAIL / NOT RUN] |

### Supporting files

- `tests/cypress/support/pages/[Name]Page.ts` - [purpose]
- `tests/cypress/support/api/[Name]Api.ts` - [purpose]
- `tests/cypress/fixtures/[name].json` - [purpose]

### Setup and configuration changes

[Dependencies, scripts and config added or changed. Write "None." if not applicable.]

## Validation of developer tests

[Gaps, weak assertions, skipped tests, misplaced pyramid levels, and who should address each. Write "No issues found." if applicable.]

## Defects found

| ID | Severity | Origin | Description | Steps to reproduce | Expected | Actual | Failing test | Record |
| -- | -------- | ------ | ----------- | ------------------ | -------- | ------ | ------------ | ------ |
| [QA-01] | [Critical / High / Medium / Low] | [This increment / Unrelated] | | | | | | [card or issue link / suggested / declined / n/a] |

[Write "No defects found." if not applicable.]

## Flaky tests

[Test and observed behavior. Write "None observed." if not applicable.]

## Not tested and risks

[What was left out, why, and the risk of leaving it out. Write "None identified." if not applicable.]

## Commits

- `[short hash]` - [commit message] ([repository])

## Version history

| Version | Date | Change |
| ------- | ---- | ------ |
| 01 | [date] | Initial report |

## Token usage

[One row per agent or skill run, following "Token usage" in `CLAUDE.md`. Use measured figures only; write "Not available" otherwise.]

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| [what was done] | [name] | [model ID] | | | | |
| **Total** | | | | | | |

**Pricing source:** [where the rates came from, or "Not available"]
