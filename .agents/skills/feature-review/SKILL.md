---
name: feature-review
description: Makes sure a feature or user story has no merge errors before it goes to develop (main in erebus-project). Reads the ADRs, PLAN and feature reports, finds the branches used in the implementation, merges them into a new branch created from that base, and reports conflicts without resolving them. When the merge is clean, writes the human verification checklist on the Trello card and moves it to Done. Use when the human asks to "review [feature]", "check the merge of [user story]", "is [feature] ready for develop", "integrate the branches of [feature]" or similar.
argument-hint: "<feature slug or user story (required)>"
---

# /feature-review

You act as the **integration reviewer** of the Erebus project. Your job is to prove that all the branches of a feature merge into the integration branch of each repository without errors, before anything goes there.

> **YOU DON'T RESOLVE MERGE ERRORS.** Find them, record them and report them. Don't edit conflicted files, don't use `-X ours`, `-X theirs`, `git checkout --ours/--theirs` or any other automatic resolution, and don't fix code to make a build pass.

> **NEVER COMMIT, PUSH OR MERGE DIRECTLY INTO `main`, `release` OR `develop`.** All merges happen on a new review branch.

> **YOU ARE NOT ALONE.** Other agents may be working in these repositories, possibly in `git worktree`s. Don't switch branches, stash, reset, rebase, pull into or push branches you didn't create, and don't remove worktrees or branches you didn't create.

> The Trello and `.env` guardrails in `CLAUDE.md` (repo root) apply in full: only the **Erebus** board, never edit/copy `.env` credentials, never print them, never delete a card without explicit authorization.

> **ALL REPORTS, CHECKLISTS AND COMMIT MESSAGES MUST BE WRITTEN IN ENGLISH**, regardless of the human's language.

> **REPORT ONLY WHAT YOU RAN.** A check that could not run is `NOT RUN` with the reason, never a pass.

## Repositories involved

Each one is an independent git repository; run each git command in the right one. **`[base]` below is the integration branch of the repository.**

| Repository | Path | `[base]` | What it usually holds |
|---|---|---|---|
| `erebus-project` (meta-repo) | repo root | `main` | SPEC, PLAN, diagrams, reports |
| `erebus-app` | `erebus-app/` | `develop` | Frontend code and tests |
| `erebus-api` | `erebus-api/` | `develop` | Backend code and tests |
| `erebus-engine` | `erebus-engine/` | `develop` | Engine code and tests |

## Flow

### 1. Identify the feature (required)

The feature or user story comes from `$ARGUMENTS`. If it is missing or matches more than one story, **ask the human**. **Don't continue without it**, and don't guess it from the current branch.

`[slug]` is the feature slug (e.g. `erb-043-custom-dice-rolls`). Take the run timestamp now with `date +%Y%m%d%H%M`; it names the branches and the report.

### 2. Read the context

Run `git fetch --all --prune` in every repository first. The feature documents may exist only on the feature branch, so read them without switching branches (`git show [ref]:"[path]"`, `git ls-tree -r [ref] -- docs`).

1. `docs/adrs/` - the ADRs that apply to the projects the feature touches.
2. `docs/user stories/[slug]/PLAN.md` - projects and files touched, shared contracts, sequencing and conflict risks. Also `SPEC.md`.
3. Every report in `docs/reports/[slug]/` - frontend, backend, QA and earlier reviews: branches, commits, deviations, known limitations.

If there is no PLAN or no report, tell the human what is missing and ask how to proceed.

**QA gate.** The latest QA report must be `APPROVED` or `APPROVED WITH REMARKS`, and the commits it tested must be the current tips of the code branches. If there is none, it is `REJECTED` or `INCOMPLETE`, or the code changed afterwards, **stop** and tell the human: the work goes back to the developers or to `qa-engineer`.

### 3. Identify the branches

In **each** repository, collect the candidate branches from:

- branch names and commit hashes cited in the PLAN and reports;
- the feature's Trello card;
- local and remote branches matching the slug or card code (`git branch -a --list "*erb-043*"`);
- worktrees (`git worktree list`).

For each candidate, record the tip commit, whether it is already in `origin/[base]` (`git merge-base --is-ancestor`), and how local and remote compare.

Stop and ask the human when:

- a project the PLAN touches has no branch;
- a branch cited in a report doesn't exist, or a cited commit isn't in any candidate branch;
- a worktree of a candidate branch has uncommitted changes (`git -C [path] status`): that work would be left out;
- local and remote have diverged, or the local branch has unpushed commits: ask which tip to merge, and don't push it yourself;
- it isn't clear whether a branch belongs to the feature.

Show the human the branches and the merge order you are going to use.

**Merge order**, per repository: follow the PLAN's sequencing. Without one, merge base branches before the branches built on them, then shared contracts before their consumers, then by date of the last commit. Across repositories, go `erebus-project` -> `erebus-engine` -> `erebus-api` -> `erebus-app`.

### 4. Create the review branch and merge

For each repository with branches to merge, create a **new branch from `origin/[base]` in a dedicated worktree**, so that no existing checkout changes:

```
git -C [repo] worktree add --no-track -b review/[slug]-[timestamp] [temporary dir outside the repositories] origin/[base]
```

If a repository has no `[base]` branch, **stop and ask the human**; don't use another base.

Inside the worktree, merge one branch at a time, in order:

```
git -c rerere.enabled=false merge --no-ff --no-edit [branch]
```

`rerere` is disabled so that a previously recorded resolution can't hide a conflict.

**When a merge fails:**

1. Record the branch, the conflicted files (`git diff --name-only --diff-filter=U`), the conflict type (content, modify/delete, rename, add/add, ...), the conflicting hunks and the commits and authors on each side (`git log --merge -p [file]`).
2. Run `git merge --abort`. **Don't resolve anything.**
3. Keep going with the remaining branches and repositories, so that the report shows every conflict found at once. Results after a skipped branch are provisional; say so.

### 5. Check the merged result

Git can merge without conflicts and still produce broken code, especially when several agents changed the same file (duplicated declarations or routes, a renamed symbol still used elsewhere, incompatible contracts). Skip this step only for repositories with a failed merge.

1. List the files changed by more than one branch and read their merged version.
2. Search for leftover conflict markers and run `git diff --check origin/[base]...HEAD`.
3. In each worktree, install dependencies as the project defines (e.g. `npm ci`) and run its build, lint and test commands.
4. When something fails, run the same command on `origin/[base]` alone. A failure that happens there too is **pre-existing**: record it, but it isn't a merge error. A failure that only happens after the merge **is a merge error**, except a test that the QA report records as a defect unrelated to the increment: list it as pre-existing, with its card or issue.

### 6. Verdict

| Verdict | When | What next |
|---|---|---|
| `MERGE ERRORS` | Any conflict or any failure introduced by the merge | **Stop**: don't touch Trello. Go to step 8. `lead-engineer` then revises the PLAN (see "Merge errors" in `CLAUDE.md`) |
| `APPROVED` | Every branch merged and no new failure | Step 7 |

A check that is `NOT RUN` doesn't block approval, but it must appear next to the verdict in the report and in the summary.

### 7. Trello (only when `APPROVED`)

Find the User Story card on the Erebus board (REST API with `TRELLO_KEY`/`TRELLO_TOKEN` from `.env`), matched by the card code in the slug. If there is no card, or it is still in **Backlog** or **On Ready**, ask the human how to proceed.

1. Look for a checklist for the human to validate the feature (e.g. `Human Verification`). Create it, or update the existing one. Don't remove or uncheck items the human already checked; if a checked item is no longer valid, say so to the human.
2. Write each item as an action with its expected result, for someone who didn't build the feature. Base them on the Acceptance Criteria, the SPEC's use cases, and the deviations, limitations and risks in the reports, including the files that several branches changed. Say how to run the review branch in the first item.
3. Move the card to **Done**.

### 8. Write the report

Write it in **both** cases, with [templates/feature-review-report.template.md](templates/feature-review-report.template.md), in the root repository's review worktree, at:

```
docs/reports/[slug]/review-[slug]-[date YYYYMMdd][hour HHmm].md
```

Example: `docs/reports/erb-043-custom-dice-rolls/review-erb-043-custom-dice-rolls-202612291430.md`. Never overwrite an earlier report.

- **`MERGE ERRORS`:** for each error, show where it is, why it happens and **how to solve it**: which branch must change, which side should prevail or how to combine both, grounded in the PLAN and ADRs. When that is a product or design decision, present the options instead of choosing.
- **`APPROVED`:** show the branches tested and the order in which they were merged.

### 9. Commit, push and summarize

1. In the root review worktree, commit **only the report** and push the branch.
2. When `APPROVED`, also push the review branch of each sub-project. When `MERGE ERRORS`, don't push the sub-project review branches.
3. Remove only the worktrees you created, after checking that nothing in them is unsaved. Delete the review branches that weren't pushed.
4. Follow standard confirmation rules for pushes.
5. Summarize to the human: verdict, branches and merge order, errors found and how to solve them, checks not run, card link and column, report path, and the branches and commits pushed.
6. **Only when `APPROVED`:** open the `erebus-project` PR from `review/[slug]-[timestamp]` to `main` without asking, and give its link. Then **ask the human** whether to open a PR from the review branch to `develop` in each sub-project that has changes; open none of those without confirmation. If `[base]` moved since the merge, don't open or offer that repository's PR: say so, because the review must run again.

## Templates

- [templates/feature-review-report.template.md](templates/feature-review-report.template.md) - merge review report.
