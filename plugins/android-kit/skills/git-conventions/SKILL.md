---
name: git-conventions
description: Git conventions for an Android app with :shared and :app modules - conventional commit messages (type, scope, subject, body, BREAKING CHANGE footer), which type and scope fit a change, one reason per commit, what must land in the same commit (an entity with its migration, exported schema and migration test), every commit passing the android-kit:verify gate on its own, short-lived branches named <type>/<kebab-name> off origin/main and kept current by rebase, one feature or fix per pull request, rebase merges, release tags that raise the version code, and the strict agent rules - never commit until told "commit", never push unless told, never rewrite pushed history, never skip hooks, stage only the files for this commit. Use this skill whenever writing a commit message, staging files, proposing or making a commit, creating or naming a branch, rebasing, opening or titling a pull request, merging, tagging, or splitting work into commits or PRs. Consult it even when the change sounds routine ("commit this", "push it", "open a PR", "fix the typo and commit") - the conventions here are project-specific and cannot be inferred from git defaults or from the log alone.
---

# Git conventions

How changes become commits, branches, pull requests and releases, in an
Android app with a `:shared` and an `:app` module. The agent rules near the
end are the strict ones: they guard the user's history and the shared remote.

This skill is the history. It does not cover:

- The gate a commit must pass: the commands, their order and the report.
  That is `android-kit:verify`.
- Reviewing a change before it merges. That is `android-kit:review`.
- How the code is shaped. That is `android-kit:android-architecture`.

## How to use this skill

1. Read the rules below before staging anything.
2. Split the work into one reason per commit.
3. For each commit: run `android-kit:verify`, stage only its files, write the
   message, run the git checks at the end, then show the message and the
   file list and wait for "commit".

## Output style and scope

No em dashes anywhere you write: commit subjects, bodies, footers, branch
names, PR titles and descriptions, or the summary you report back. Use a
hyphen, a comma, or rewrite the sentence.

Commit what was asked and stop. Do not fold a fix you noticed on the way
into the same commit. Mention it in your summary instead.

## Commits

**1. Every message is `type(scope): subject`.**
The type says what kind of change it is:

| Type       | When                                                                      | Example                                                  |
| ---------- | ------------------------------------------------------------------------- | -------------------------------------------------------- |
| `feat`     | a new behaviour a user can see                                            | `feat(app): add a filter for overdue invoices`           |
| `fix`      | a behaviour that was wrong is now right                                   | `fix(shared): count monthly repeats from the start date` |
| `refactor` | the code changes shape and no behaviour changes                           | `refactor(shared): share one transaction helper`         |
| `docs`     | only documentation, comments or `CLAUDE.md` change                        | `docs: describe the backup settings`                     |
| `test`     | only tests change: a new case, a fixture, a flaky test fixed              | `test(shared): run two overdue checks at once`           |
| `chore`    | tooling, config or dependencies, with no effect on the shipped code       | `chore(deps): update the test libraries`                 |
| `style`    | formatting only, no change in meaning                                     | `style(app): format the invoice screens`                 |
| `perf`     | the same behaviour, measurably faster or lighter                          | `perf(shared): index invoices by status and due date`    |
| `ci`       | only the CI workflows change                                              | `ci: run the unit tests of both modules`                 |
| `build`    | how the project builds: Gradle, SDK levels, build files, the version code | `build(app): turn R8 on for release`                     |

A fix that also adds its test is a `fix`, not a `test`. A `feat` that
needs a new dependency is a `feat`: the dependency lands with the code that
uses it.

**2. The scope is the module or area the change is in.**

| Scope    | Covers                                                         |
| -------- | -------------------------------------------------------------- |
| `app`    | `:app`: screens, ViewModels, navigation, workers, the manifest |
| `shared` | `:shared`: models, rules, the database, repositories           |
| `deps`   | dependency versions, `gradle/libs.versions.toml`               |
| `ci`     | CI config, when the type is not `ci` itself                    |

Leave the scope out when a change spans the whole repo: `docs: ...` for the
README and `CLAUDE.md`, `chore: ...` for a root config, `build: ...` for the
Gradle version. A change in both modules for one reason takes the scope where the
reason lives, or no scope when there is no single one.

**3. The subject says what changed, in plain words.**
Imperative mood, lowercase first word, no period at the end, and the whole
line at most 72 characters. Code names and proper nouns keep their case
(`Room`, `CUSTOMER_MAX_LENGTH`). A reader of `git log --oneline`
should know what changed without opening the diff: "fix(shared): refuse a
customer over CUSTOMER_MAX_LENGTH", never "fix(shared): update invoices" or
"fix: bug".

**4. A body only when the reason is not obvious. It says why, not what.**
Leave a blank line after the subject. The diff already says what changed;
the body says what the subject cannot: the cause, the constraint, the
option ruled out. Wrap at 72 characters.

```
fix(shared): count monthly repeats from the start date

Adding a month to the previous entry turned the 31st into the 28th after
February, and it never came back. Each date is now counted from the start.
```

When a change breaks something for people who already have the app, add a
`BREAKING CHANGE:` footer saying what breaks and what to do: an Android
version no longer supported, an export file older releases cannot read, a
removed feature. A schema change with a working migration breaks nothing.

```
BREAKING CHANGE: old export files cannot be imported. Export again.
```

**5. One reason per commit.**
A commit does one thing, and its subject says it without joining two
changes with "and". A refactor and a behaviour change are two commits, the
refactor first, so the behaviour change reads small. Some things always
land together, in the same commit:

- An entity change, the raised database version, its migration, the exported
  schema file and the migration test.
- A new rule, repository method or screen and its tests.
- A new permission in the manifest and the feature that asks for it.
- A new dependency, its line in `gradle/libs.versions.toml` and the code that
  uses it.
- A bug fix and the test that would have caught it.

**6. Every commit passes the gate on its own.**
Run `android-kit:verify` before each commit, not only before the last one on the
branch. A commit that breaks the build and the next one that fixes it
leave a broken commit on `main` once they are rebased in, and a bisect
lands on it.

## Branches

**7. `main` is the only long-lived branch.**
No `develop`, no release branches. Everything else is short-lived and
deleted once it merges.

**8. A branch is `<type>/<kebab-name>`.**
The type is one of the commit types: `feat/invoice-reminders`,
`fix/month-end-dates`, `docs/readme-rewrite`. The name says the one feature or
fix the branch carries, in a few words.

**9. Branch from an up-to-date `origin/main`. Rebase, never merge.**

```
git fetch origin
git switch -c feat/invoice-reminders origin/main
```

Stay current with `git rebase origin/main`. Never merge `main` into the
branch: the merge commit lands in the PR and breaks the rebase merge in
rule 12. Rebasing a branch that is already pushed rewrites pushed history,
so rule 15 applies.

## Pull requests

**10. One feature or one fix per PR.**
When a plan splits the work into slices, each slice is its own PR, merged
in order. A PR whose title joins two changes with "and" is two PRs. Small
related chores may share one PR.

**11. The PR title follows the commit format.**
`feat(app): add invoice reminders`. No scope when the branch spans both
modules. Fill in the project's PR template when
it has one (`.github/pull_request_template.md`). Without one, the
description says what changed, why, and how it was verified, with the
`android-kit:verify` report.

**12. Merge with rebase. Only when green and reviewed.**
Rebase and merge, never squash and never a merge commit, so each
one-reason commit lands on `main` as written. Merge only when CI is green
and an `/android-kit:review` pass found nothing left to fix. Delete the branch,
local and remote, after it merges.

## Releases

**13. A release is built from a tag on `main`. The version code goes up every time.**
A release is a tag `vX.Y.Z` on a commit on `main`, made by the release
process. Never tag in the middle of feature work, and never tag a branch.

The tagged commit raises both numbers in `app/build.gradle.kts`,
`build(app): release X.Y.Z`:

- `versionName` is `X.Y.Z`, the text a user sees, the same as the tag.
- `versionCode` is a whole number, always higher than in every release
  before. Android and the store compare only this one, and refuse an update
  whose code is lower. Never use one twice, also when the release that had it
  was withdrawn.

`android-kit:verify` runs the release build for this commit.

## Agent rules

These are the strict ones. They hold even when a request seems to imply
otherwise.

**14. Never commit until the user says "commit". Never push unless told.**
"Looks good" is not "commit". "Commit" is not "push". Approval for one
commit does not carry to the next.
Inside an android-kit skill, approving one of its gates (the plan, the migration
SQL, a plan update) counts as "commit" for the commits that skill ties to
that gate. Outside a skill, wait for "commit".

**15. Never rewrite pushed history.**
Never amend, rebase or force-push commits that are already pushed. The one
exception is your own unmerged branch, and only when the user asks: then
push with `--force-with-lease`, never `--force`.

**16. Never skip hooks.**
No `--no-verify`, no `-n` on commit, no emptied `core.hooksPath`, no env var
that turns a hook off. When a hook fails, fix the cause, or stop and report
it.

**17. Stage only the files for this commit's reason.**
Stage by path: `git add <file>...`. No `git add -A`, `git add .` or
`git commit -a` when the tree holds changes that are not part of this
commit. List the unrelated ones in your report and leave them unstaged.

**18. Show the message and the file list before proposing a commit.**
Show the full message and `git diff --cached --name-only`, then wait. The
user approves what they saw, so a change after that is shown again.

## Git checks

Run these before proposing a commit.

1. The commit has one reason, and the subject does not join two changes
   with "and"
2. The message is `type(scope): subject`, the type fits the table, the
   subject is imperative, lowercase, no period, 72 characters at most
3. The scope names the module or area changed, or is left out for a
   repo-wide change
4. A body, when present, says why; a breaking change has its
   `BREAKING CHANGE:` footer
5. An entity change has its raised version, migration, exported schema and
   migration test in the same commit, and no older schema file is changed
6. New behaviour has its tests in the same commit
7. Nothing unrelated is staged, and the unrelated changes are named in the
   report
8. `android-kit:verify` passed on this commit
9. A release commit raises `versionCode` and `versionName`, and the tag has
   the same number as `versionName`
10. No em dashes in the subject, body or footer
