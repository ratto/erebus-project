# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository structure

This is a meta-repository for the **Erebus** project. It is not itself a buildable unit — it contains three independent sub-repositories (each with its own `.git`, not git submodules) plus shared design docs:

- `erebus-app/` — React 19 + Vite + TypeScript frontend.
- `erebus-api/` — Node.js + TypeScript backend (ES modules, currently just scaffolding — no source files yet beyond config).
- `erebus-engine/` — C/C++ project (identified by its `.gitignore`: CMake build dirs, `vcpkg_installed/`, compiled objects). No source files exist yet.
- `docs/` — design references shared across sub-projects: `docs/adrs/` (architecture decision records, currently empty), `docs/user stories/` (currently empty), and `docs/sistema daemon/` (see below).

The root `.gitignore` excludes `/erebus-api`, `/erebus-app`, `/erebus-engine` — the root repo intentionally does not track their contents; each is developed and committed independently from within its own directory.

**Always `cd` into the relevant sub-project directory before running build/lint/test commands** — there is no root-level build.

## `docs/sistema daemon/` — game rules knowledge base

This is the canonical rules reference for **Sistema Daemon** (a Brazilian Portuguese tabletop RPG by Daemon Editora, Módulo Básico v1.04), which the Erebus project implements/digitizes. It is the source of truth consulted when implementing game logic in `erebus-engine` or `erebus-api`.

- `docs/sistema daemon/data/index.json` — master index + quick formulas.
- `docs/sistema daemon/data/00-sistema/` — core mechanics, dice notation, glossary.
- `docs/sistema daemon/data/01-personagem/` — attributes, skills, character creation/leveling.
- `docs/sistema daemon/data/02-regras/` — tests/checks, opposed rolls, special rules.
- `docs/sistema daemon/data/03-combate/combate.json` — combat round, initiative, damage, crits.
- `docs/sistema daemon/data/04-equipamentos/equipamentos.json` — weapons, armor, equipment.
- `docs/sistema daemon/manual/` — full narrative manual text, indexed by `INDICE-SECOES.md` (line numbers).

Known source divergences are documented in that folder's `README.md` (e.g. critical-index rounding direction differs between sections and was preserved, not resolved) — preserve such divergences rather than silently picking a side when porting rules into code. Do not mix rules from other RPG systems into this data.

## erebus-app (frontend)

Commands (run from `erebus-app/`):
```
npm run dev       # start Vite dev server
npm run build      # tsc -b && vite build
npm run lint       # eslint .
npm run preview    # preview production build
```

Stack notes:
- React 19 with the React Compiler enabled via Babel (`babel-plugin-react-compiler`) — impacts dev/build performance but is intentional; don't disable it to "fix" slow rebuilds without flagging it.
- Build tooling is Vite 8 using the Rolldown-based toolchain (`@rolldown/plugin-babel`, `@vitejs/devtools-rolldown`) rather than the classic Rollup-based Vite.
- TypeScript project is split: `tsconfig.app.json` (app code) and `tsconfig.node.json` (Vite config), referenced from the root `tsconfig.json`.

## erebus-api (backend)

- ES modules (`"type": "module"`), TypeScript `module: nodenext` / `target: esnext`.
- No test runner configured yet (`npm test` is a placeholder that exits 1).
- `nodemon` is a dependency, implying `nodemon` (not `tsc --watch`) is the intended dev-loop runner once an entry point exists.

## erebus-engine

Empty scaffold (only `.gitignore`, targeting a CMake + vcpkg C/C++ toolchain). No source, build files, or commands exist yet — check current repo state before assuming any build system specifics beyond CMake/vcpkg.

## CI/CD workflow

Each project (`erebus-app`, `erebus-api` and `erebus-engine`) has its own GitHub repository, and each of those repositories has 3 main branches:

- `main` — production code.
- `release` — staging code, being prepared to go to production.
- `develop` — development code, may be highly unstable.

**NEVER COMMIT, PUSH OR MERGE DIRECTLY INTO `main`, `release` OR `develop`.** Agents may only open pull requests targeting them.

### Branch lifecycle

| Work type | Create the new branch from | Open the PR to | Notes |
|---|---|---|---|
| Feature | `release` | `develop` | |
| Bug | `main` | `main` | The human takes over once the PR is open. |
| Other (chore, docs, test, ...) | `release` | `release` | |

### Parallel work

**Remember: multiple agents may be working in parallel, including through `git worktree`.** Do not assume you are alone in a repository:

- Stay on your own branch and worktree. Do not switch branches, stash, reset or discard changes you did not make.
- Do not remove worktrees or delete branches you did not create.
- A branch can be checked out in only one worktree at a time; if the one you need is taken, do not force it — tell the human.
- Fetch before creating a branch, since the remote may have moved.

### Releases (human only)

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
- You are permitted to create and edit cards on the Erebus board, including moving them between lists/columns.
- You may NEVER delete a card on Trello without explicit human authorization for that specific deletion.
