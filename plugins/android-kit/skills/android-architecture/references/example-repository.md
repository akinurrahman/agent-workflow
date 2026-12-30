# Example: repository

Build step 3. The only code that knows both the table and the model.

`invoices/InvoiceMapper.kt`. One line per field.

```kotlin
package com.example.app.invoices

internal fun InvoiceEntity.toInvoice() = Invoice(
    id = id,
    customer = customer,
    amountMinor = amountMinor,
    dueDate = dueDate,
    status = status,
)
```

`invoices/InvoiceRepository.kt`. What `:app` sees. The result type names each
way a save can end.

```kotlin
package com.example.app.invoices

import kotlinx.coroutines.flow.Flow

sealed interface SaveInvoiceResult {
    data class Saved(val id: Long) : SaveInvoiceResult

    data class Invalid(val problems: Set<InvoiceProblem>) : SaveInvoiceResult

    data object Refused : SaveInvoiceResult
}

interface InvoiceRepository {
    fun observeAll(): Flow<List<Invoice>>

    fun observeOwedMinor(): Flow<Long>

    suspend fun find(id: Long): Invoice?

    suspend fun save(id: Long?, draft: InvoiceDraft): SaveInvoiceResult

    suspend fun markPaid(id: Long): Boolean

    suspend fun catchUpOverdue(): Int
}
```

`invoices/RoomInvoiceRepository.kt`.

```kotlin
package com.example.app.invoices

import com.example.app.core.Today
import com.example.app.core.database.AppDatabase
import com.example.app.core.database.inTransaction
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

internal class RoomInvoiceRepository(private val database: AppDatabase, private val today: Today) :
    InvoiceRepository {
    private val dao = database.invoiceDao()

    override fun observeAll(): Flow<List<Invoice>> =
        dao.observeAll().map { invoices -> invoices.map(InvoiceEntity::toInvoice) }

    override fun observeOwedMinor(): Flow<Long> = dao.observeOwedMinor()

    override suspend fun find(id: Long): Invoice? = dao.findById(id)?.toInvoice()

    override suspend fun save(id: Long?, draft: InvoiceDraft): SaveInvoiceResult {
        val problems = draft.problems()
        val amountMinor = draft.amountMinor
        val dueDate = draft.dueDate
        if (problems.isNotEmpty() || amountMinor == null || dueDate == null) {
            return SaveInvoiceResult.Invalid(problems)
        }
        val entity = InvoiceEntity(
            id = id ?: 0,
            customer = draft.customer.trim(),
            amountMinor = amountMinor,
            dueDate = dueDate,
            status = InvoiceStatus.UNPAID,
        )
        return database.inTransaction {
            val savedId = if (id == null) {
                dao.insert(entity)
            } else {
                if (find(id)?.canEdit != true) return@inTransaction SaveInvoiceResult.Refused
                dao.update(entity)
                id
            }
            markOverdue()
            SaveInvoiceResult.Saved(savedId)
        }
    }

    override suspend fun markPaid(id: Long): Boolean = database.inTransaction {
        val entity = dao.findById(id) ?: return@inTransaction false
        if (!entity.toInvoice().canMarkPaid) return@inTransaction false
        dao.update(entity.copy(status = InvoiceStatus.PAID))
        true
    }

    override suspend fun catchUpOverdue(): Int = database.inTransaction { markOverdue() }

    private suspend fun markOverdue(): Int {
        val overdue = dao.findUnpaidDueBefore(today())
        overdue.forEach { entity ->
            dao.update(entity.copy(status = InvoiceStatus.OVERDUE))
            dao.insertReminder(
                InvoiceReminderEntity(invoiceId = entity.id, dueDate = entity.dueDate),
            )
        }
        return overdue.size
    }
}
```

- The rules run here, before the write. A screen that forgets to check cannot
  save a bad invoice.
- Editing reads the invoice and then writes it, so both sit in one
  transaction. Otherwise it could be marked paid in between.
- `return@inTransaction` leaves the block with a value and commits. Only an
  exception rolls back, so check first and write after.
- `save` writes the invoice as unpaid and runs the overdue step in the same
  transaction. So a new invoice with a past due date is overdue at once, an
  edited one stays overdue, and one whose due date moved later is unpaid
  again. The reminder is right in each case, and no screen sees the step in
  between.
- `inTransaction` is shared by all repositories. It is in
  `database-safety.md`.
- `catchUpOverdue` takes no date. The repository asks `Today`, and tests pass
  their own.
