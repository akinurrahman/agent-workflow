# Background work

Detail for rule 14 in `SKILL.md`. The code is in `example-background.md`.

## What Android promises

A server cron runs at 09:00. WorkManager runs a job some time after it is
due, when the phone allows it. Battery saving can delay it for hours, some
phone makers stop it completely, and "force stop" cancels it until the app is
opened again. A periodic job cannot repeat more often than every 15 minutes.

So a job is never the only thing that makes something happen. It is a
shortcut that does the work early. Opening the app does the same work, always.

## The three parts

| Part                | Where                         | Does                                           |
| ------------------- | ----------------------------- | ---------------------------------------------- |
| The catch-up method | the repository, in `:shared`  | everything due up to today, in one transaction |
| The worker          | the feature folder, in `:app` | calls it, returns `Result.success()`           |
| The call on open    | `MainActivity`, on `STARTED`  | calls it                                       |

On `STARTED`, not in `onCreate`: a phone that stays on overnight brings the
same activity back the next morning without creating it again.

## Never twice

The worker and the app can run the method at the same moment. Three guards,
each for a different case:

- The transaction makes the second run wait, then see the first one's result.
- The unique index refuses a second entry for the same invoice and due date,
  whatever the code does.
- `OnConflictStrategy.IGNORE` turns that refusal into "already done".

Pick the unique columns by asking what makes the entry the same one. For a
repeating rule it is the rule's id and the date the entry is for, never the
date the job ran.

## More than one missed

A phone that was off for three months owes three entries. The catch-up adds
one for each due date, each with its own date, in order. Never one entry for
today that stands for all of them. `monthlyDueBy` and `everyDaysDueBy` in
`money-and-dates.md` give the list, and `example-repeating.md` adds the
entries.

Keep the last date added on the rule itself. Working it out from the newest
entry brings back an entry the user deleted.

## Exact time

A job that must fire at an exact minute (an alarm clock) is not WorkManager's
job, and Android limits who may do it. Ask before building one.

## Notifications

A notification needs a permission on current Android versions, so rule 17
applies: the reminder is still recorded and shown inside the app when the
user refuses.
