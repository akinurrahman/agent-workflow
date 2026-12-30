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

import androidx.room3.immediateTransaction
import androidx.room3.useWriterConnection
import com.example.app.core.Today
import com.example.app.core.database.AppDatabase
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
        if (id == null) return SaveInvoiceResult.Saved(dao.insert(entity))
        return inTransaction {
            if (find(id)?.canEdit != true) return@inTransaction SaveInvoiceResult.Refused
            dao.update(entity)
            SaveInvoiceResult.Saved(id)
        }
    }

    override suspend fun markPaid(id: Long): Boolean = inTransaction {
        val entity = dao.findById(id) ?: return@inTransaction false
        if (!entity.toInvoice().canMarkPaid) return@inTransaction false
        dao.update(entity.copy(status = InvoiceStatus.PAID))
        true
    }

    override suspend fun catchUpOverdue(): Int = inTransaction {
        val overdue = dao.findUnpaidDueBefore(today())
        overdue.forEach { entity ->
            dao.update(entity.copy(status = InvoiceStatus.OVERDUE))
            dao.insertReminder(
                InvoiceReminderEntity(invoiceId = entity.id, dueDate = entity.dueDate),
            )
        }
        overdue.size
    }

    private suspend fun <T> inTransaction(block: suspend () -> T): T =
        database.useWriterConnection { connection -> connection.immediateTransaction { block() } }
}
```

- The rules run here, before the write. A screen that forgets to check cannot
  save a bad invoice.
- Editing reads the invoice and then writes it, so both sit in one
  transaction. Otherwise it could be marked paid in between.
- `return@inTransaction` leaves the block with a value and commits. Only an
  exception rolls back, so check first and write after.
- Editing sets the status back to unpaid. A later due date may mean it is no
  longer overdue, and the next catch-up decides again.
- `catchUpOverdue` takes no date. The repository asks `Today`, and tests pass
  their own.
