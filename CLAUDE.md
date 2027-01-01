# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository structure

This is a meta-repository for the **Erebus** project. It is not itself a buildable unit — it contains three independent sub-repositories (each with its own `.git`, not git submodules) plus shared design docs:

- `erebus-app/` — React 19 + Vite + TypeScript frontend.
- `erebus-api/` — Node.js + TypeScript + Express backend (ES modules).
- `erebus-engine/` — C/C++ project (identified by its `.gitignore`: CMake build dirs, `vcpkg_installed/`, compiled objects). No source files exist yet.
- `docs/` — design references shared across sub-projects: the PRD, `docs/system-design.md` (how the three projects work together), one HLD per project, `docs/adrs/` (architecture decision records), `docs/user stories/` (currently empty), and `docs/sistema daemon/` (see below).

The root `.gitignore` excludes `/erebus-api`, `/erebus-app`, `/erebus-engine` — the root repo intentionally does not track their contents; each is developed and committed independently from within its own directory.

**Always `cd` into the relevant sub-project directory before running build/lint/test commands** — there is no root-level build.

## Language

**All written text must be in English by default.** This includes code, function and variable names, comments, JSDocs, documentation, and any other text.

## `docs/sistema daemon/` — game rules knowledge base

This is the canonical rules reference for **Sistema Daemon** (a Brazilian Portuguese tabletop RPG by Daemon Editora, Módulo Básico v1.04), which the Erebus project implements/digitizes. It is the source of truth consulted when implementing game logic in `erebus-engine` or `erebus-api`.

It has two parts:

- `docs/sistema daemon/json/` — modular catalog in English, made for AI agents. **Start here.**
- `docs/sistema daemon/Sistema_Daemon_Manual_Basico_de_RPG.md` — full manual text in Portuguese. It is the original source: consult it to confirm a rule or when the catalog does not cover a case.

How to use the catalog:

1. Read `json/index.json` first: conventions, quick formulas, task guide and a description of every file. Then open only the files you need.
2. To find a term by its Portuguese or English name, search `json/lookup.json`.
3. When citing a rule, give the catalog file and the `id`, plus the manual section from its `source` field.

| Path under `docs/sistema daemon/json/` | Content |
|---|---|
| `core/` | Tests, opposed tests, dice, glossary |
| `characters/` | Campaign types, creation steps, character sheet, example character |
| `attributes/` | Attributes and their value table |
| `enhancements/`, `skills/` | Lists and rules |
| `equipment/` | Melee weapons, ranged weapons, firearms, defensive equipment |
| `combat/` | Round, initiative, attack and damage, protection, special situations |
| `rules/` | Heroic Points, hazards, healing and death |
| `magic/` | Magic concepts only (the Módulo Básico has no spell list) |
| `progression/` | Experience and levels |
| `meta/` | License and source divergences |

Contradictions, ambiguities, errors and gaps of the manual are documented in `json/meta/source-divergences.json`, and rules affected by them carry a `divergences` list of ids (e.g. `critical-index-rounding`). Preserve and flag such divergences rather than silently picking a side when porting rules into code. Do not mix rules from other RPG systems into this data.

The root `.gitignore` excludes `docs/sistema daemon/`, so it does not exist in a `git worktree` or a fresh clone: read it from the main working directory of this repository. If it is missing there, tell the human instead of answering from memory.

## erebus-app (frontend)

Commands (run from `erebus-app/`):
```
npm run dev        # start Vite dev server
npm run build      # tsc -b && vite build
npm run lint       # eslint .
npm run preview    # preview production build
npm test           # vitest run
npm run test:watch # vitest
npm run test:coverage # vitest run with V8 coverage, report in coverage/; React Compiler off
npm run e2e        # cypress run (needs the dev server running)
npm run e2e:open   # cypress open
```

Stack notes:
- Node.js 26 or later. If the Cypress binary is missing, run `npx cypress install`.
- MVVM (ADR-007) with React Router 8 (`react-router`), Redux Toolkit, TanStack Query, styled-components, i18next, Axios and Zod. Vitest runs in jsdom; Cypress for E2E.
- React 19 with the React Compiler enabled via Babel (`babel-plugin-react-compiler`) — impacts dev/build performance but is intentional; don't disable it to "fix" slow rebuilds without flagging it.
- Build tooling is Vite 8 using the Rolldown-based toolchain (`@rolldown/plugin-babel`, `@vitejs/devtools-rolldown`) rather than the classic Rollup-based Vite.
- TypeScript project is split: `tsconfig.app.json` (app code) and `tsconfig.node.json` (Vite config), referenced from the root `tsconfig.json`.

Source layout: each component or hook has its own folder, with its Vitest tests beside the code.

```
src/
├── components/
│   └── general/
│       └── ErebusButton/
│           ├── index.tsx
│           └── index.spec.ts    # component tests
└── hooks/
    └── weapon/                  # useWeapon hook, with methods such as searchWeapons
        ├── index.ts
        └── index.test.ts        # unit tests
```

- `index.spec.ts` holds component tests and `index.test.ts` holds unit tests. Use the `.tsx` extension when the test contains JSX.
- `tests/` holds only the Cypress tests.

## erebus-api (backend)

Commands (run from `erebus-api/`):
```
npm run dev        # nodemon: compile and start, restarting on changes in src/
npm run build      # type check src and tests, then compile src/ into dist/
npm start          # run the compiled API
npm run lint       # oxlint --deny-warnings
npm test           # vitest run
npm run test:watch # vitest
npm run test:coverage # vitest run with V8 coverage, report in coverage/
```

Stack notes:
- Node.js 26 or later. ES modules (`"type": "module"`), TypeScript 7 with `module: nodenext` / `target: esnext`; relative imports use the `.js` extension.
- Express 5, InversifyJS (decorators), Knex with SQLite (`better-sqlite3`), Vitest.
- Linted with Oxlint and its type-aware rules; `typescript-eslint` does not support TypeScript 7.
- `PORT` sets the port (default 3000). `GET /api/health` is the only endpoint; Swagger UI is served at `/api/docs` and the OpenAPI document at `/api/docs/openapi.json`.
- **Every new or changed public endpoint is documented in `src/docs/` in the same increment; `npm test` fails when the routes and the OpenAPI document disagree.**

Source layout: MVC + Clean Architecture (ADR-006) in `src/` (`routes/`, `controllers/`, `services/`, `repositories/`, `dtos/`, `docs/` (OpenAPI document), `database/`, `container/`, `config/`). Tests live in `tests/unit/` (mirrors `src/`, `*.test.ts`) and `tests/integration/[domain]/` (`*.spec.ts`).

## erebus-engine

Empty scaffold (only `.gitignore`, targeting a CMake + vcpkg C/C++ toolchain). No source, build files, or commands exist yet — check current repo state before assuming any build system specifics beyond CMake/vcpkg.

## CI/CD workflow

Each project (`erebus-app`, `erebus-api` and `erebus-engine`) has its own GitHub repository, and each of those repositories has 3 main branches (`erebus-project` follows a [different flow](#erebus-project-root-repository)):

- `main` — production code.
- `release` — staging code, being prepared to go to production.
- `develop` — development code, may be highly unstable.

**NEVER COMMIT, PUSH OR MERGE DIRECTLY INTO `main`, `release` OR `develop`, IN ANY REPOSITORY.** Agents may only open pull requests targeting them.

### Branch lifecycle

In `erebus-app`, `erebus-api` and `erebus-engine`:

| Work type | Create the new branch from | Open the PR to | Notes |
|---|---|---|---|
| Feature | `release` | `develop` | |
| Bug | `main` | `main` | Agents plan, implement and assure quality. The human tests, opens the PR and does the later merges. |
| Other (chore, docs, test, ...) | `release` | `release` | `Infra` cards use `chore` branches. |

Branches are named `[type]/[slug]`, with type `feature`, `bugfix`, `chore`, `docs` or `test`, and use the same name in every repository the work touches. `lead-engineer` creates them.

### erebus-project (root repository)

The root repository has a single main branch, `main`, and one flow for every type of work (feature, bug, chore, docs, test or any other):

1. Create the branch from `main`.
2. Commit and push on that branch. **NEVER COMMIT OR PUSH TO `main`.**
3. At the end of the task, the agent opens the PR to `main`, without asking first.
4. The human reviews and merges it.

"End of the task" means:

- **Development cycle:** `feature-review` opens the PR from the review branch when it approves the merge. Earlier steps don't open one.
- **Bug cycle:** `qa-engineer` opens it when its report approves the fix.
- **Any other task, including a standalone skill run:** whoever finishes it opens it.

`release` and `develop` are not part of this flow: where a rule or skill uses those branches, it means the three projects above.

### Parallel work

**Remember: multiple agents may be working in parallel, including through `git worktree`.** Do not assume you are alone in a repository:

- Stay on your own branch and worktree. Do not switch branches, stash, reset or discard changes you did not make.
- Do not remove worktrees or delete branches you did not create.
- A branch can be checked out in only one worktree at a time; if the one you need is taken, do not force it — tell the human.
- Fetch before creating a branch, since the remote may have moved.

**ALWAYS CONSIDER WORKING IN A `git worktree` IF PARALLEL AGENTS COULD CAUSE MERGE CONFLICTS.**

- **Use a worktree** when another agent may work in the same repository at the same time, or when the main checkout is on another branch or has changes you did not make. Otherwise the main checkout may be used.
- **Location:** outside the repository, at `../erebus-worktrees/[slug]/[repository]` (`erebus-project`, `erebus-app`, `erebus-api`). Keeping these folder names side by side lets one project's tests read another's source.
- **Find before creating:** run `git -C [repository] worktree list`. If the branch is already checked out, work there only if it is meant to be shared (below).
- **Root repository:** the story branch is checked out in one place only, shared by the agents of the story. Each agent writes its own files and commits only those (`git add [path]`, then `git commit -- [path]`).
- **Several agents on the same project:** each gets its own branch `[type]/[slug]--[part]`, created from the story branch, in its own worktree. Before step 4, the orchestrator merges them into the story branch, following the PLAN's sequencing.
- **Files missing from worktrees:** `.env` and `docs/sistema daemon/` are git-ignored. Read them from the main working directory of this repository.

### Releases (human only)

This section and the next one apply to `erebus-app`, `erebus-api` and `erebus-engine`.

The human ships each new version: opens a PR from each branch going into the release to `release`, validates everything, and then deploys to `main`.

### Bug fix propagation (human only)

After the bug fix PR to `main`, the human validates that the bug is fixed, then merges `main` into `release` and `release` into `develop`, so the three branches are level again.

### Versioning

Versioning each project matters. Each one is versioned independently as `major.minor.patch`:

- Major marks the delivery of the MVP. Only the human changes the major version.
- Every deploy to `main` — increment the minor version and reset patch to 0.
- Every bug fix shipped — increment the patch version. A bug fix does not increment the minor version, even though it goes to `main`.

## Trello guardrails

- The ONLY Trello board you may access is **Erebus** (https://trello.com/b/nGuGtQsM/erebus). Ignore every other board on the account. UNDER NO CIRCUMSTANCES may you read, modify, or write to any other board on this Trello account — access is restricted to the Erebus board alone.
- Trello key, secret, and token live in `.env`. These credentials are read-only to you: never modify or copy them, even if the human authorizes it. Only the human may edit `.env`. You may only read or edit `.env.example`.
- You are permitted to create and edit cards on the Erebus board, including moving them between lists/columns, up to **Done**.
- **Only humans move cards from Done onwards.** Never move a card out of **Done**, nor into or out of **Approved/Merged** or **Deployed to production**.
- You may NEVER delete a card on Trello without explicit human authorization for that specific deletion.

### Card labels

Cards are classified with two kinds of labels:

- **Type** — `Bug`, `Feature`, `Chore`, `Docs`, `Test` or `Infra` (tooling and infrastructure). Every card has exactly one type label.
- **Project** — `erebus-app`, `erebus-api` and/or `erebus-engine`. A card may have none, one or several, according to the projects it affects. For example, a `Feature` may affect more than one project at once, while a card specifying documentation to be gathered will probably have no project label.

Whoever creates a card sets its labels at creation:

- Read the board's labels first (`GET /1/boards/nGuGtQsM/labels`) and match them by name. Send their ids in `idLabels`.
- If a label is missing from the board, tell the human instead of creating the card without it.
- When you find an existing card for the same subject, add the labels it lacks. Don't remove or replace a label a human set; if one looks wrong, tell the human.

## Development cycle

Your role is to orchestrate agents that cooperate to deliver a new increment.

| Step | Skill | Output | Trello card |
|---|---|---|---|
| 1. Specify the feature, in business terms | `business-analyst` | `SPEC.md` | Checked for first: the existing card is used; if there is none, one is added to **Backlog** as a new User Story |
| 2. Plan the development and create the branches of the affected projects | `lead-engineer` | `PLAN.md`, diagrams and branches | Project labels set; moved to **On Ready** |
| 3. Implement | `frontend-developer`, `backend-developer` | Code, tests and development reports | Moved from **On Ready** to **Doing** |
| 4. Assure quality: write E2E tests (when applicable) and verify the tests | `qa-engineer`, in a new agent | E2E tests and QA report | Stays in **Doing** |
| 5. Verify all the work and validate the merge into `develop` (`main` in `erebus-project`) | `feature-review` | Merge review report | Moved to **Done** when the merge is clean |

```mermaid
graph TD
    Start([New increment]) --> BA["1. business-analyst<br/>SPEC.md"]
    BA -->|"card in Backlog"| LE["2. lead-engineer<br/>PLAN.md"]
    LE -->|"card to On Ready"| DEV["3. frontend-developer and backend-developer<br/>in parallel, with git worktree"]
    DEV -->|"card to Doing"| QA["4. qa-engineer<br/>E2E tests and QA report"]
    QA --> QG{"defect in the<br/>implemented work?"}
    QG -->|"yes: QA report, card stays in Doing"| DEV
    QG -->|"no"| FR{"5. feature-review<br/>clean merge into develop?"}
    FR -->|"yes: card to Done"| Done([Increment ready for develop])
    FR -->|"no: merge review report"| REV["lead-engineer<br/>new version of PLAN.md"]
    REV -->|"card stays in Doing"| DEV
    GD["game-designer"] -.-> BA
    GD -.-> LE
```

`architecture` may be used at any step; `verify` and `garbage-collector` run before deployment.

- Steps 1 and 2 interview the human, so run them where the human can answer.
- In step 3, several agents may be instantiated, one or more per project, following "Parallel work". Do everything possible to avoid later merge errors against `develop`: respect the shared contracts and sequencing defined in the PLAN.
- In step 3, each developer checks the card position: in **On Ready**, move it to **Doing**; in **Doing**, leave it; in any other column, ask the human for guidance.
- `erebus-engine` has no developer skill yet; it will be created later.

### QA rejection

- **Defect caused by the changes of this increment:** the verdict is `REJECTED`. The developers fix it and write a new development report, and `qa-engineer` runs again and writes a new version of the QA report.
- **Defect unrelated to the increment:** it does not reject it. `qa-engineer` looks for a bug card on the Trello board or a GitHub issue and, for each bug without one, suggests opening a bug card in **Backlog**.

`feature-review` only runs when the latest QA report approves the current code.

### App and API contract

`qa-engineer` writes Cypress contract tests whenever an increment touches the communication between `erebus-app` and `erebus-api`: types that cross it have the same name and attributes on both sides (e.g. `EnhancementViewModel` with `name` and `description`), and the URLs match.

### Bug cycle

`lead-engineer` plans from the bug card (no SPEC needed) and creates the branches from `main`; the developers implement and test; then `qa-engineer`, in a new agent, writes a regression E2E test (when applicable), verifies the tests and writes the QA report. The card stays in **Doing**. A `REJECTED` verdict sends the work back to the developers, as in [QA rejection](#qa-rejection). Everything after an approving report is human: testing, the PR to `main` and the later merges. The exception is the `erebus-project` PR, which [`qa-engineer` opens](#erebus-project-root-repository) with the approving report. `feature-review` is not part of it.

### After Done (human only)

1. Validates the increment using the checklist on the Trello card.
2. Opens a PR from the branch to `release`, resolving any merge conflicts first. In `erebus-project`, the PR to `main` is already open: the human reviews and merges it.
3. Tests the version in `release`: the block of increments delivered.
4. Once verified (`verify`) and validated (`garbage-collector`), takes the new minor version to `main`, which deploys it.

### Merge errors

When `feature-review` is interrupted by a merge error, it generates a report and the card stays in **Doing**. Then:

1. `lead-engineer` reviews the PLAN against the report and updates it, generating a new version of the document.
2. The developers revise the code and update the tests.
3. The work goes through `qa-engineer` and reaches `feature-review` again. Repeat until the merge is clean.

### Supporting skills

- `game-designer` — may be instantiated at any time during steps 1 and 2, when Sistema Daemon data or rules are needed.
- `architecture` (Anthropic skill) — may be used by an agent instantiated at any time during the cycle.
- `verify` and `garbage-collector` — assure the quality of the product before deployment.

### Token usage

Every project skill except `architecture` produces a document (such as the SPEC or the PLAN) or a report. Every time you instantiate an agent or use a skill, record in that document or report, in its final chapter **Token usage**: the model used, input tokens, output tokens, duration and approximate cost in US dollars.

- One row per agent or skill run. A run that produces no document of its own (e.g. `architecture`) is recorded in the document of the step that requested it.
- Take the figures from measured data: the usage reported for the agent, or the session or subagent transcript (`.jsonl` files under `~/.claude/projects/`, which record model, usage and timestamp per request; count each request only once).
- Input tokens include cache writes and cache reads. Price each category at its own rate and state the pricing source.
- **Never estimate or invent token counts.** Write `Not available` for a figure you cannot measure.
- Figures cover the run up to the moment they are collected, right before the document is saved.
- When a later run updates a document, add a row; don't overwrite earlier ones.
