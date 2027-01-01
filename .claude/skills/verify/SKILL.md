---
name: verify
description: Verify a change by running the real application and trying to break it. Use before handing off any change in behavior, but not for docs-only or test-only changes.
argument-hint: "<change, feature slug or branch to verify (optional)>"
---

# /verify

Run the real application, use it as an end user would, try to break it, and report what you saw. Passing tests or reading the code is not verification. This is the gate that assures the quality and stability of an increment **before it is deployed**.

> **DEVELOPMENT AND TEST ENVIRONMENTS ONLY.** Before starting or calling anything, check what the configuration points to (env files, `NODE_ENV`, URLs, connection strings). If anything targets production or staging, or you can't tell, **stop and ask the human**.

> **YOU DON'T FIX BUGS.** Find them, record them and report them. Don't change application code.

> **NEVER WORK DIRECTLY ON `main`, `release` OR `develop`.** No edits, commits or pushes on them, in any repository.

> The Trello and `.env` guardrails in `CLAUDE.md` apply in full: only the **Erebus** board, never edit/copy `.env` credentials, never print them, never delete a card without explicit authorization.

> **ALL REPORTS, BUG CARDS, ISSUES AND COMMIT MESSAGES MUST BE WRITTEN IN ENGLISH.**

## When to use

Use before handing off any change in behavior. Skip it for docs-only or test-only changes, and say that you skipped it and why.

## Flow

### 0. Scope and branch

1. Identify the change to verify (diff, commits, PLAN or development report) and which projects it touches: `erebus-app`, `erebus-api`, `erebus-engine`. Each is its own git repository, as is the root meta-repo.
2. Run `git branch --show-current` and `git status` in the root and in each project involved.
3. Show the human the current branches, **ask which branch to work on**, and suggest a name such as `chore/[slug]`. Wait for the answer.
4. **Every new branch is created from `main` in the root repository and from `release` in the sub-projects** (`git fetch origin`, then `git switch -c [branch] --no-track origin/[base]`). If a repository doesn't have that branch, **stop and ask the human**; don't fall back to another base on your own. If another agent may be working in the repository, create the branch in a worktree instead (see "Parallel work" in `CLAUDE.md`).
5. If the change under test is not in `release` yet (it lives in a feature branch or is uncommitted), a new branch from `release` would not contain it. Say so and ask how to proceed; never stash, discard or merge on your own. The branch that receives the report (root repository) and the branch that holds the code under test may differ; record both.

Record the branch and commit hash of everything you run.

### 1. Bring up the environment

1. **Check what is already running** (listening ports, processes, `docker ps`). Reuse it, and **never start a second copy**. If what is running serves another branch or stale code, ask before restarting it.
2. Read the README, Makefile, Docker Compose file or `package.json` to learn how each project starts. Don't invent commands.
3. Install dependencies, start the services the app needs (database, cache, queue), apply migrations and seed data, then start the app.
4. Keep a **list of everything you start** (command, process or task id, port, container) so you can stop exactly that later. Run servers in the background.
5. Confirm the app is up with a real request or page load, not just a started process.

**If the environment doesn't come up**, show the error as it appeared, write the report with status `BLOCKED`, and finish (steps 5 and 6). A project that doesn't exist or has nothing to run yet is `NOT TESTED`, with the reason.

### 2. Use it like a real user

Go through the UI, the API or the CLI, as the change is exposed. For UI changes, drive a real browser. Start with the intended use of the change, then **try to break it**, covering each of these that applies:

| Attack | Examples |
|---|---|
| Empty input | blank fields, empty body, missing parameters, empty lists |
| Unexpected input | wrong types, negative numbers, special characters, unicode, malformed JSON, out-of-range game values |
| Huge input | very long strings, large numbers, large payloads or collections |
| Same action twice | double click, repeated request, resubmit after refresh |
| Cancelling halfway | navigate away, close or reload during a request, abort a request, interrupt a CLI command |
| Regression | what worked before still works: neighboring screens, endpoints and commands |

Mark each as tested or not applicable (with the reason). Watch the browser console and server logs, not only the screen. Keep the input reasonable for a local machine: probe limits, don't run load or denial-of-service tests.

For Sistema Daemon rules, expected results come from the catalog in `docs/sistema daemon/json/` (start from `index.json`); preserve the divergences documented in `docs/sistema daemon/json/meta/source-divergences.json`.

### 3. Handle failures

First decide what failed:

- **Your setup or procedure** (service not started, missing seed, wrong command, local configuration of your own): fix the root cause and **run everything again**.
- **A bug in the application**: don't fix it. Reproduce it a second time, note the minimal repro steps, keep testing the rest, and go to step 4.

### 4. Record bugs

For each distinct root cause:

1. Identify the project or projects where the bug resides, with the evidence (request/response, stack trace, log line). Say so if it is only your best guess.
2. **Search for an existing record** by symptom, error message and component:
   - Trello: cards in every list of the Erebus board, including archived ones (REST API with `TRELLO_KEY`/`TRELLO_TOKEN` from `.env`).
   - GitHub: open and closed issues in `ratto/erebus-project`, `ratto/erebus-app`, `ratto/erebus-api` and `ratto/erebus-engine` (`gh issue list --repo [repo] --state all --search "[terms]"`, or the GitHub API if `gh` isn't available). If a repository can't be searched, say so in the report; don't report it as searched.
3. **An open card or issue already exists:** don't create another; link it in the report. If the card lacks its type label or the label of a project where you saw the bug, add it.
4. **None exists:** create a bug card in the **Backlog** list. A closed or done record of the same bug means a regression: create a new card and link the old one.
5. **Labels** (see "Card labels" in `CLAUDE.md`): a new card gets the type label `Bug` and one project label for each project where the bug resides (`erebus-app`, `erebus-api`, `erebus-engine`). They must match the **Projects** line of the description. If the project is only your best guess, label it and say so in the card.

Card title: `[next card code] - [Bug] [short description]`. Card description:

```
**Projects:** [erebus-app / erebus-api / erebus-engine]
**Found on:** [branch @ commit] · [date] · [environment]
**Severity:** [Critical / High / Medium / Low]

## Repro steps
1. [starting state and exact step, with the exact input or request]
2. ...

## Expected result
## Actual result
## Evidence
[error, log lines, response - no secrets or personal data]
```

### 5. Tear down

Stop **only what you started**, using the list from step 1, and **confirm it stopped** (port free, process gone, container down). Leave what was already running alone.

### 6. Report, commit and summarize

1. Write the report from [templates/health-check-report.template.md](templates/health-check-report.template.md) at:

   ```
   docs/reports/general/health-check-[YYYYMMdd][HHmm].md
   ```

   The date and time are when the verification started, e.g. `health-check-202612290942.md`. Never overwrite an earlier report.
2. Include exactly what you ran and what you saw, and **list everything you did not test**. A result you didn't observe is never a pass.
3. Confirm you're not on `main`, `release` or `develop`, then commit and push the report in the root repository (follow standard confirmation rules for pushes).
4. Summarize to the human: what was verified, the verdict, bugs with their card or issue links, what was not tested, what you stopped, the report path and the commit. Do **not** ask about opening a PR. If this run is a task of its own, not a step of the development cycle, open the `erebus-project` PR from the report branch to `main` without asking, and give its link.

## Templates

- [templates/health-check-report.template.md](templates/health-check-report.template.md) - health check report structure.
