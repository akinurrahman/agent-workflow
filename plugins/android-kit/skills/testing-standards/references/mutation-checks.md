# Mutation checks

Detail for rule 6 in `SKILL.md`. A test that has never failed has not shown it
can. Before a new test counts as done, break the code it guards and watch it
fail.

## The steps

1. Start from a clean tree, or save a copy of the file you will break.
2. Run the new test green.
3. Make the smallest change to the code under test that the test should catch
   (the table below). Look at the file: the change must really be there.
4. Run the test. It must fail, and its message must point at the rule, not at
   a crash somewhere else.
5. Undo the break from the saved copy, or by reverting your one edit by hand,
   never with git (below). Check that `git status` shows only what was there
   before step 3. Run the test green again.
6. Write down what you broke and which test failed, for the report.

Break the code, never the test. A test that still passes is rewritten, then
checked again.

A break that changes no behaviour shows redundant code: remove it. Keep it
only when it is a required guard, with a short comment saying why.

## Runs that do not count

| Trap                               | Why                                                    | Do                                       |
| ---------------------------------- | ------------------------------------------------------ | ---------------------------------------- |
| `git restore` or `git checkout --` | it wipes every uncommitted change in the file          | restore from the saved copy              |
| The build fails to compile         | no test ran, so none failed                            | break it in a way that compiles          |
| An edit that did not match         | the code was never broken, and the green run is normal | read the file before running             |
| The task says `UP-TO-DATE`         | Gradle saw no change and ran nothing                   | the break is missing, or use `--rerun`   |
| A changed entity                   | Room wrote a new schema file over the old one          | restore the file in `shared/schemas` too |

## What to break

| Test guards               | Break                                                      |
| ------------------------- | ---------------------------------------------------------- |
| A limit                   | `<` to `<=`                                                |
| A problem in a draft      | remove its line                                            |
| An allowed action         | return `true` always                                       |
| A split that adds up      | drop the leftover                                          |
| Monthly dates             | count from the previous date                               |
| A missed run              | add only the newest date                                   |
| "Nothing changed"         | move the write before the check                            |
| Stored state              | skip the write but keep the result                         |
| An effect of a save       | remove the step                                            |
| A transaction             | make the shared helper run the block without one           |
| A second entry            | remove `unique = true`; on its own, not with another guard |
| A migration               | drop the default, or fill the column with a wrong value    |
| Form text that comes back | stop writing to `SavedStateHandle`                         |
| One form per record       | remove the ViewModel decorator from `NavDisplay`           |
| A confirm dialog          | run the action on the first tap                            |

## When it is required

| Test                                                 | Required |
| ---------------------------------------------------- | -------- |
| Rules, limits, money, dates                          | yes      |
| Stored state, nothing changed, transactions, indexes | yes      |
| Migrations                                           | yes      |
| Form state after `recreate()`, navigation            | yes      |
| A screen action and its id                           | yes      |
| "The title shows"                                    | no       |
| A device flow                                        | no       |

## Reporting

In the PR summary or the final report, never in a commit message:

```
Mutation checks
- RoomInvoiceRepositoryTest: removed the overdue step from save -> "saves a new invoice with a past due date as overdue, with its reminder" failed
- ScheduleTest: > to >= on the last date -> "has nothing due the day before the next date" failed
- RoomExpenseRepositoryTest: ran bill without a transaction -> "saves no invoice when the expense cannot be marked billed" failed
```

One line per rule, not per run. A check you skipped is listed with the reason.
