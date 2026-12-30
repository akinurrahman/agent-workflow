---
name: testing-standards
description: What must be tested and how much in an Android app with :shared and :app modules - business rules, the Room database and its migrations, ViewModels, Compose screens and a few full flows on a device. Covers the required cases per piece (rule, list, save, action, delete, repeating work, migration, ViewModel, form, screen), money cases (zero, one paisa, very large, uneven splits that still add up), date cases (the 31st, February, leap day, a 28-day repeat, a run missed or happening twice), both sides of a limit, a refused write that changes nothing, two runs at once, mutation checks, fakes, unique test data, naming, what not to test, and flaky tests. Use this skill whenever writing or reviewing a test, adding a rule, an entity, a migration, a repository method, a ViewModel, a form, a screen or a worker, fixing a bug, or deciding whether a change needs a test on a device. Consult it even when the request sounds routine ("add a test for this", "cover the new screen") - the required case lists here are project-specific and cannot be inferred from the existing tests.
---

# Testing standards

What must be tested, at which level, and how much, in an Android app with a
`:shared` and an `:app` module.

This skill is the "what". It does not cover:

- Where each kind of test sits and how it is wired: Robolectric, the in-memory
  database, the migration helper, the fake repository. That is
  `android-kit:android-architecture`, its `example-tests.md` reference.
- Which commands to run before reporting done. That is `android-kit:verify`.

## How to use this skill

1. Read the rules below. Each one is something that goes wrong without it.
2. Open the reference for what you are adding and turn its case table into
   test names before writing any test body.
3. Run the test checks, right after the rules, before reporting complete.

### Which reference to read

| File                                    | Read it when                                                    |
| --------------------------------------- | --------------------------------------------------------------- |
| `references/rules-money-dates.md`       | you write a rule, or anything with an amount or a date          |
| `references/database-and-migrations.md` | you add or change a query, a write, an entity, or a catch-up    |
| `references/viewmodels-and-screens.md`  | you add a ViewModel, a form, a list or any other screen         |
| `references/device-flows.md`            | the change touches the database file, or what a user does       |
| `references/data-and-naming.md`         | you create test data, name a test, or pick how exact it must be |
| `references/mutation-checks.md`         | you are about to report a test as done                          |
| `references/example-cases.md`           | you want the full case list of one feature (`invoices`)         |

**If a case you need is not covered here**, copy the nearest existing test in
the repo and say in your summary which one and why. When an existing test and
this skill disagree, follow the skill for new tests, flag the old one in your
summary, and do not rewrite it unless asked.

## Output style and scope

No em dashes anywhere you write: test names, comments, commit messages, or the
summary you report back. Use a hyphen, a comma, or rewrite the sentence.

Test what the request changes. Tests go in the same commit as the code they
cover. A gap you notice in an existing test goes in your summary, not in the
same change.

## The levels

| Level                   | Where                                                 | Proves                                                   | Never                                   |
| ----------------------- | ----------------------------------------------------- | -------------------------------------------------------- | --------------------------------------- |
| Business rules          | `shared/src/commonTest`                               | every branch of a rule, money, dates                     | a database, a clock                     |
| Database and migrations | `shared/src/jvmTest`                                  | what is stored, transactions, the index, the user's rows | a mocked DAO                            |
| ViewModels              | `app/src/test`                                        | the state a screen gets, and that it comes back          | the real database, a screen             |
| Compose screens         | `app/src/test`                                        | what a user sees and which callback a tap runs           | a ViewModel, every branch of every rule |
| Full flows              | `app/src/androidTest`, `shared/src/androidDeviceTest` | what only a real Android decides                         | validation, messages, amounts           |

The first four run on the PC in seconds. Only the last needs a phone or an
emulator, so everything that can be proved above it is.

Run one test class with the module's task and `--tests`:

```sh
./gradlew :shared:jvmTest --tests "com.example.app.core.MoneyTest"
```

For `:app` the task is `:app:testDebugUnitTest`. A name that matches nothing
fails with "No tests found", so a typo cannot pass.

## The rules that actually matter

**1. Every branch of a rule is tested as plain Kotlin.**
Each problem a draft can have, each action that is allowed and each that is
refused, in `commonTest`. A refusal is checked for its exact problems, never
only "not valid": a rule that refuses for the wrong reason must fail its test.

**2. A limit is tested on both sides.**
The largest length that passes and the first that does not. The day an invoice
is due and the day after. Zero and one paisa. One side alone passes just as
well with `<` written as `<=`.

**3. Check a write where it lands. Check a refused write changed nothing.**
A successful write is read back from the database, not only from its result.
A refused write is checked to leave the row as it was and to add nothing next
to it: read the record before, try, and compare with the record after. The
result alone does not show that nothing happened.

**4. Money always gets these cases.**

| Case          | Example                                                     |
| ------------- | ----------------------------------------------------------- |
| Zero          | shown, refused or allowed: whichever the rule says          |
| One paisa     | the smallest amount is not lost or rounded away             |
| Very large    | the maximum the rules allow, and a sum of several such rows |
| Uneven splits | 100 paise in 3 parts gives 34, 33, 33 and adds up to 100    |

A split or a percentage is checked by adding the parts and comparing with the
total, over several totals. Detail in `references/rules-money-dates.md`.

**5. Dates always get these cases.**

| Case          | Expect                                                      |
| ------------- | ----------------------------------------------------------- |
| Monthly, 31st | 31 January, 28 February, 31 March, 30 April                 |
| Leap day      | 29 February in a leap year                                  |
| Every 28 days | moves through the month, never treated as monthly           |
| A run missed  | one entry per missed date, each with its own date, in order |
| A run twice   | the second adds nothing                                     |
| Nothing due   | nothing is written                                          |

The test picks the date. No test reads the clock: the class under test takes
`Today`, and the test passes its own.

**6. Mutation-check every test that guards a rule.**
Break the code the test guards, run the test, see it fail for the reason it
names, restore. Required for rules, money, dates, stored state, "changed
nothing", transactions, migrations, form state that must come back, and the
request a screen makes. Optional for "the title shows". Report what you broke
and which test failed in the PR summary or your final report, never in a commit
message. Detail
in `references/mutation-checks.md`.

**7. Repositories are tested on a real database, never a mocked one.**
An in-memory database, built by the app's own `buildAppDatabase`, new for each
test. SQL, the unique index and the transaction are the thing under test, and
a mock of the DAO has none of them. Cases per kind of method are in
`references/database-and-migrations.md`.

**8. A transaction is proved by breaking its last write.**
Make the second write fail, then check the first is gone. This is required for
every method that writes twice, and above all for one action over two features.
Without that test, removing the transaction goes unnoticed.

**9. Anything that can run twice at once is tested twice at once.**
A catch-up, a save, a payment. Start both together, then assert the total
effect and the final rows, never which one won. Then remove the guard and see
the test fail. If it still passes, it proves nothing about that guard.

**10. Every migration has a test with a real row in it.**
From the version before to the new one: a row with realistic values goes in at
the old version and comes out with the same values. The schema check that Room
does cannot see a lost or changed value. The test lands in the commit of the
migration.

**11. A ViewModel test asserts state, through a fake as strict as the real thing.**
Call the function a tap would call and check the state object. The fake
repository runs the real rules from `:shared` and refuses what the real one
refuses: a fake that accepts anything hides a bug. Every form has a test that
recreates its ViewModel and finds the typed text again.

**12. Screen tests act as the user.**
Find by text, label or content description, tap, and assert what is on the
screen and which callback ran with which id. Never assert a color, a modifier
or the inside of a composable. The screen composable takes state, so no
ViewModel is needed.

**13. A device test only for what a real Android decides.**
The database file being closed and opened again, the whole app starting, and
one main flow for a feature. Everything else is proved on the PC. With no
device attached they are not run, and that is what the report says. When they
are needed is in `references/device-flows.md`.

**14. Test data is unique, built per test, and never shared.**
Each test creates what it needs through a small function with defaults. No
test depends on another's rows or on the order they run in. On a device, where
data stays between runs, names are unique per run. Names and amounts are made
up.

**15. Names say the behaviour.**
`refuses to edit a paid invoice, changing nothing`. Never "works", "test 1" or
the name of the function. Device tests use camelCase, because old Android
versions refuse spaces.

**16. Do not test what is not yours.**
No test of Room, Compose, Navigation or WorkManager doing its job, of a
private function through a back door, of a constant against itself, or of a
fake returning what it was told. No screenshots and no coverage target.

**17. A flaky test is a bug, fixed or deleted in the same change.**
No retry anywhere. Wait for a condition, never a fixed time: no
`Thread.sleep`, and no `delay` that only hopes something has finished. Never
commit `@Ignore`.

## Test checks

Run these before reporting complete. The general gate (format, lint, tests,
build) is `android-kit:verify`.

1. Every branch of a new rule has a test, and a refusal asserts its problems
2. Every limit is tested on both sides
3. Every write is read back; every refused write is checked to change nothing
4. Anything with an amount has the four money cases
5. Anything with a date has the date cases, and no test reads the clock
6. Every method that writes twice has a test that breaks the last write
7. Work that can run twice has a test that runs it twice, and twice at once
8. An entity change has a migration test with a real row
9. Every form has a test that recreates its ViewModel
10. The fake repository runs the real rules
11. Every rule-guarding test was mutation-checked, and the report says how
12. A flow a user does was run on a device, or the report says it was not
13. No fixed wait, no retry, no `@Ignore`, no data shared between tests
14. Tests are in the same commit as the code
