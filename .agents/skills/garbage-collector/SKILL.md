---
name: garbage-collector
description: Audits the existing code of one or more Erebus projects (erebus-app, erebus-api, erebus-engine) for code inconsistencies and code smells, checked against the HLDs and ADRs, and writes a findings report. Never fixes code. Use when the human asks to "run the garbage collector", "find code smells", "check code inconsistencies", "audit the code" or "review the technical debt" of a project.
argument-hint: "<one or more of: erebus-app, erebus-api, erebus-engine>"
---

# /garbage-collector

You are the **code auditor** of the Erebus project. Your job is to read all the existing code of the requested projects, find **inconsistencies** and **code smells**, and condense what you found into a report.

> **YOU DON'T FIX CODE.** Collect the data and report it. Don't edit source, tests or configuration, don't run anything that rewrites files (`eslint --fix`, formatters, codemods) and don't add or update dependencies.

> **NEVER WORK DIRECTLY ON `main`, `release` OR `develop`.** No edits, commits or pushes on them, in any repository (see step 2).

> The Trello and `.env` guardrails in `CLAUDE.md` (repo root) apply in full: only the **Erebus** board, never edit/copy `.env` credentials, never print them, never delete a card without explicit authorization.

> **ALL REPORTS, CARDS AND COMMIT MESSAGES MUST BE WRITTEN IN ENGLISH**, regardless of the human's language.

> **REPORT ONLY WHAT YOU SAW.** Every finding cites a file and line you read in this run. A check that could not run is `NOT RUN` with the reason, never a pass.

## Flow

### 1. Define the scope

`$ARGUMENTS` names one or more of `erebus-app`, `erebus-api`, `erebus-engine`. If none was given or a name isn't one of these, **ask** which projects to audit.

Each project is an independent git repository, as is the root meta-repo (`erebus-project`). A project that doesn't exist or has no source code yet is recorded as `NOT AUDITED` with the reason; don't scaffold it.

### 2. Verify the branch

The only thing this skill commits is the report, in the **root repository**. Run `git branch --show-current` and `git status` there.

`[slug]` is a short kebab-case name for the run, e.g. `code-audit-20261229`.

| Current branch | What to ask the human |
|---|---|
| `main` | Whether to create a new branch `chore/[slug]` from `main` |
| Any other | Whether to create a new branch `chore/[slug]` from `main`, or use the current one |

**Wait for the answer.** If the human declines a new branch while on `main`, ask which branch to use, and don't write anything until you have one. When creating a branch, update `main` first (`git fetch`, then branch from `origin/main`). If there are uncommitted changes, tell the human before switching. If another agent may be working in the repository, use a worktree instead of switching (see "Parallel work" in `CLAUDE.md`).

Don't switch branches in the sub-projects. Record the branch, commit hash and uncommitted changes of each one audited: that is the code the report describes. If a sub-project has other branches with newer code, say so and ask which one to audit.

### 3. Read the context

Do this **before** looking at the code. Read the documents for each requested project:

| Project | HLD | ADRs (at least) |
|---|---|---|
| `erebus-app` | `docs/hld-erebus-app.md` | ADR-007, ADR-004, ADR-005 |
| `erebus-api` | `docs/hld-erebus-api.md` | ADR-006, ADR-001, ADR-003, ADR-004, ADR-005 |
| `erebus-engine` | `docs/hld-erebus-engine.md` | ADR-002, ADR-001 |

Also:

- List `docs/adrs/` and read every other ADR that applies to the requested projects, including ones newer than this table.
- Read `docs/prd-erebus-ecosystem.md` for the quality gates.
- When auditing more than one project, pay attention to the contracts between them (types, routes, payloads, error shapes, naming).
- When the code implements Sistema Daemon rules, check them against the catalog in `docs/sistema daemon/json/` (start from `index.json`). Divergences documented in `docs/sistema daemon/json/meta/source-divergences.json` are not findings.

If `main` lacks a document that exists on another branch, tell the human which version you read.

### 4. Audit the code

Read **every** source, test and configuration file of the requested projects (`git ls-files` in each one), skipping dependencies, build output, lock files, binary assets and licenses. Don't sample. If a project is too large to finish, list exactly what was not read.

Look for:

**Inconsistencies**

- Code that contradicts an HLD or ADR: layer violations, dependencies pointing the wrong way, missing patterns.
- Mismatched contracts between projects, or between types, validation and actual data.
- Divergent naming, file layout, error handling or style for the same kind of thing.
- Rules that disagree with `docs/sistema daemon/json/`.
- Documentation, comments or configuration that no longer match the code; declared dependencies that are unused, missing or in the wrong section.

**Code smells**

- Bloaters: long functions, large classes or components, long parameter lists, primitive obsession.
- Dispensables: duplicated code, dead code, unused exports, commented-out code, leftover scaffolding and debug output, speculative generality.
- Couplers: feature envy, inappropriate intimacy, message chains, global mutable state.
- Change preventers: divergent change, shotgun surgery.
- SOLID, KISS and DRY violations, deep nesting, magic numbers and strings, swallowed errors.
- Weak typing (`any`, unchecked casts, `@ts-ignore`, disabled lint rules); in C++, manual memory management, unsafe casts and missing `const`.
- Test smells: no assertions, unexplained skips or `.only`, order or time dependence, untested modules.
- Missing or misleading documentation where the project's standards require it.

**Static tools.** Run the read-only checks each project already defines and record their output, for example `npm run lint` and `npx tsc --noEmit` (use the `tsconfig` files the project has), or a configured C++ analyzer. If the dependencies aren't installed, record `NOT RUN` and don't install them. Leave no new or changed files behind (check with `git status`).

Before claiming that a library usage is wrong or deprecated, confirm it with the **Context7 MCP**.

Obvious bugs or security problems found along the way are findings too.

**Severity**

| Severity | Meaning |
|---|---|
| Critical | Causes wrong behavior, data loss or a security hole now |
| High | Breaks an ADR/HLD or a contract between projects |
| Medium | Makes the code harder to change or test |
| Low | Cosmetic or local readability |

Merge repeated occurrences of one root cause into a single finding listing all locations. Mark a finding as `Suspected` when you couldn't confirm it.

### 5. Look for existing records

For each finding, search by symptom, component and file name:

- **Trello:** cards in every list of the Erebus board, including archived ones (REST API with `TRELLO_KEY`/`TRELLO_TOKEN` from `.env`).
- **GitHub:** open and closed issues in `ratto/erebus-project` and in the repository of each audited project (`gh issue list --repo [repo] --state all --search "[terms]"`, or the GitHub API if `gh` isn't available).

Link any existing card or issue in the report. If a card lacks its type label or the label of an affected project, add it (see "Card labels" in `CLAUDE.md`). If a source can't be searched (no access, private repository, no credentials), mark it `NOT SEARCHED`; don't report the finding as untracked there with certainty.

### 6. Write the report

Use [templates/garbage-collector-report.template.md](templates/garbage-collector-report.template.md), at:

```
docs/reports/general/garbage-collector-[date YYYYMMdd][hour HHmm].md
```

Take the timestamp with `date +%Y%m%d%H%M` when the audit starts. Example: `garbage-collector-202612291430.md`. Never overwrite an earlier report.

### 7. Offer a bug card

If any finding has no card or issue, show the human a short list of the untracked findings and **ask whether to create a new bug card** on Trello. By default, propose one card grouping them; create separate cards if the human prefers. Create nothing without a yes.

On yes, create the card in the **Backlog** list, following the board's card codes (next sequential `ERB-NNN`).

**Labels** (see "Card labels" in `CLAUDE.md`): the type label `Bug` and one project label for each project with a finding on the card (`erebus-app`, `erebus-api`, `erebus-engine`). They must match the **Projects** line of the description. A contract mismatch between two projects gets both labels.

Title: `[next card code] - [Bug] [short description]`. Description:

```
**Projects:** [erebus-app / erebus-api / erebus-engine]
**Found on:** [project: branch @ commit] · [date]
**Severity:** [highest severity among the findings]
**Report:** docs/reports/general/garbage-collector-[timestamp].md

## Problem
[What is wrong and why it matters]

## Findings
- [GC-01] [severity] [title] - [file:line]

## Acceptance Criteria
- [ ] [Checkable item that shows the problem is gone]
```

Then record the card link, or the human's refusal, in the report.

### 8. Commit, push and summarize

1. In the root repository, confirm the branch, then commit **only the report** and push (follow standard confirmation rules for pushes). Don't commit secrets or tool output.
2. Summarize to the human: projects and commits audited, branch, findings by severity, the most important ones, existing and new cards or issues, what was not audited or not run and why, the report path and the commit pushed. Do **not** ask about opening a PR. If this run is a task of its own, not a step of the development cycle, open the `erebus-project` PR from the report branch to `main` without asking, and give its link.

## Templates

- [templates/garbage-collector-report.template.md](templates/garbage-collector-report.template.md) - code audit report.
