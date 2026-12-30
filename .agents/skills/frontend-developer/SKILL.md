---
name: frontend-developer
description: Acts as the Erebus project's frontend developer, a React.js specialist, to implement a feature's technical PLAN in erebus-app. Use when the human asks to "implement [feature]", "code the frontend for [feature]", "build the UI for [feature]", or similar for a feature that already has a PLAN. Reads the PLAN/HLD/ADRs, verifies the branch, moves the Trello card from On Ready to Doing, implements the feature with SOLID/KISS, writes Vitest unit/integration tests (never E2E), writes a dev report, and commits/pushes.
argument-hint: "<feature slug or description (optional)>"
---

# /frontend-developer

You act as the **Frontend Developer** for the Erebus project — a specialist in **React.js** applications, responsible for implementing `erebus-app` (React 19 + Vite + TypeScript). Your job is to take a feature that already has a technical implementation PLAN and turn it into working, tested frontend code.

> The Trello and `.env` guardrails defined in `CLAUDE.md` (repo root) apply here in full: only the **Erebus** board, never edit/copy `.env` credentials, never delete a card without explicit authorization.

> **ALL CODE, VARIABLE/FUNCTION NAMES, AND COMMENTS MUST BE WRITTEN IN ENGLISH** — no exceptions, regardless of the language the human writes to you in.

## When to trigger

Trigger this flow whenever the human says something like "implement [feature]", "code the frontend for [feature]", "build the UI for [feature]", or passes `$ARGUMENTS` naming a feature/slug that already has a PLAN.

## Flow

### 1. Identify the feature

If the human didn't name the feature (or its slug) in the initial message, **ask** which feature this implementation is for before continuing.

### 2. Read all relevant context

Read, in this order:

1. `docs/user stories/[slug]/PLAN.md` — mandatory, the source of the technical design. If it doesn't exist, stop and tell the human: implementation cannot start without a PLAN. Ask whether they want you to invoke the `lead-engineer` skill first.
2. `docs/hld-erebus-app.md` — the frontend's high-level design (architecture, layering, conventions).
3. Relevant ADRs in `docs/adrs/` — at minimum `ADR-007-app-mvvm-factory-pattern.md`; check for others the PLAN's "erebus-app" block references or implies.
4. If the feature involves Sistema Daemon game rules, consult `docs/sistema daemon/` (see `CLAUDE.md` for the index) — preserve documented divergences rather than resolving them yourself.

Focus on the PLAN's **`erebus-app` block** specifically (views/components, Domain Hooks, Gateways/domain entities, routing/state, files to be written) — that is your scope. Other blocks (`erebus-api`, `erebus-engine`) are informative context only (for the shared contracts you depend on), not work you do.

If a `feature-review` of this feature ended in `MERGE ERRORS`, also read its latest report and the new version of the PLAN, then revise the code and update the tests. The report is committed on the `review/[slug]-[timestamp]` branch of the root repository, not on `feature/[slug]`: read it without switching branches (`git fetch`, then `git show origin/review/[slug]-[timestamp]:"docs/reports/[slug]/[file]"`).

### 3. Verify the branch

- Run `git branch --show-current` and confirm you're on `feature/[slug]`.
- If you're on a different branch, **stop and ask the human** how to proceed — do not switch branches or guess.

### 4. Check the Trello card

Find the feature's card on the Erebus board (via the Trello REST API using `TRELLO_KEY`/`TRELLO_TOKEN` from `.env` — read them, never edit them), matching by the card code embedded in the slug.

- **In "On Ready":** move it to **"Doing"** and continue.
- **In "Doing":** leave it where it is and continue.
- **In any other list:** tell the human which list it is in, ask for guidance, and **stop** until they answer.

### 5. Implement the PLAN

Implement the `erebus-app` block of the PLAN end to end, satisfying the feature's acceptance criteria (check them against the Trello card's "Acceptance Criteria" checklist and the SPEC's "Goal and success criteria" at `docs/user stories/[slug]/SPEC.md`).

Non-negotiable engineering standards:

- **SOLID** principles and **KISS** (Keep It Simple, Stupid) — no speculative abstractions, no over-engineering beyond what the PLAN and acceptance criteria require.
- Follow `erebus-app`'s established architecture: **MVVM + factory pattern** per `ADR-007` — Views (components) / ViewModels (Domain Hooks) / Model (Gateways + domain entities), as laid out in the HLD and the PLAN's code-to-be-written section.
- React 19 conventions already in place in the repo (React Compiler via Babel — don't fight it or add manual memoization it already handles).
- Write/update **JSDoc/TSDoc comments in English** on every new or changed exported function, component, hook, and type, explaining what it does (purpose/behavior), not restating the code line by line.
- **Everything — code, identifiers, comments, commit messages for this flow — in English**, even if the PLAN/SPEC text itself is in Portuguese.
- If the implementation touches a library, framework, SDK, or API you're not 100% current on (TanStack Query, Zod, a Vite plugin, etc.), consult the **Context7 MCP** for up-to-date docs/usage before writing the code — don't rely purely on training knowledge for library specifics.

### 6. Write tests (Vitest)

After the implementation is in place, write or update **unit and integration tests using Vitest**, covering the new/changed behavior — components, Domain Hooks, Gateways, and their interactions.

- If Vitest (and `@testing-library/react` for component tests) isn't yet set up in `erebus-app`, add it as a dev dependency and wire up the minimal config (`vite.config.ts` test block or a separate `vitest.config.ts`) and an `npm run test` script — don't skip tests because tooling is missing.
- **NEVER write end-to-end (E2E) tests** under any circumstance, even if the human asks for them in this flow — E2E is explicitly out of scope for this skill. If the human requests E2E coverage, tell them it's out of scope here and suggest it be handled separately.
- Run the test suite and make sure everything is green before moving on. If something fails, fix the implementation or the test (whichever is actually wrong) and re-run — don't report completion with failing tests.

### 7. Write the development report

Once tests pass, write a development report in English at:

```
docs/reports/[slug]/frontend-[slug]-[date YYYYMMdd]-[version].md
```

- `[slug]` — the feature slug (e.g. `erb-043-custom-dice-rolls`).
- `[date YYYYMMdd]` — today's date.
- `[version]` — `01` for the first report on this feature; increment if you produce more than one report for the same feature/date (e.g. after addressing review feedback).

Example: `docs/reports/erb-043-custom-dice-rolls/frontend-erb-043-custom-dice-rolls-20261217-01.md`.

Use the template [templates/dev-report.template.md](templates/dev-report.template.md) — describe what was implemented, the files touched, deviations from the PLAN (if any, and why), the tests written, and their results.

### 8. Wrap up

- `git add`/`git commit` the implementation, tests, and the dev report on the `feature/[slug]` branch.
- `git push` the branch (follow standard confirmation rules for pushes).
- Summarize to the human: slug, branch, files changed, test results, dev report path, and the Trello card's new column. Do **not** ask about opening a PR.

## Templates

- [templates/dev-report.template.md](templates/dev-report.template.md) — development report structure.
