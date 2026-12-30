# Consistency Review: rules, skills and documents against the development cycle

**Date:** 2026-12-30
**Branch:** `chore/create-agentic-workflow` @ `f679657`, including uncommitted changes
**Verdict:** the skills follow the general shape of the cycle, but **the cycle cannot yet run end to end**.

## Summary

Artifacts, step order, card movement and the return path after merge errors match the "Development cycle" in `CLAUDE.md`. The gaps are in the setup (branches and repositories), in what happens when QA rejects an increment, in parallel work, and in documents that contradict each other.

| Group | Open | Resolved |
|---|---|---|
| Blockers | 3 | 2 |
| Flow gaps | 6 | 0 |
| Skills against `CLAUDE.md` | 8 | 0 |
| PRD, HLDs, ADRs and design system | 8 | 0 |
| **Total** | **25** | **2** |

Items 2 and 4 were resolved in the working tree while this review was in progress. They keep their numbers.

## Scope

Reviewed: `CLAUDE.md`, the skills in `.claude/skills/` (compared with `.agents/skills/`), the PRD, the three HLDs in Markdown, the seven ADRs and `docs/design system/design-system.md`.

Not fully reviewed:

- Of the JSON documents, only `hld-erebus-api.json` was read in full. The others were only searched for terms.
- The design system HTML mockups and the content of `docs/sistema daemon/` were not read.
- No skill was executed and Trello was not accessed. The findings come from reading the files and inspecting the git repositories.
- The remote-tracking branches of the meta-repository were not fetched.

## 1. Blockers

| # | Finding | Status |
|---|---|---|
| 1 | `origin/release` and `origin/develop` of the meta-repository have no skills, no ADRs and no development cycle section in `CLAUDE.md`. `business-analyst` creates the feature branch from `release`, so the first feature would start without them. The current branch is 14 commits ahead of `origin/release`, plus the uncommitted changes. | Open |
| 2 | `docs/sistema daemon/` did not exist. It is now present, git-ignored, and `CLAUDE.md` and the skills point to its new layout. See the note below. | Resolved |
| 3 | No skill creates `feature/[slug]` in the sub-repositories. `business-analyst` creates it only in the root, while the developer skills require it and stop to ask. | Open |
| 4 | `.env` was missing, so no Trello step could run. It is now present (its content was not read or tested). | Resolved |
| 5 | Local copies are incomplete: `erebus-engine/` is not cloned, and `erebus-app` and `erebus-api` only know `main`, although their remotes already had `release` and `develop` when checked. A `git fetch` is needed. | Open |

**Note on item 2:** because the folder is git-ignored, it is absent from worktrees and fresh clones. `CLAUDE.md` says to read it from the main working directory, but the skills only give the relative path. Step 3 of the cycle runs in worktrees.

## 2. Flow gaps

| # | Finding | Suggested direction |
|---|---|---|
| 6 | A rejected QA does not prevent **Done**. The diagram goes from QA straight to `feature-review`, which reads the QA report but not its verdict. There is no path back to the developers when QA finds a defect. | Make `feature-review` require an approved QA verdict, and add the return path to the diagram. |
| 7 | Parallel work with worktrees is required by `CLAUDE.md` in step 3 but absent from the skills. Frontend and backend both write reports to the same root branch, which can only be checked out in one worktree. `business-analyst` and `lead-engineer` still run `git checkout` in the shared checkout. | Define branch and worktree names per agent, including where reports are written. |
| 8 | There is no bug flow. The branch table says bugs start from `main`, but the developer skills only know `feature/[slug]`. | Add a bug mode to the developer and QA skills. |
| 9 | App-to-API contract tests have no owner. The app HLD and ADR-007 ask for them in Cypress; `frontend-developer` must never write E2E tests, and `qa-engineer` does not mention them. | Assign them to `qa-engineer`. |
| 10 | The engine has no developer skill (already noted in `CLAUDE.md`). A PLAN with an engine block stops at step 3. | Create the skill before planning engine work. |
| 11 | The card moves to **Done** before the human validates and before the PR is merged. If `develop` moves, the review runs again with the card already closed. | Decide whether **Done** should wait for the merge. |

## 3. Skills against `CLAUDE.md`

| # | Finding |
|---|---|
| 12 | `verify` forbids only `main` and `release`, so it may commit to `develop`. `backend-developer` and `qa-engineer` mention only `main`. `frontend-developer`, `business-analyst` and `lead-engineer` state no prohibition. |
| 13 | `verify` and `garbage-collector` create cards without ensuring the mandatory type label or the project labels. |
| 14 | `game-designer` does not check the branch or commit its research, and a rule clarification produces no document where token usage could be recorded. |
| 15 | `frontend-developer` runs no build, lint or test baseline, and does not say in which repository to check the branch and commit. |
| 16 | `business-analyst` still calls `lead-engineer` "not yet created". |
| 17 | The skills are duplicated in `.agents/` and `.claude/`. The uncommitted changes were applied only to `.claude/`, so 11 files now differ and `.agents/` still points to the old `docs/sistema daemon/` layout. |
| 18 | `architecture` references files and skills that do not exist (`CONNECTORS.md`, `system-design`) and does not say where to save an ADR. |
| 19 | `qa-engineer` expects Vitest tests in `tests/vitest/`, while `backend-developer` uses `tests/unit/` and `tests/integration/`. |

## 4. PRD, HLDs, ADRs and design system

| # | Finding |
|---|---|
| 20 | **WebSocket against N-API.** ADR-001 superseded WebSocket, but the PRD is unchanged, `hld-erebus-api.md` still mentions it in logs and metrics, and `hld-erebus-api.json` still describes the old architecture throughout. |
| 21 | **Persistence.** The engine HLD says the API must persist results for audit; ADR-004 and the API HLD forbid persisting simulations. |
| 22 | **Characters.** The app HLD plans a `GET` in `CharactersGateway`, but under ADR-004 the server stores no characters. |
| 23 | **Targets.** The app HLD sets 99.9% availability for the API, against 98% in the PRD and API HLD, and p95 of 300 to 800 ms, against 150 ms elsewhere. |
| 24 | **Design system.** It requires `sourceLevel` and `source` on every record, which the API data model does not have. It references files that do not exist, including a different "ADR-001", and no skill tells an agent to read it. |
| 25 | **Outdated text.** The three HLDs say no ADR is registered, and `CLAUDE.md` says `docs/adrs/` is empty. There are seven ADRs. |
| 26 | **Version.** `erebus-api` is at `1.0.0`, but major 1 marks the MVP. |
| 27 | **Language.** The design system and `prd-erebus-ecosystem.json` are in Portuguese, against the English rule in `CLAUDE.md` (not yet committed). |

## Recommended order

1. **Items 1, 3 and 5:** without them the cycle does not start.
2. **Items 6, 7, 8 and 12:** they can let defective code advance or let agents interfere with each other.
3. **Item 17:** decide which skill folder is the source before editing any skill, or every fix has to be made twice.
4. **The remaining items:** mostly text adjustments.

## Decisions needed

- Should a rejected QA verdict block `feature-review`? Recommended: yes.
- Which skill folder is the source, `.claude/` or `.agents/`?
- Should the card move to **Done** only after the PR is merged into `develop`?

## Token usage

No subagent or skill was run. The row covers the main session, from the review request up to the moment this report was saved.

| Activity | Agent / skill | Model | Input tokens | Output tokens | Duration | Approx. cost (USD) |
| -------- | ------------- | ----- | ------------ | ------------- | -------- | ------------------ |
| Consistency review and report | Main session | claude-sonnet-5-6 | 1,346,813 (20 uncached, 156,044 cache writes, 1,190,749 cache reads) | 15,530 | 1 h 16 min elapsed, including idle time | Not available |
| **Total** | | | **1,346,813** | **15,530** | **1 h 16 min** | **Not available** |

**Pricing source:** Not available
