# Feature Review - us-002-landing-page

**Verdict:** APPROVED (not run: erebus-api and erebus-engine checks, neither is affected)
**Date:** 2027-01-01 11:29
**User Story:** [US-002 - Landing Page](https://trello.com/c/K97NSbI9)
**PLAN:** `docs/user stories/us-002-landing-page/PLAN.md`

## Summary

The story replaces the erebus-app "hello world" with the landing page at `/`, in two languages and two themes. The story branches of erebus-project and erebus-app were merged into review branches created from their integration branches. Both merges had no conflict, and build, lint, unit tests and Cypress tests pass on the merged app. The QA report (version 01, APPROVED WITH REMARKS) tested the current code commit of erebus-app (19bfe1e); the only erebus-project commit after the one it tested (e1f9d06) is the QA report itself.

**Note on `develop`:** `origin/develop` of erebus-app is four commits behind `origin/release` (the US-001 work and its review merge). The story branch was created from `release`, as `CLAUDE.md` requires, so this merge, and a PR from the review branch to `develop`, carry US-001 as well as US-002.

## Context read

- **ADRs:** ADR-007 (app MVVM and factory pattern), ADR-001 (engine and API integration, for the page copy)
- **Reports:** `frontend-us-002-landing-page-20270101-01.md`, `qa-us-002-landing-page-20270101-01.md`, and `docs/reports/general/health-check-202701011106.md`

## Branches and merge order

| # | Repository | Branch | Commit | Found in | Result |
|---|---|---|---|---|---|
| 1 | erebus-project | feature/us-002-landing-page | cf1590d | PLAN, reports, name, worktree | Merged (8103dd7) |
| 2 | erebus-app | feature/us-002-landing-page | 19bfe1e | PLAN, reports, name, worktree | Merged (46945b9) |

**Base:** erebus-project: `origin/stage` @ 30f8e13; erebus-app: `origin/develop` @ 365675b
**Review branch:** `review/us-002-landing-page-202701011125` - pushed in erebus-project and erebus-app
**Order rationale:** one branch per repository; the order across repositories is erebus-project, then erebus-app. Local and remote tips matched and no worktree had uncommitted changes.
**Left out:** None

## Checks on the merged result

| Repository | Conflict markers | Build | Lint | Tests | Notes |
|---|---|---|---|---|---|
| erebus-project | PASS | NOT RUN | NOT RUN | NOT RUN | Documentation only: nothing to build, lint or test. `git diff --check` is clean |
| erebus-app | PASS | PASS | PASS | Vitest 72/72, Cypress 35/35 | `npm install` (`package-lock.json` is git-ignored, so `npm ci` does not apply). The build warns that a chunk is over 500 kB, as the development report says |

The merged trees are identical to the story branch tips, because each base is an ancestor of its story branch. Cypress ran against a dev server started on the merged app and stopped afterwards.

**Files changed by more than one branch:** None

## Human verification

- **Trello card:** [US-002](https://trello.com/c/K97NSbI9) - moved to Done
- **Checklist:** created - Human Verification

| # | Check | Expected result |
|---|---|---|
| 1 | Run the review build: in erebus-app run `git fetch`, `git switch review/us-002-landing-page-202701011125`, `npm install`, `npm run dev`, then open http://localhost:5173 | the landing page opens at `/` with no "hello world" |
| 2 | Scroll the page | the nine sections appear: header, hero, highlights, problem, service (static search preview), campaign types, roadmap, API overview, footer |
| 3 | Click each header link (Service, Campaigns, Roadmap, API) and each hero button | the page scrolls to the matching section |
| 4 | Open http://localhost:5173/#roadmap in a new tab | the page opens at the roadmap |
| 5 | Open the page in a private window | it is in English and follows the operating system theme |
| 6 | Select PT-BR and toggle the theme, then reload | both choices are kept |
| 7 | Review the whole copy in English | reads correctly; nothing is presented as available that does not exist; no dates, durations, source levels, traceability, governing skill or campaign/period filter |
| 8 | Review the whole copy in Brazilian Portuguese | reads correctly and every text is translated (game book and setting titles stay in Portuguese) |
| 9 | Compare the Problem section (last paragraph), the erebus-app card and the "at least N" enemies / "1 / 20 years" cells with the SPEC | the wording, which departs from the mockup, is acceptable |
| 10 | Check the campaign types table and the search preview against the SPEC tables | same values; the preview controls cannot be used or focused |
| 11 | Compare the light theme side by side with `docs/design system/Erebus Landing.dc.html` | layout, colors and typography match, except the accent text of the inverted API band (#E0563B instead of #C43A22, for contrast), which you accept or reject |
| 12 | Compare the dark theme side by side with `docs/design system/Erebus Landing Dark.dc.html` | layout, colors and typography match |
| 13 | Open the footer links (wiki.daemon.com.br and the four GitHub repositories) and read the credits | every link opens; Daemon Editora and the Daemon License are credited |
| 14 | Open the page in Firefox (not tested yet) | same layout and behavior |
| 15 | Open the page in Safari (not tested yet) | same layout and behavior |
| 16 | Open the page on a real phone, in both themes (not tested yet) | readable, no horizontal page scroll; wide tables scroll inside their own box |
| 17 | Read and navigate the page with a screen reader and with the keyboard only (not tested yet) | headings, landmarks, tables and selectors are announced and reachable in a logical order |
| 18 | Before opening a PR to `develop`, note that it also carries the US-001 commits, which are in `release` but not in `develop` | you agree that they go together |

## Not verified

- Human copy review in both languages and comparison with the mockups.
- Firefox, Safari, real mobile devices, screen reader and full keyboard walkthrough.
- erebus-api and erebus-engine: not affected by the story (erebus-engine has no checkout).
- Known defects that predate the story, as recorded by QA: unknown routes show the default React Router error page ([US-003](https://trello.com/c/yJRUqIOw), Backlog); with blocked storage, the Vite DevTools script raises an unhandled rejection in the dev server (QA-01, no card yet; a Backlog bug card is suggested).
- `@vitest/coverage-v8` is not a dev dependency, so no project script measures the coverage gate (QA remark).

## Next steps

- PR from `review/us-002-landing-page-202701011125` to `develop` (erebus-app) and to `stage` (erebus-project): pending human confirmation. None was opened.

## Token usage

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Merge, checks, Trello and report | feature-review | claude-sonnet-5-6 | 1,001,131 | 11,699 | 3.7 min | 0.42 |
| **Total** | | | 1,001,131 | 11,699 | 3.7 min | 0.42 |

Measured from the subagent transcript up to the moment this report was saved.

**Pricing source:** https://platform.claude.com/docs/en/about-claude/pricing (rates as given to this run): claude-sonnet-5-6, USD per million tokens: input 2, cache write 2.50 (5 min) / 4 (1 h), cache read 0.10, output 10.
