# Example: repeating entries, and two features in one action

A small second feature, `expenses`. A rule such as "rent, 500 a month from 31
January" adds an expense for every date it is due, and an expense can be billed
to a customer as an invoice. Entering a rule is left out: it needs a draft, a
problems check and a `save`, the same as an invoice.

`expenses/ExpenseRuleEntity.kt`. `everyDays` is `null` for a monthly rule, and
28 for one that repeats every 28 days. `lastAdded` is the last date that was
added.

```kotlin
package com.example.app.expenses

import androidx.room3.ColumnInfo
import androidx.room3.Entity
import androidx.room3.PrimaryKey
import kotlinx.datetime.LocalDate

@Entity(tableName = "expense_rules")
internal data class ExpenseRuleEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val name: String,
    @ColumnInfo(name = "amount_minor") val amountMinor: Long,
    @ColumnInfo(name = "start_date") val startDate: LocalDate,
    @ColumnInfo(name = "every_days") val everyDays: Int? = null,
    @ColumnInfo(name = "last_added") val lastAdded: LocalDate? = null,
)
```

`expenses/ExpenseEntity.kt`. The unique index is on the rule and the date the
entry is for. An expense typed by hand has no rule, and SQLite lets any number
of those share a date, because it never treats two `NULL`s as equal. Deleting a
rule keeps the expenses it added.

```kotlin
package com.example.app.expenses

import androidx.room3.ColumnInfo
import androidx.room3.Entity
import androidx.room3.ForeignKey
import androidx.room3.Index
import androidx.room3.PrimaryKey
import kotlinx.datetime.LocalDate

@Entity(
    tableName = "expenses",
    foreignKeys = [
        ForeignKey(
            entity = ExpenseRuleEntity::class,
            parentColumns = ["id"],
            childColumns = ["rule_id"],
            onDelete = ForeignKey.SET_NULL,
        ),
    ],
    indices = [Index("rule_id", "due_date", unique = true)],
)
internal data class ExpenseEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    @ColumnInfo(name = "rule_id") val ruleId: Long?,
    val name: String,
    @ColumnInfo(name = "amount_minor") val amountMinor: Long,
    @ColumnInfo(name = "due_date") val dueDate: LocalDate,
    @ColumnInfo(name = "is_billed") val isBilled: Boolean = false,
)
```

`expenses/ExpenseDao.kt`. `insertIfNew` returns `-1` when the index refused the
row.

```kotlin
package com.example.app.expenses

import androidx.room3.Dao
import androidx.room3.Insert
import androidx.room3.OnConflictStrategy
import androidx.room3.Query
import androidx.room3.Update

@Dao
internal interface ExpenseDao {
    @Query("SELECT * FROM expense_rules ORDER BY id")
    suspend fun findRules(): List<ExpenseRuleEntity>

    @Insert
    suspend fun insertRule(rule: ExpenseRuleEntity): Long

    @Update
    suspend fun updateRule(rule: ExpenseRuleEntity)

    @Query("SELECT * FROM expenses WHERE id = :id")
    suspend fun findById(id: Long): ExpenseEntity?

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insertIfNew(expense: ExpenseEntity): Long

    @Update
    suspend fun update(expense: ExpenseEntity)
}
```

`expenses/ExpenseRepository.kt`.

```kotlin
package com.example.app.expenses

import com.example.app.invoices.SaveInvoiceResult
import kotlinx.datetime.LocalDate

interface ExpenseRepository {
    suspend fun catchUpRepeating(): Int

    suspend fun bill(id: Long, customer: String, dueDate: LocalDate): SaveInvoiceResult
}
```

`expenses/RoomExpenseRepository.kt`.

```kotlin
package com.example.app.expenses

import com.example.app.core.Today
import com.example.app.core.database.AppDatabase
import com.example.app.core.database.inTransaction
import com.example.app.core.everyDaysDueBy
import com.example.app.core.monthlyDueBy
import com.example.app.invoices.InvoiceDraft
import com.example.app.invoices.InvoiceRepository
import com.example.app.invoices.SaveInvoiceResult
import kotlinx.datetime.LocalDate

internal class RoomExpenseRepository(
    private val database: AppDatabase,
    private val invoices: InvoiceRepository,
    private val today: Today,
) : ExpenseRepository {
    private val dao = database.expenseDao()

    override suspend fun catchUpRepeating(): Int = database.inTransaction {
        val today = today()
        dao.findRules().sumOf { rule -> addMissed(rule, today) }
    }

    override suspend fun bill(id: Long, customer: String, dueDate: LocalDate): SaveInvoiceResult =
        database.inTransaction {
            val expense = dao.findById(id)
            if (expense == null || expense.isBilled) return@inTransaction SaveInvoiceResult.Refused
            val result = invoices.save(null, InvoiceDraft(customer, expense.amountMinor, dueDate))
            if (result is SaveInvoiceResult.Saved) dao.update(expense.copy(isBilled = true))
            result
        }

    private suspend fun addMissed(rule: ExpenseRuleEntity, today: LocalDate): Int {
        val missed = rule.dueBy(today)
        if (missed.isEmpty()) return 0
        val added = missed.count { date ->
            val expense = ExpenseEntity(
                ruleId = rule.id,
                name = rule.name,
                amountMinor = rule.amountMinor,
                dueDate = date,
            )
            dao.insertIfNew(expense) != -1L
        }
        dao.updateRule(rule.copy(lastAdded = missed.last()))
        return added
    }
}

private fun ExpenseRuleEntity.dueBy(today: LocalDate): List<LocalDate> = if (everyDays == null) {
    monthlyDueBy(startDate, lastAdded, today)
} else {
    everyDaysDueBy(startDate, everyDays, lastAdded, today)
}
```

## The repeating rule

- All missed dates of all rules, and the new `lastAdded`, are one transaction.
  Android can close the app in the middle, and then nothing was added and the
  next run starts again.
- `lastAdded` is what stops a second entry on a normal day, and what keeps a
  deleted entry deleted. The unique index is what holds when `lastAdded` is
  wrong.
- `everyDaysDueBy` throws on zero days, so the check that refuses it belongs in
  the rule's problems, before it is saved.

## Two features in one action

`bill` starts in expenses, so it is a method there, and it uses the invoice
repository, never the invoice DAO. The invoice's own checks and its overdue
step still run.

- `invoices.save` opens a transaction of its own. Inside `bill` it joins the
  outer one, so when marking the expense fails, the invoice is gone too.
- `save` can refuse without an exception, and a refusal rolls nothing back. So
  it goes first, and the expense is changed only when it says `Saved`.
- Expenses know about invoices, and invoices know nothing about expenses. When
  both directions seem needed, the action is in the wrong feature.

## Testing it

Make the second write fail for real, and check that the first one is gone. A
trigger does it without touching the code:

```sql
CREATE TRIGGER refuse BEFORE UPDATE ON expenses
BEGIN SELECT RAISE(ABORT, 'refused'); END
```

After `bill` throws, there is no invoice. The same trigger on `expense_rules`
shows that a failed catch-up adds no expense.
