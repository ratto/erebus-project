# Feature Review - [slug]

**Verdict:** [APPROVED / MERGE ERRORS] [checks not run, if any]
**Date:** [YYYY-MM-dd HH:mm]
**User Story:** [card code and title](Trello card link)
**PLAN:** `docs/user stories/[slug]/PLAN.md`

## Summary

[One paragraph: what the feature does, what was merged and the outcome.]

## Context read

- **ADRs:** [list]
- **Reports:** [list of files in docs/reports/[slug]/]

## Branches and merge order

| # | Repository | Branch | Commit | Found in | Result |
|---|---|---|---|---|---|
| 1 | [repo] | [branch] | [hash] | [PLAN / report / card / name / worktree] | [Merged / Conflict / Already in base] |

**Base:** [repo: `origin/develop` (`origin/main` in erebus-project) @ hash, one line per repository]
**Review branch:** `review/[slug]-[timestamp]` - [pushed in which repositories / not pushed]
**Order rationale:** [why this order]
**Left out:** [branches not merged and why, or "None"]

## Checks on the merged result

| Repository | Conflict markers | Build | Lint | Tests | Notes |
|---|---|---|---|---|---|
| [repo] | [PASS / FAIL] | [PASS / FAIL / NOT RUN] | [PASS / FAIL / NOT RUN] | [passed/total or NOT RUN] | [pre-existing failures, reason for NOT RUN] |

**Files changed by more than one branch:** [file - branches, or "None"]

<!-- Keep the section below only when the verdict is MERGE ERRORS. -->

## Merge errors

### MR-01 - [short title]

- **Repository:** [repo]
- **Type:** [content / modify-delete / rename / add-add / build / lint / test]
- **Branches:** [branch merged] against [base or earlier branch]
- **Files:** [file:lines]
- **Commits:** [hash, author and subject of each side]

```
[conflicting hunk or error output]
```

**Cause:** [why the two sides are incompatible]

**How to solve:**
1. [step: which branch changes, what prevails or how to combine, and why (PLAN / ADR)]

**Decision needed:** [options for the human, or "None"]

**Note:** results obtained after a skipped branch are provisional: solving these errors may reveal others.

<!-- Keep the section below only when the verdict is APPROVED. -->

## Human verification

- **Trello card:** [link] - moved to Done
- **Checklist:** [created / updated] - [name]

| # | Check | Expected result |
|---|---|---|
| 1 | [action] | [result] |

## Not verified

- [what was not run or not covered, and why, or "Nothing"]

## Next steps

- [APPROVED: PR from the review branch to main in erebus-project, opened at link]
- [APPROVED: PR from the review branch to develop in each sub-project, pending confirmation / opened at link]
- [MERGE ERRORS: /lead-engineer revises the PLAN, the developers fix code and tests, /qa-engineer validates, then run /feature-review [slug] again]

## Token usage

[One row per agent or skill run, following "Token usage" in `CLAUDE.md`. Use measured figures only; write "Not available" otherwise.]

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| [what was done] | [name] | [model ID] | | | | |
| **Total** | | | | | | |

**Pricing source:** [where the rates came from, or "Not available"]
