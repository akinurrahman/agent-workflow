# Database safety

Detail for rules 10 and 15 in `SKILL.md`. There is no server copy and no
backup you can restore for a user. A migration that fails on their phone
fails on the only copy.

## Changing an entity

1. Change the `@Entity` class.
2. Raise `version` in `@Database` by one.
3. Add the migration: automatic when Room can work it out, by hand when it
   cannot (below).
4. Run `./gradlew :shared:kspAndroidMain :shared:kspKotlinJvm`. Room writes
   `shared/schemas/<database class>/<version>.json`. Both tasks, because Room
   compares the schema of the two targets and stops with "Inconsistency
   detected" when one of them is old.
5. Read the SQL. For an automatic migration it is in
   `shared/build/generated/ksp/jvm/`, in the file ending
   `AutoMigration_<from>_<to>_Impl.kt`.
6. Write the migration test: a row with real values goes in at the old
   version, and comes out unchanged at the new one.

All of it lands in one commit. Look at `git status` before it: exactly one
schema file is new and none is changed. A changed older file means step 2 was
forgotten. Room does not complain, it overwrites the file, and the app then
crashes on every phone that has the old table. Restore the file with git and
raise the version.

While the change is still on your branch, the new schema file may change with
it. Once a version is in a release, its file is history: never edit or delete
it, raise the version again instead.

## Automatic or by hand

| Change                                                                                         | Migration                                           |
| ---------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| a new table, a new index, a new column that is nullable or has a `defaultValue`                | `AutoMigration(from = 1, to = 2)`                   |
| a renamed or dropped table or column                                                           | `AutoMigration` with a `spec` class that says which |
| filling a new column from old data, splitting or merging tables, anything Room cannot work out | by hand                                             |

A rename without a spec looks like a drop and an add. Room stops the build and
asks. Never answer with a delete to make it pass.

By hand:

```kotlin
internal val migration3To4 = object : Migration(3, 4) {
    override suspend fun migrate(connection: SQLiteConnection) {
        connection.execSQL("ALTER TABLE invoices ADD COLUMN note TEXT NOT NULL DEFAULT ''")
    }
}
```

`execSQL` is `androidx.sqlite.execSQL`. The migration is added with
`.addMigrations(migration3To4)` in `buildAppDatabase`. A new `NOT NULL` column
also needs the same default on the entity, `@ColumnInfo(defaultValue = "")`,
or the migrated table does not match. When a migration is missing, the error
suggests `fallbackToDestructiveMigration`. Never take that advice (rule 15).

Write the SQL out in full. A constant or a table name taken from the code
changes later, and the migration must not.

## What can lose data

Name each of these out loud before writing it, with what is lost:

- dropping a table or a column
- a narrower type, or `NOT NULL` on a column that has empty rows
- a new unique index on a column that already has duplicates
- renaming an enum value: Room stores the name, and old rows still hold it
- changing what a converter writes, e.g. the text form of a date
- `onDelete = CASCADE`: deleting a parent deletes its rows

## Transactions

`core/database/Transaction.kt` holds the only form, and every repository uses
it:

```kotlin
package com.example.app.core.database

import androidx.room3.immediateTransaction
import androidx.room3.useWriterConnection

internal suspend fun <T> AppDatabase.inTransaction(block: suspend () -> T): T =
    useWriterConnection { connection -> connection.immediateTransaction { block() } }
```

DAO calls inside the block join the transaction. An exception rolls all of it
back. Keep it short, and never wait for anything but the database inside it.

A repository method that opens a transaction may be called inside another one.
The inner one becomes part of the outer one: when the outer one fails, what
the inner one wrote is gone too. `example-repeating.md` has the case.

## Backup

Android can copy an app's data to the user's Google account and to their next
phone. For an app whose only copy is on the phone, that is the one safety net
it gets for free, and it also means the data leaves the phone. Which one the
app wants is the user's decision, so ask, then write the answer in the
manifest rather than leaving the default, which is on.

`example-wiring.md` shows the answer "keep it on the phone". It takes two
places: on Android 12 and newer, `allowBackup="false"` can still leave the copy
to a new phone on, and only the rules file turns that off. A transfer type that
the rules file does not mention is fully on.
