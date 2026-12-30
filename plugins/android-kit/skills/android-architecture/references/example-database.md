# Example: database

Build step 2. Everything here is `internal`: `:app` cannot see it.

`invoices/InvoiceEntity.kt`. The index covers the overdue query.

```kotlin
package com.example.app.invoices

import androidx.room3.ColumnInfo
import androidx.room3.Entity
import androidx.room3.Index
import androidx.room3.PrimaryKey
import kotlinx.datetime.LocalDate

@Entity(tableName = "invoices", indices = [Index("status", "due_date")])
internal data class InvoiceEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val customer: String,
    @ColumnInfo(name = "amount_minor") val amountMinor: Long,
    @ColumnInfo(name = "due_date") val dueDate: LocalDate,
    val status: InvoiceStatus,
)
```

`invoices/InvoiceReminderEntity.kt`. The unique index is what makes a second
reminder for the same due date impossible.

```kotlin
package com.example.app.invoices

import androidx.room3.ColumnInfo
import androidx.room3.Entity
import androidx.room3.ForeignKey
import androidx.room3.Index
import androidx.room3.PrimaryKey
import kotlinx.datetime.LocalDate

@Entity(
    tableName = "invoice_reminders",
    foreignKeys = [
        ForeignKey(
            entity = InvoiceEntity::class,
            parentColumns = ["id"],
            childColumns = ["invoice_id"],
            onDelete = ForeignKey.CASCADE,
        ),
    ],
    indices = [Index("invoice_id", "due_date", unique = true)],
)
internal data class InvoiceReminderEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    @ColumnInfo(name = "invoice_id") val invoiceId: Long,
    @ColumnInfo(name = "due_date") val dueDate: LocalDate,
)
```

`invoices/InvoiceDao.kt`. Reads that a screen follows return a `Flow` and run
again by themselves when the table changes, so there is no cache to
invalidate. Everything else is `suspend`. The total is SQL.

```kotlin
package com.example.app.invoices

import androidx.room3.Dao
import androidx.room3.Insert
import androidx.room3.OnConflictStrategy
import androidx.room3.Query
import androidx.room3.Update
import kotlinx.coroutines.flow.Flow
import kotlinx.datetime.LocalDate

@Dao
internal interface InvoiceDao {
    @Query("SELECT * FROM invoices ORDER BY due_date, id")
    fun observeAll(): Flow<List<InvoiceEntity>>

    @Query("SELECT COALESCE(SUM(amount_minor), 0) FROM invoices WHERE status != 'PAID'")
    fun observeOwedMinor(): Flow<Long>

    @Query("SELECT * FROM invoices WHERE id = :id")
    suspend fun findById(id: Long): InvoiceEntity?

    @Query("SELECT * FROM invoices WHERE status = 'UNPAID' AND due_date < :today")
    suspend fun findUnpaidDueBefore(today: LocalDate): List<InvoiceEntity>

    @Insert
    suspend fun insert(invoice: InvoiceEntity): Long

    @Update
    suspend fun update(invoice: InvoiceEntity)

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insertReminder(reminder: InvoiceReminderEntity)
}
```

`core/database/AppDatabase.kt`. One database for the app. Room writes the
`actual` side of the constructor object, which is why the warning is
suppressed. `buildAppDatabase` is used by the app and by the tests, so both
get the same driver and settings.

```kotlin
package com.example.app.core.database

import androidx.room3.AutoMigration
import androidx.room3.ColumnTypeConverter
import androidx.room3.ColumnTypeConverters
import androidx.room3.ConstructedBy
import androidx.room3.Database
import androidx.room3.RoomDatabase
import androidx.room3.RoomDatabaseConstructor
import androidx.sqlite.driver.bundled.BundledSQLiteDriver
import com.example.app.expenses.ExpenseDao
import com.example.app.expenses.ExpenseEntity
import com.example.app.expenses.ExpenseRuleEntity
import com.example.app.invoices.InvoiceDao
import com.example.app.invoices.InvoiceEntity
import com.example.app.invoices.InvoiceReminderEntity
import kotlinx.coroutines.Dispatchers
import kotlinx.datetime.LocalDate

@Database(
    entities = [
        InvoiceEntity::class,
        InvoiceReminderEntity::class,
        ExpenseRuleEntity::class,
        ExpenseEntity::class,
    ],
    version = 3,
    autoMigrations = [AutoMigration(from = 1, to = 2), AutoMigration(from = 2, to = 3)],
)
@ColumnTypeConverters(DateConverters::class)
@ConstructedBy(AppDatabaseConstructor::class)
internal abstract class AppDatabase : RoomDatabase() {
    abstract fun invoiceDao(): InvoiceDao

    abstract fun expenseDao(): ExpenseDao
}

@Suppress("KotlinNoActualForExpect")
internal expect object AppDatabaseConstructor : RoomDatabaseConstructor<AppDatabase> {
    override fun initialize(): AppDatabase
}

internal class DateConverters {
    @ColumnTypeConverter
    fun toText(date: LocalDate): String = date.toString()

    @ColumnTypeConverter
    fun toDate(text: String): LocalDate = LocalDate.parse(text)
}

internal fun buildAppDatabase(builder: RoomDatabase.Builder<AppDatabase>): AppDatabase = builder
    .setDriver(BundledSQLiteDriver())
    .setQueryCoroutineContext(Dispatchers.IO)
    .build()
```

Version 1 had only invoices, reminders came with version 2 and expenses with
version 3 (`example-repeating.md`). Room could write both migrations itself. A
change it cannot write is in `database-safety.md`.
