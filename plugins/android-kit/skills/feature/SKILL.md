---
name: feature
description: Build one feature, or one slice of a bigger one, on a feat/<kebab-name> branch in an Android app with :shared and :app modules - checks a clean tree on an up-to-date main, writes a brief and waits for the user to confirm it, creates the branch and a docs/features/<kebab-name>.md feature file from template.md, plans the phases (shared, database, app, background work) with their test cases and stops at the plan gate, stops again to show the schema change and the migration SQL and to name anything that could lose data, then builds each phase tests first with one commit per reason (usually one per phase), runs the android-kit:verify gate, runs the device tests once at the end and marks the feature file done. Resumes from the first unchecked item in the feature file. Sends bug-shaped work to /android-kit:fix. Never pushes, never merges and never opens a PR. Use only when the user asks to build a feature or runs /android-kit:feature.
allowed-tools: Bash(git branch --show-current), Bash(git status *), Bash(git fetch origin), Bash(git rev-list *), Bash(git log *), PowerShell(git branch --show-current), PowerShell(git status *), PowerShell(git fetch origin), PowerShell(git rev-list *), PowerShell(git log *)
---

# Feature

One feature, or one slice of one, planned and built in phases on its own
branch. Start it only when the user asks for a feature to be built, in plain
words or as `/android-kit:feature`, with the feature described in the same
message or the next.

The user's request, not the skill running, is the permission. That request and
confirming the brief in step 1 are the user telling you to make the feature file
commit in step 2. Approving the plan in step 3 is the user telling you to make
every commit of the phases on this branch, and approving the migration in step 4
covers the database commit, as `android-kit:git-conventions` rule 14 requires.
No extra stop per commit. It covers commits on this branch only: no push, no
merge, no PR.

This skill orders the work. It does not cover:

- Which tests, at which level, and how they are named. That is
  `android-kit:testing-standards`.
- How the code is shaped. That is `android-kit:android-architecture`.
- Branch names and commit messages. That is `android-kit:git-conventions`.
- The gate. That is `android-kit:verify`.
- Shipping the branch. That is `android-kit:pr`, which the user runs.

Each step loads only the skills it names. This skill does not repeat their
rules.

## How to use this skill

0. Check the preconditions, or resume.
1. Write the brief. Stop for the user's reply.
2. Create the branch and the feature file.
3. Plan. Hard gate: stop for the user's approval.
4. Shared phase, then the database phase. Hard gate: stop for the user's
   approval of the migration.
5. Build the other phases.
6. Finish, with the device tests.

Run the steps in order. At a stop, end the turn and wait. At a failure,
stop and report it with the output that shows it.

## Output style and scope

No em dashes anywhere you write: the brief, the feature file, test names,
commit messages, and the report. Use a hyphen, a comma, or rewrite the
sentence.

Build the planned feature and stop. Anything out of scope you find on the
way goes in the feature file's "Later" section, not in the branch.

## Rules

**1. Commands work in PowerShell and in bash.**
Run every command from the repo root, one per call. No `&&`, no `||`, no
pipe, no `VAR=value cmd`, no `2>/dev/null`. When Gradle says `JAVA_HOME` is
not set, `android-kit:verify` rule 2 says what to do.

**2. The base is `origin/main`.**
Use the project's base branch name wherever this skill says `main` when it
is not `main`.

**3. The feature file is the source of truth.**
`docs/features/<kebab-name>.md`, created from [template.md](template.md),
committed on the branch. `<kebab-name>` is the branch name without `feat/`:
`android-kit:pr` finds the file by that name.
Progress lives in its checkboxes and its `status`. Resuming means opening it
and going on from the first unchecked item. Never redo a checked item.

**4. Hard gates.**
Two gates: the plan with its test cases (step 3) and the migration (step 4).
At a gate, set `status: "awaiting approval: <gate>"` in the feature file,
quoted so the frontmatter stays valid YAML, show what is to be approved, then
stop and end the turn.
Approval comes only from the user, in a later turn, after the gate was
shown. Never approve a gate yourself, never go on in the same turn, and
never read an earlier message as approval for a gate not yet shown. A
plan change (step 5) is a gate too: `"awaiting approval: plan update"`.

At a gate the tree holds the gate's uncommitted files. The commit comes
after approval.

**5. Three tries.**
After 3 approaches that did not solve the same problem, stop. Report each
approach and why it failed.

## Steps

**0. Check the preconditions, or resume.**

```
git status --short
git branch --show-current
```

- `main`: the checks below, then step 1.
- `feat/<kebab-name>` with `docs/features/<kebab-name>.md`: resume. Read
  the feature file.
  - `status: "awaiting approval: <gate>"`: the only dirty files may be the
    gate's files. Show the gate again and stop. This run is not approval.
  - `status: done`: say so, show the report of step 6, and stop.
  - Otherwise, with a dirty tree (a stop mid-phase, a 3-tries stop):
    show `git status --short` and the feature file's first unchecked
    item, then ask
    `Keep these changes and continue, or discard them?` and stop. Never
    discard without the user's answer.
  - Otherwise, with a clean tree: read
    `git log --oneline origin/main..HEAD`, then go on from the first
    unchecked item.
- `feat/<kebab-name>` with no feature file: ask
  `On <branch> with no feature file. Start one here, or switch to main?`
  and stop.
- Anything else, or empty output (a detached HEAD): stop with
  `Cannot start a feature: on <branch>, not main. Switch to main first.`

On `main`, any output from `git status --short` means the tree is dirty. Stop
with `Cannot start a feature: the working tree has uncommitted changes.` and
list every file from the output. Do not stash, commit or discard them.

Then check that `main` is level with the remote:

```
git fetch origin
git rev-list --count main..origin/main
git rev-list --count origin/main..main
```

If the fetch fails, stop and show its output.

The first count is the commits on `origin/main` that `main` does not have.
Anything above `0` means `main` is behind: stop with
`Cannot start a feature: main is <n> commits behind origin/main. Pull main first.`
Do not pull.

The second count is the commits on `main` that `origin/main` does not have.
Anything above `0` means `main` is ahead: stop with
`Cannot start a feature: main is <n> commits ahead of origin/main. They would end up in the feature PR.`
Do not push, reset or move them.

Database check. When the feature likely touches the database (the
request says so, or the brief has `DB change: likely`), run it before any
edit: here when resuming before the database phase, after the brief is
confirmed when starting.

1. The highest number in `shared/schemas/<database class>/` is the `version`
   in `@Database`.
2. Build the schema again, then look at the files:

   ```
   ./gradlew :shared:kspAndroidMain :shared:kspKotlinJvm --rerun-tasks
   git status --short -- shared/schemas
   ```

   No output means the entities and the exported schema agree.

Different numbers, a schema file that changed or appeared, or a build that
fails: someone changed an entity without its migration. Stop and report the
output. Put back a schema file that this check changed, with the user's OK.
A new project with no database yet skips this check.

**1. Write the brief.**

Ask only the questions whose answers change the scope. Then write:

```
Goal:         one line
Behaviour:    what the user sees
In scope:     the list
Out of scope: the list
Modules:      shared, app
DB change:    likely or no
Permissions:  none, or which and why
```

Size check:

- Bug-shaped (wrong behaviour, a small fix): stop with
  `This is a bug. Run /android-kit:fix.` The exception is a bug that
  `/android-kit:fix` sent here, because it needs a migration, more files or
  both modules: build it as a feature.
- Too big for one PR: propose slices, each its own feature file, branch
  and PR, merged in order (`android-kit:git-conventions` rule 10). This run
  builds one slice. The others go in its "Later" section.

Stop with `Confirm the brief, or correct it.` Wait for the user's reply.
Never go on in the same turn. After confirmation, with `DB change: likely`,
run the step 0 database check before step 2.

**2. Create the branch and the feature file.**

Load `android-kit:git-conventions`. The branch follows its rule 8,
`feat/<kebab-name>`.

```
git switch -c feat/<kebab-name>
```

Create `docs/features/<kebab-name>.md` from [template.md](template.md):
frontmatter filled in, `status: planning`, the brief in "Brief" and "Out
of scope". Stage it by path and commit it as the first commit,
`docs: <subject>`, no scope (rule 2).

**3. Plan.**

Load `android-kit:testing-standards` and `android-kit:android-architecture`,
with the references for what the plan touches:

| The plan touches              | Read in `android-kit:android-architecture`      |
| ----------------------------- | ----------------------------------------------- |
| a rule, an amount, a date     | `example-shared.md`, `money-and-dates.md`       |
| an entity, a query            | `example-database.md`, `database-safety.md`     |
| a write, two features at once | `example-repository.md`, `example-repeating.md` |
| a ViewModel, a screen         | `example-viewmodel.md`, `example-screens.md`    |
| a job, a reminder             | `background-work.md`, `example-background.md`   |
| a permission                  | `permissions-and-privacy.md`                    |

Read the code the feature touches, read-only. Write the plan into the
feature file's "Plan":

- Phases in order, skipping any that do not apply:
  1. shared: enums, models, rules.
  2. database: entities, the DAO, the version and its migration, the
     repository.
  3. app: ViewModels, screens, navigation, Koin.
  4. background work: the worker, its schedule, the call when the app opens.
- Per phase: the files to add or change, and a checkbox list.
- Per phase: the test cases, each a name and what it asserts, at the level
  and with the cases `android-kit:testing-standards` asks for. Name the device
  tests under "Finish", because they run there.
- Risks and open questions. A new permission or a new dependency is named
  here.

Set `status: "awaiting approval: plan"`. Show the plan. Hard gate (rule 4):
stop with `Approve the plan, or correct it.`

After approval: set `status: in progress`, add a dated line to
"Decisions", and commit the feature file, `docs: <subject>`.

**4. The shared phase, then the database phase.**

The shared phase comes first when the plan has one, because entities use its
enums. Build it as in step 5. Then, only when the plan has a database phase:

Load `android-kit:android-architecture` and read its `database-safety.md`.
Change the entities, raise `version` in `@Database`, and add the migration,
automatic when Room can work it out and by hand when it cannot. Then let Room
write the schema and the code:

```
./gradlew :shared:kspAndroidMain :shared:kspKotlinJvm
git status --short -- shared/schemas
```

Exactly one schema file is new and none is changed. This only writes files. No
database on any phone is touched.

Show the user:

1. The schema change: which tables, columns and indexes are new, changed or
   gone. Compare the two newest files:

   ```
   git diff --no-index -- shared/schemas/<database class>/<from>.json shared/schemas/<database class>/<to>.json
   ```

   It answers with exit code 1 when the files differ, which is normal here.

2. The SQL, in full. For a migration by hand, the statements in it. For an
   automatic one, the `execSQL` lines in the file ending
   `AutoMigration_<from>_<to>_Impl.kt` under `shared/build/generated/ksp/jvm/`.
   For the first version of a database there is no migration: show the
   `createSql` of each table in the schema file, and say that there is no
   older data.
3. Anything that could lose data, by name, with what a user would lose: a
   dropped table or column, a rename, a `NOT NULL` on a column that has empty
   rows, a new unique index over rows that may repeat, a changed enum name or
   converter, a delete that cascades. Write `Could lose data: none` only after
   going through that list.

There is no server copy: a wrong migration is wrong on every phone.

Fill in the feature file's "Migration". Set
`status: "awaiting approval: migration"`. Hard gate (rule 4): stop with
`Approve the migration, or correct it.`

A correction changes the entity or the migration, and the new schema file is
written again under the same number. Show the gate again.

After approval: write the phase's tests, the migration test with a real row
first, then the DAO queries and the repository. Set `status: in progress`, and
go on from point 3 of step 5. The entity, the version, the migration, the
schema file and the migration test are one commit.

**5. Build the other phases.**

For each remaining phase, in plan order:

1. Load only that phase's references, from the table in step 3.
2. Write the phase's planned tests, then the code.
3. Run that module's tests. All must pass:

   | Phase                | Command                                            |
   | -------------------- | -------------------------------------------------- |
   | shared, database     | `./gradlew :shared:kspAndroidMain :shared:jvmTest` |
   | app, background work | `./gradlew :app:testDebugUnitTest`                 |

4. Run `android-kit:verify` with the Skill tool and follow it to the end, as
   `android-kit:git-conventions` rule 6 requires. Its device steps are "not
   run, left for the end of the feature" here, and that does not block the
   commit. When its report has a `fail` or any other `Not verified:` item, fix
   and run it again, within rule 5. When it still fails, stop with the report.
   Do not commit until it passes.
   A `Not verified:` item for something outside the code (`JAVA_HOME` is not
   set, an SDK platform is missing) stops at once. Report it and say what the
   user needs to do, then rerun `/android-kit:feature` to resume.
5. Only after it passes, tick the phase's boxes in the feature file.
6. Load `android-kit:git-conventions`. One commit per reason for change (its
   rule 5), usually one per phase, `<type>(<scope>): <subject>`, scope by
   its rule 2. Stage its files and the feature file by path. The boxes go
   in the same commit as the work they tick, never a commit of their own.

The approved tests are locked. Do not edit, loosen or skip one. If one now
looks wrong, stop and ask.

When the plan turns out wrong (a new file area, a new permission, a schema
change it does not have), stop. Explain what changed, write the proposed
update into the plan, and gate it (rule 4).

Anything out of scope goes in "Later", one line each. Do not build it.

**6. Finish.**

Write the device tests the plan names. Then run `android-kit:verify` with the
Skill tool and follow it to the end, this time with its device steps. When it
fails, fix and run it again, within rule 5. When it still fails, stop and
report.

No device attached, and the change needs a device step: the feature is not
done. The commits of the phases stay, they passed everything that can run on
the PC. Commit the new device tests too, once they compile:

```
./gradlew :app:assembleDebugAndroidTest :shared:assembleAndroidDeviceTest
```

Leave the last box open and `status: in progress`, and stop with:

```
Not done: the device tests have not run, no device.
Attach a phone with USB debugging on, or start an emulator, then run
/android-kit:feature again. It picks up here.
```

Do not start an emulator without asking.

Any other `Not verified:` item for something outside the code stops at once in
the same way: report it and say what the user needs to do.

Only after it passes: a fix verify made to code goes in its own commit, and so
do device tests not committed yet, type and scope by
`android-kit:git-conventions`. Then tick the last box, set `status: done`, and
commit the feature file, `docs: <subject>`.

`done` means built and verified on the branch, on a device where the change
needs one. Whether it shipped is git's answer: the feature file on `main`
means merged.

Report:

```
Branch:    feat/<kebab-name>
Feature:   docs/features/<kebab-name>.md
Slice:     <n> of <total>, or none
Commits:   every commit since origin/main, <hash> <subject>
Device:    which tests ran on which device, or not needed and why
Later:     the "Later" items, or none
Run /android-kit:pr
```

The last line is exactly `Run /android-kit:pr`. Do not run it yourself.

## Hard rules

- Three stops need the user's reply: the brief (step 1), the plan
  (step 3) and the migration (step 4), plus any plan update. Never
  approve one yourself, and never go on in the same turn.
- One feature file per feature, the source of truth. Never redo a checked
  item.
- Never `done` while a needed device test has not run.
- Never push. Never merge. Never run `/android-kit:pr` or open a PR.
- Never force push, never commit on `main`, never touch `main`.
- Never a destructive migration, and never delete the app's data on a device,
  without the user's explicit consent.
