---
name: verify
description: The definition of done for an Android app with :shared and :app modules - the gate to run before reporting any work complete. Covers the Gradle commands to run from the repo root and their order (format check, lint, unit tests of both modules, debug build, release build when dependencies, R8 rules or build files changed, tests on a device when the database, a migration or a user flow changed), what to do with no device attached, JAVA_HOME, Gradle's cache and --rerun, exported schema files that changed by surprise, the area checks to add from android-architecture and testing-standards, which failures to fix and which only to report, never skipping or weakening a test, a lint rule or a check to get green, and the report format. Use this skill whenever you are about to say a task is done, fixed, ready or complete, before a commit or a PR, after a refactor, and when the user runs /android-kit:verify. Consult it even when the change sounds too small to check ("just a rename", "only a comment", "a one-line fix") - the gate here is project-specific and cannot be inferred from the build files alone.
---

# Verify

The gate before reporting any work complete. Nothing is done until this skill
has run and its report says so. A user can also run it on demand as
`/android-kit:verify`.

This skill is the gate. It does not cover:

- The rules each area must follow. Those are
  `android-kit:android-architecture` and `android-kit:testing-standards`. This
  skill runs their checks; it does not repeat them.
- Which test cases a change needs. That is `android-kit:testing-standards`.
- Commits. That is `android-kit:git-conventions`. Shipping the branch is
  `android-kit:pr`.
- Reviewing a change before it merges. That is `android-kit:review`.

## How to use this skill

1. Find what changed (below).
2. Run the steps, in order, from the repo root.
3. Run the area checks for every area the change touched.
4. Write the report in the format at the end.

## Output style and scope

No em dashes anywhere you write: the report, fix descriptions, commit
messages. Use a hyphen, a comma, or rewrite the sentence.

Fix what your change broke and stop. Do not fix, reformat or refactor
anything else to get a clean run. Report it instead.

## Find what changed

The change is everything not yet on the remote base branch: uncommitted work
and every local commit not pushed, including commits made on `main` itself.
List it with:

```
git status --short
git diff --name-only origin/main...HEAD
```

Use the project's base branch if it is not `main`. Compare against the
remote, not the local branch: `main...HEAD` on `main` is empty even when it
holds unpushed commits. If there is no remote, fall back to
`git diff --name-only main...HEAD`. The file list decides which conditional
steps and which area checks run.

If `git status` is clean and the diff is empty, the change cannot be found.
Run every step and every area check, and say in the report that the change
could not be found. Never treat "nothing found" as "nothing to check".

## The steps

| Step | Command                                            | Runs                                                                                      |
| ---- | -------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 1    | `./gradlew spotlessCheck`                          | always                                                                                    |
| 2    | `./gradlew :app:lintDebug`                         | always, it covers `:shared` too                                                           |
| 3    | `./gradlew :shared:kspAndroidMain :shared:jvmTest` | always: rules, database, migrations                                                       |
| 4    | `./gradlew :shared:testAndroidHostTest`            | always: the rules again, as Android code                                                  |
| 5    | `./gradlew :app:testDebugUnitTest`                 | always: ViewModels and screens                                                            |
| 6    | `./gradlew :app:assembleDebug`                     | always                                                                                    |
| 7    | `./gradlew :app:assembleRelease`                   | a dependency, an R8 rule or a build file changed, and before every release                |
| 8    | `./gradlew :shared:connectedAndroidDeviceTest`     | an entity, a migration, the database class or its builder changed, and before a release   |
| 9    | `./gradlew :app:connectedDebugAndroidTest`         | something a user does changed (a screen, a form, navigation, the start), before a release |

Use these task names. Plain `./gradlew test` runs nothing in `:shared`, and
`:shared:lint` fails on code that Room generated. If a project named its
modules or tasks differently, look them up with `./gradlew :app:tasks --all`,
run the project's name and say so in the report. A step with no task at all is
reported as not run, with why.

Step 3 names both tasks for a reason: Room compares the schema of the two
targets, and an old Android copy stops the build with "Inconsistency
detected".

Run the steps one at a time. When a step fails because of the current change,
fix it and rerun that step until it passes, then move on. When you fixed
anything, run the list once more from step 1 before reporting: a fix for a
test can break lint or formatting. Steps whose code did not change are quick
the second time.

A formatting failure is fixed with `./gradlew spotlessApply`. It rewrites
every file it finds wrong. So read the list in the failure first: when it
names files that are not yours, fix your own by hand and report the others.

After step 3, look at the schema files:

```
git status --short -- shared/schemas
```

A build writes them. One new file for a raised version is right. An older
file that shows as changed is a failure: an entity changed and `version` in
`@Database` was not raised. Fix that, as `android-kit:android-architecture`
rule 15 says, and never commit the changed file.

## Steps 8 and 9, on a device

They need a phone or an emulator. Look first:

```
adb devices
```

A line that ends in `device` is one that can be used. `unauthorized` and
`offline` count as none. If `adb` is not found, it is in `platform-tools`
inside the SDK folder that `local.properties` names.

- No device: "not run, no device". Do not start an emulator without asking:
  it changes the user's machine and takes a lot of its memory.
- More than one: Gradle runs the tests on all of them. Say which, or ask.
- The tests install the debug app, and can remove it and its data when they
  finish. The real app has another id and is not touched. If the app has no
  `.debug` id, stop and report it: the tests would run on the real one.

When `/android-kit:feature` runs this gate for a phase, steps 8 and 9 are "not
run, left for the end of the feature". They run once, in its last step. Nobody
else may use that reason: `/android-kit:fix` and `/android-kit:pr` run them, or
say `not run, no device`.

## The area checks

The steps prove the code builds and the tests pass. The area checks prove it
follows the kit. For each area the change touched, run that skill's checks
section and answer each item:

| The change touched                                | Run                                                       |
| ------------------------------------------------- | --------------------------------------------------------- |
| code, resources or a build file, in either module | `android-kit:android-architecture`, "Architecture checks" |
| any test, or any behaviour that needs one         | `android-kit:testing-standards`, "Test checks"            |

One architecture check is a command, because the compiler does not hold it.
Run it whenever `shared/src/commonMain` changed. It must print nothing:

```
git grep --untracked -nE "javax?\." -- shared/src/commonMain
```

Cite a failed item by its text, not its number: the numbers move when a skill
changes.

## Rules

**1. No device means not run, never passed.**
Report steps 8 and 9 as "not run, no device". A step that fails with "No
connected devices" is the same thing, not a test failure. Tests that only
compiled did not run.

**2. No Java means nothing ran.**
"JAVA_HOME is not set" stops every step. Do not install Java. Android Studio
brings its own, in the `jbr` folder where it is installed. Ask the user to set
`JAVA_HOME` to that folder, or set it for the one command you run, and say in
the report that you did. In PowerShell:

```powershell
$env:JAVA_HOME = '<Android Studio folder>\jbr'; ./gradlew spotlessCheck
```

In bash:

```sh
export JAVA_HOME='<Android Studio folder>/jbr'; ./gradlew spotlessCheck
```

A missing SDK platform is the same: report which one, never install it without
asking.

**3. Fix only what your change caused. Report the rest.**
A failure is yours when it is in a file you changed, or in code that depends
on a file you changed. A failure in code you did not touch and that does not
depend on your change is pre-existing: report it with its file and leave it.
If you cannot tell which it is, say so in the report rather than guessing.

**4. Never get to green by weakening the gate.**
No `@Ignore`, no deleted test, no loosened assertion. No `@Suppress`, no
`tools:ignore`, no lint baseline, no `abortOnError = false`. No `!!` or cast
that hides a type error. No change to `.editorconfig`, a build file or a test
setting to make a failure go away. No keep rule that keeps everything, no R8
turned off. No `fallbackToDestructiveMigration`. No `--no-verify`. If the only
way to pass is to weaken something, stop and report it.

**5. Gradle may skip a task it thinks is done. Force it when in doubt.**
A task that did not run says `UP-TO-DATE` or `FROM-CACHE`, and its old result
counts. A result looks stale when it does not match the code: a pass on code
you know is broken, a failure in a line that no longer exists, or a run after
switching the Java version. Run that step again with `--rerun`, which forces
the one task named before it:

```
./gradlew :shared:jvmTest --rerun
```

`--rerun-tasks` forces everything and is slow, so use it only when `--rerun`
is not enough. Say in the report that you forced it.

**6. Commands work in PowerShell and in bash.**
Run one command per call, or separate them with `;`. No `&&`, no `||`, no
`VAR=value cmd`, no `2>/dev/null`, no `rm -rf`. `./gradlew` works in both. The
`JAVA_HOME` line is the one place where the two differ.

## Report format

One line per step and per area check, in order. Each says `pass`, `fail`, or
`not run` with why. A step you fixed says what it was before: `fail, fixed`.

```
spotlessCheck                        pass
:app:lintDebug                       fail, fixed
:shared:jvmTest                      pass (--rerun, the first run was up to date)
:shared:testAndroidHostTest          pass
:app:testDebugUnitTest               pass
:app:assembleDebug                   pass
:app:assembleRelease                 not run, not needed (no dependency, R8 rule or build file changed)
:shared:connectedAndroidDeviceTest   not run, no device
:app:connectedDebugAndroidTest       not run, no device
Architecture checks                  pass
Test checks                          fail
```

Then the failures, each with its file and the fix made or still needed:

```
Failures
- app/src/main/kotlin/com/example/app/invoices/InvoiceListScreen.kt: lint, an icon without a content description. Fixed, named the action.
- Test checks, "Every limit is tested on both sides": the customer length has no test one past the limit. Needed.

Pre-existing, not fixed
- app/src/test/kotlin/com/example/app/AppNavigationTest.kt: fails on main too.

Renamed tasks
- :shared is :core in this project.

Not verified: :shared:connectedAndroidDeviceTest and :app:connectedDebugAndroidTest (no device), Test checks (customer length).
```

Leave out a section that has nothing in it.

No "all good", "everything passes" or "done" line when any step or check
failed or did not run. In that case the report ends with what is left:
`Not verified: :app:connectedDebugAndroidTest (no device).` A report may say
the work is done only when every step and every area check passed, or did not
need to run.
