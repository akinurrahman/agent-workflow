# Database and migrations

Detail for rules 3, 7, 8, 9 and 10 in `SKILL.md`. Tests in
`shared/src/jvmTest`, on a real SQLite.

## Cases per kind of method

| Kind                | Required                                                                                         |
| ------------------- | ------------------------------------------------------------------------------------------------ |
| List                | order, with rows that cannot tie; empty; each filter alone                                       |
| Total               | no rows, one row, the largest amounts, and the rows it must leave out                            |
| Add                 | every field read back, the text trimmed, a refused draft stores nothing                          |
| Edit                | the change read back, other rows untouched, an unknown id, a record that may no longer be edited |
| Action              | the new state, the second time, each state that refuses it                                       |
| Delete              | the row is gone, what belonged to it is gone or kept as the rule says, an unknown id             |
| Catch-up            | nothing due, one due, several missed, run twice, two runs at once, a deleted entry stays deleted |
| Save with an effect | the effect too: a past due date makes the invoice overdue at once, with its reminder             |

## A write that is refused

```kotlin
val before = repository.find(id)

val result = repository.save(id, draft(customer = "Someone else"))

assertEquals(SaveInvoiceResult.Refused, result)
assertEquals(before, repository.find(id))
```

Check what sits next to it as well: no reminder, no entry in another feature.

## A transaction

Break the last write for real, then look at the first. Dropping a table works
when the method only writes to it. When it also reads it, a trigger refuses
only the write:

```sql
CREATE TRIGGER refuse BEFORE UPDATE ON expenses
BEGIN SELECT RAISE(ABORT, 'refused'); END
```

For one action over two features, test both ways to fail: the second write
throws, and the first call refuses.

## Two at once

```kotlin
val changed = List(2) { async { repository.catchUpOverdue() } }.awaitAll()

assertEquals(1, changed.sum())
assertEquals(1, reminderCount())
```

Assert the sum and the rows, never which run did the work. A repeating rule
has more than one guard: the transaction, the last date added, and the unique
index. Give each its own test, or one hides that another is missing. For the
index, clear the last date added and run again.

Room lets one writer in at a time, so a run at once can stay correct even
with the transaction removed. It is the test that breaks the last write that
guards the transaction.

## Migrations

| Case                          | Assert                                                    |
| ----------------------------- | --------------------------------------------------------- |
| Each version to the next      | the schema check passes, and a real row keeps every value |
| A new column                  | old rows have the default                                 |
| A column filled from old data | the value, for an ordinary row and for an empty one       |
| A dropped or renamed column   | what the user had is where it now belongs                 |
| A new unique index            | what happens to rows that already repeat                  |

- Insert the row with plain SQL at the old version. The current entity class
  does not describe the old table.
- Never change an old migration test to make it pass. The old version is on
  someone's phone.
- `:shared:connectedAndroidDeviceTest` opens the real file on a real Android
  after a schema change (`device-flows.md`).
