# Example: tests

Where each kind of test sits and how it is wired. Which cases are required is
`android-kit:testing-standards`.

| Kind                                        | Folder                         | Runs on                      |
| ------------------------------------------- | ------------------------------ | ---------------------------- |
| rules, money, dates                         | `shared/src/commonTest`        | the PC                       |
| repositories, transactions, migrations      | `shared/src/jvmTest`           | the PC, with the real SQLite |
| the real database file on a real Android    | `shared/src/androidDeviceTest` | a device                     |
| ViewModels, screens, navigation, scheduling | `app/src/test`                 | the PC, with Robolectric     |
| full flows                                  | `app/src/androidTest`          | a device                     |

Database tests go in `jvmTest`, not `commonTest`. `commonTest` also runs as an
Android host test, and the bundled SQLite has no library for that.

Names in backticks may hold spaces and commas on the PC. Device tests use
plain camelCase names, because old Android versions refuse spaces.

## Repository

```kotlin
package com.example.app.invoices

import androidx.room3.Room
import androidx.room3.executeSQL
import androidx.room3.useReaderConnection
import androidx.room3.useWriterConnection
import com.example.app.core.database.AppDatabase
import com.example.app.core.database.buildAppDatabase
import kotlin.test.AfterTest
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertFailsWith
import kotlin.test.assertFalse
import kotlin.test.assertTrue
import kotlinx.coroutines.async
import kotlinx.coroutines.awaitAll
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.test.runTest
import kotlinx.datetime.LocalDate

class RoomInvoiceRepositoryTest {
    private var today = LocalDate(2027, 1, 31)
    private val database = buildAppDatabase(Room.inMemoryDatabaseBuilder<AppDatabase>())
    private val repository = RoomInvoiceRepository(database) { today }

    @AfterTest
    fun close() = database.close()

    @Test
    fun `saves an invoice and trims the customer`() = runTest {
        val id = create(customer = "  Asha Traders ")

        assertEquals(
            Invoice(id, "Asha Traders", 100_00, LocalDate(2027, 1, 31), InvoiceStatus.UNPAID),
            repository.find(id),
        )
    }

    @Test
    fun `refuses to edit a paid invoice, changing nothing`() = runTest {
        val id = create()
        repository.markPaid(id)
        val before = repository.find(id)

        val result = repository.save(id, draft(customer = "Someone else"))

        assertEquals(SaveInvoiceResult.Refused, result)
        assertEquals(before, repository.find(id))
    }

    @Test
    fun `marks an invoice overdue the day after it is due, not on the day`() = runTest {
        val id = create(dueDate = LocalDate(2027, 2, 1))

        assertEquals(0, repository.catchUpOverdue())
        today = LocalDate(2027, 2, 2)
        assertEquals(1, repository.catchUpOverdue())
        assertEquals(InvoiceStatus.OVERDUE, repository.find(id)?.status)
    }

    @Test
    fun `adds one reminder when the check runs twice at once`() = runTest {
        create()
        today = LocalDate(2027, 2, 1)

        val changed = List(2) { async { repository.catchUpOverdue() } }.awaitAll()

        assertEquals(1, changed.sum())
        assertEquals(1, reminderCount())
    }

    @Test
    fun `keeps an overdue invoice overdue when it is edited, with one reminder`() = runTest {
        val id = create()
        today = LocalDate(2027, 2, 1)
        repository.catchUpOverdue()

        repository.save(id, draft(customer = "Blue Door Cafe"))

        assertEquals(InvoiceStatus.OVERDUE, repository.find(id)?.status)
        assertEquals(1, reminderCount())
    }

    @Test
    fun `saves a new invoice with a past due date as overdue, with its reminder`() = runTest {
        today = LocalDate(2027, 2, 1)

        val id = create()

        assertEquals(InvoiceStatus.OVERDUE, repository.find(id)?.status)
        assertEquals(1, reminderCount())
    }

    @Test
    fun `makes an overdue invoice unpaid again when its due date moves to today`() = runTest {
        val id = create()
        today = LocalDate(2027, 2, 1)
        repository.catchUpOverdue()

        repository.save(id, draft(dueDate = today))

        assertEquals(InvoiceStatus.UNPAID, repository.find(id)?.status)
    }

    @Test
    fun `saves nothing when the reminder cannot be written`() = runTest {
        today = LocalDate(2027, 2, 1)
        exec("DROP TABLE invoice_reminders")

        assertFailsWith<Exception> { create() }

        assertEquals(emptyList(), repository.observeAll().first())
    }

    @Test
    fun `adds up what is owed, leaving out paid invoices`() = runTest {
        create(amountMinor = 1)
        create(amountMinor = 100_000_000_000)
        repository.markPaid(create(amountMinor = 5))

        assertEquals(100_000_000_001, repository.observeOwedMinor().first())
    }

    @Test
    fun `pays an invoice once`() = runTest {
        val id = create()

        assertTrue(repository.markPaid(id))
        assertFalse(repository.markPaid(id))
    }

    @Test
    fun `rolls back the status when the reminder cannot be written`() = runTest {
        val id = create()
        today = LocalDate(2027, 2, 1)
        exec("DROP TABLE invoice_reminders")

        assertFailsWith<Exception> { repository.catchUpOverdue() }

        assertEquals(InvoiceStatus.UNPAID, repository.find(id)?.status)
    }

    private suspend fun create(
        customer: String = "Asha Traders",
        amountMinor: Long = 100_00,
        dueDate: LocalDate = LocalDate(2027, 1, 31),
    ): Long {
        val result = repository.save(null, draft(customer, amountMinor, dueDate))
        return (result as SaveInvoiceResult.Saved).id
    }

    private fun draft(
        customer: String = "Asha Traders",
        amountMinor: Long = 100_00,
        dueDate: LocalDate = LocalDate(2027, 1, 31),
    ) = InvoiceDraft(customer, amountMinor, dueDate)

    private suspend fun reminderCount(): Long = database.useReaderConnection { connection ->
        connection.usePrepared("SELECT COUNT(*) FROM invoice_reminders") { statement ->
            statement.step()
            statement.getLong(0)
        }
    }

    private suspend fun exec(sql: String) {
        database.useWriterConnection { it.executeSQL(sql) }
    }
}
```

The rollback test breaks the second write on purpose, then checks that the
first one is gone.

## Migration

```kotlin
package com.example.app.core.database

import androidx.room3.testing.MigrationTestHelper
import androidx.sqlite.driver.bundled.BundledSQLiteDriver
import androidx.sqlite.execSQL
import kotlin.io.path.Path
import kotlin.io.path.createTempDirectory
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlinx.coroutines.test.runTest
import org.junit.Rule

class MigrationTest {
    @get:Rule
    val helper = MigrationTestHelper(
        schemaDirectoryPath = Path("schemas"),
        databasePath = createTempDirectory().resolve("migration.db"),
        driver = BundledSQLiteDriver(),
        databaseClass = AppDatabase::class,
    )

    @Test
    fun `1 to 2 keeps every invoice`() = runTest {
        val old = helper.createDatabase(1)
        old.execSQL(
            "INSERT INTO invoices (id, customer, amount_minor, due_date, status) " +
                "VALUES (7, 'Asha Traders', 12345650, '2027-01-31', 'UNPAID')",
        )
        old.close()

        val migrated = helper.runMigrationsAndValidate(2, emptyList())

        migrated.prepare(
            "SELECT customer, amount_minor, due_date, status FROM invoices WHERE id = 7",
        ).use {
            it.step()
            assertEquals(
                listOf("Asha Traders", "12345650", "2027-01-31", "UNPAID"),
                List(4) { column -> it.getText(column) },
            )
        }
        migrated.close()
    }

    @Test
    fun `2 to 3 keeps every reminder`() = runTest {
        val old = helper.createDatabase(2)
        old.execSQL(
            "INSERT INTO invoices (id, customer, amount_minor, due_date, status) " +
                "VALUES (7, 'Asha Traders', 12345650, '2027-01-31', 'OVERDUE')",
        )
        old.execSQL(
            "INSERT INTO invoice_reminders (id, invoice_id, due_date) VALUES (3, 7, '2027-01-31')",
        )
        old.close()

        val migrated = helper.runMigrationsAndValidate(3, emptyList())

        migrated.prepare("SELECT invoice_id, due_date FROM invoice_reminders WHERE id = 3").use {
            it.step()
            assertEquals(listOf("7", "2027-01-31"), List(2) { column -> it.getText(column) })
        }
        migrated.close()
    }
}
```

`runMigrationsAndValidate` compares the result with the exported schema. The
last assertion is the part it cannot do: check that the user's row came
through. A hand-written migration goes in the list it takes as its second
argument.

## The real database

```kotlin
package com.example.app.core.database

import android.content.Context
import androidx.test.core.app.ApplicationProvider
import androidx.test.ext.junit.runners.AndroidJUnit4
import com.example.app.core.appDatabaseBuilder
import com.example.app.invoices.InvoiceEntity
import com.example.app.invoices.InvoiceStatus
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlinx.coroutines.test.runTest
import kotlinx.datetime.LocalDate
import org.junit.runner.RunWith

@RunWith(AndroidJUnit4::class)
class AppDatabaseDeviceTest {
    private val context = ApplicationProvider.getApplicationContext<Context>()

    @Test
    fun keepsAnInvoiceAfterTheDatabaseIsClosedAndOpenedAgain() = runTest {
        context.deleteDatabase("app.db")
        val entity =
            InvoiceEntity(1, "Asha Traders", 100, LocalDate(2027, 1, 31), InvoiceStatus.UNPAID)
        val first = buildAppDatabase(appDatabaseBuilder(context))
        first.invoiceDao().insert(entity)
        first.close()

        val second = buildAppDatabase(appDatabaseBuilder(context))
        assertEquals(entity, second.invoiceDao().findById(1))
        second.close()
    }
}
```

## The fake repository

Hand-written, in `app/src/test`. It uses the real rules, so it refuses what
the real one refuses. It has no date, so it never marks anything overdue: that
is tested on the real repository.

```kotlin
package com.example.app.invoices

import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.flow.update

class FakeInvoiceRepository(vararg invoices: Invoice) : InvoiceRepository {
    private val rows = MutableStateFlow(invoices.toList())

    override fun observeAll(): Flow<List<Invoice>> = rows

    override fun observeOwedMinor(): Flow<Long> = rows.map { list ->
        list.filter { it.status != InvoiceStatus.PAID }.sumOf { it.amountMinor }
    }

    override suspend fun find(id: Long): Invoice? = rows.value.find { it.id == id }

    override suspend fun save(id: Long?, draft: InvoiceDraft): SaveInvoiceResult {
        val problems = draft.problems()
        if (problems.isNotEmpty()) return SaveInvoiceResult.Invalid(problems)
        if (id != null && find(id)?.canEdit != true) return SaveInvoiceResult.Refused
        val saved = Invoice(
            id = id ?: (rows.value.size + 1L),
            customer = draft.customer.trim(),
            amountMinor = checkNotNull(draft.amountMinor),
            dueDate = checkNotNull(draft.dueDate),
            status = InvoiceStatus.UNPAID,
        )
        rows.update { list -> list.filter { it.id != saved.id } + saved }
        return SaveInvoiceResult.Saved(saved.id)
    }

    override suspend fun markPaid(id: Long): Boolean {
        if (find(id)?.canMarkPaid != true) return false
        rows.update { list ->
            list.map {
                if (it.id ==
                    id
                ) {
                    it.copy(status = InvoiceStatus.PAID)
                } else {
                    it
                }
            }
        }
        return true
    }

    override suspend fun catchUpOverdue(): Int = 0
}
```

## ViewModel

```kotlin
package com.example.app.invoices

import androidx.lifecycle.createSavedStateHandle
import androidx.lifecycle.viewmodel.testing.viewModelScenario
import androidx.test.ext.junit.runners.AndroidJUnit4
import kotlin.test.AfterTest
import kotlin.test.BeforeTest
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertTrue
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.test.UnconfinedTestDispatcher
import kotlinx.coroutines.test.resetMain
import kotlinx.coroutines.test.runTest
import kotlinx.coroutines.test.setMain
import kotlinx.datetime.LocalDate
import org.junit.runner.RunWith

@OptIn(ExperimentalCoroutinesApi::class)
@RunWith(AndroidJUnit4::class)
class InvoiceFormViewModelTest {
    @BeforeTest
    fun setMain() = Dispatchers.setMain(UnconfinedTestDispatcher())

    @AfterTest
    fun resetMain() = Dispatchers.resetMain()

    @Test
    fun `keeps a half-filled form when Android kills the app`() {
        val repository = FakeInvoiceRepository()
        viewModelScenario {
            InvoiceFormViewModel(null, createSavedStateHandle(), repository)
        }.use { scenario ->
            val typed = InvoiceFormInput(customer = "Asha", amount = "12.")
            scenario.viewModel.change(typed)

            scenario.recreate()

            assertEquals(typed, scenario.viewModel.state.value.input)
        }
    }

    @Test
    fun `keeps typed changes over the stored invoice when Android kills the app`() {
        val stored = Invoice(1, "Asha", 100_00, LocalDate(2027, 1, 31), InvoiceStatus.UNPAID)
        val repository = FakeInvoiceRepository(stored)
        viewModelScenario {
            InvoiceFormViewModel(1, createSavedStateHandle(), repository)
        }.use { scenario ->
            scenario.viewModel.change(
                scenario.viewModel.state.value.input.copy(customer = "Blue Door"),
            )

            scenario.recreate()

            assertEquals("Blue Door", scenario.viewModel.state.value.input.customer)
        }
    }

    @Test
    fun `shows every problem and saves nothing for an empty form`() = runTest {
        val repository = FakeInvoiceRepository()
        viewModelScenario {
            InvoiceFormViewModel(null, createSavedStateHandle(), repository)
        }.use { scenario ->
            scenario.viewModel.save()

            assertEquals(
                setOf(
                    InvoiceProblem.CUSTOMER_MISSING,
                    InvoiceProblem.AMOUNT_INVALID,
                    InvoiceProblem.DUE_DATE_MISSING,
                ),
                scenario.viewModel.state.value.problems,
            )
            assertTrue(repository.observeAll().first().isEmpty())
        }
    }
}
```

`recreate()` is what Android does when it closes the app and brings it back.

## Screen

```kotlin
package com.example.app.invoices

import androidx.compose.ui.test.assertIsDisplayed
import androidx.compose.ui.test.junit4.v2.createComposeRule
import androidx.compose.ui.test.onNodeWithContentDescription
import androidx.compose.ui.test.onNodeWithText
import androidx.compose.ui.test.performClick
import androidx.test.ext.junit.runners.AndroidJUnit4
import com.example.app.theme.AppTheme
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlinx.datetime.LocalDate
import org.junit.Rule
import org.junit.runner.RunWith

@RunWith(AndroidJUnit4::class)
class InvoiceListScreenTest {
    @get:Rule
    val rule = createComposeRule()

    private val paidIds = mutableListOf<Long>()

    @Test
    fun `marks an invoice paid only after the dialog is confirmed`() {
        show(Invoice(7, "Asha Traders", 100_00, LocalDate(2027, 1, 31), InvoiceStatus.OVERDUE))
        rule.onNodeWithText("Overdue").assertIsDisplayed()

        rule.onNodeWithContentDescription("Mark Asha Traders as paid").performClick()
        rule.onNodeWithText("Cancel").performClick()
        assertEquals(emptyList(), paidIds)

        rule.onNodeWithContentDescription("Mark Asha Traders as paid").performClick()
        rule.onNodeWithText("Mark as paid").performClick()
        assertEquals(listOf(7L), paidIds)
    }

    private fun show(vararg invoices: Invoice) = rule.setContent {
        AppTheme {
            InvoiceListScreen(
                state = InvoiceListState(isLoading = false, invoices = invoices.toList()),
                onAdd = {},
                onEdit = {},
                onMarkPaid = { paidIds += it },
            )
        }
    }
}
```

## Navigation

```kotlin
package com.example.app

import androidx.activity.ComponentActivity
import androidx.compose.ui.test.assertIsDisplayed
import androidx.compose.ui.test.assertTextContains
import androidx.compose.ui.test.junit4.v2.createAndroidComposeRule
import androidx.compose.ui.test.onNodeWithText
import androidx.compose.ui.test.performClick
import androidx.compose.ui.test.performTextInput
import androidx.test.ext.junit.runners.AndroidJUnit4
import com.example.app.invoices.FakeInvoiceRepository
import com.example.app.invoices.Invoice
import com.example.app.invoices.InvoiceRepository
import com.example.app.invoices.InvoiceStatus
import com.example.app.theme.AppTheme
import kotlin.test.AfterTest
import kotlin.test.BeforeTest
import kotlin.test.Test
import kotlinx.datetime.LocalDate
import org.junit.Rule
import org.junit.runner.RunWith
import org.koin.core.context.startKoin
import org.koin.core.context.stopKoin
import org.koin.dsl.module

@RunWith(AndroidJUnit4::class)
class AppNavigationTest {
    @get:Rule
    val rule = createAndroidComposeRule<ComponentActivity>()

    private val invoices = FakeInvoiceRepository(
        Invoice(1, "Asha Traders", 100_00, LocalDate(2027, 1, 31), InvoiceStatus.UNPAID),
        Invoice(2, "Blue Door Cafe", 200_00, LocalDate(2027, 1, 31), InvoiceStatus.UNPAID),
    )

    @BeforeTest
    fun start() {
        startKoin { modules(appModule, module { single<InvoiceRepository> { invoices } }) }
    }

    @AfterTest
    fun stop() = stopKoin()

    @Test
    fun `opens each invoice with its own form`() {
        show()
        rule.onNodeWithText("Asha Traders").performClick()
        rule.onNodeWithText("100.00").assertIsDisplayed()
        rule.onNodeWithText("Cancel").performClick()

        rule.onNodeWithText("Blue Door Cafe").performClick()

        rule.onNodeWithText("200.00").assertIsDisplayed()
    }

    @Test
    fun `starts a new form empty after a half-filled one was cancelled`() {
        show()
        rule.onNodeWithText("Add invoice").performClick()
        rule.onNodeWithText("Customer").performTextInput("Half typed")
        rule.onNodeWithText("Half typed").assertIsDisplayed()
        rule.onNodeWithText("Cancel").performClick()

        rule.onNodeWithText("Add invoice").performClick()

        rule.onNodeWithText("Half typed").assertDoesNotExist()
    }

    private fun show() = rule.setContent { AppTheme { AppNavigation() } }
}
```

Both tests fail when `rememberViewModelStoreNavEntryDecorator()` is removed.

## Scheduling

```kotlin
package com.example.app.invoices

import android.content.Context
import androidx.test.core.app.ApplicationProvider
import androidx.test.ext.junit.runners.AndroidJUnit4
import androidx.work.WorkManager
import androidx.work.testing.WorkManagerTestInitHelper
import kotlin.test.Test
import kotlin.test.assertEquals
import org.junit.runner.RunWith

@RunWith(AndroidJUnit4::class)
class OverdueWorkerTest {
    @Test
    fun `schedules one check however often the app starts`() {
        val context = ApplicationProvider.getApplicationContext<Context>()
        WorkManagerTestInitHelper.initializeTestWorkManager(context)

        repeat(2) { scheduleOverdueCheck(context) }

        assertEquals(
            1,
            WorkManager.getInstance(context).getWorkInfosForUniqueWork("overdue-check").get().size,
        )
    }
}
```

## A full flow

```kotlin
package com.example.app

import androidx.compose.ui.test.ExperimentalTestApi
import androidx.compose.ui.test.hasText
import androidx.compose.ui.test.junit4.v2.createAndroidComposeRule
import androidx.compose.ui.test.onNodeWithText
import androidx.compose.ui.test.performClick
import androidx.compose.ui.test.performTextInput
import androidx.test.ext.junit.runners.AndroidJUnit4
import kotlin.test.Test
import org.junit.Rule
import org.junit.runner.RunWith

@OptIn(ExperimentalTestApi::class)
@RunWith(AndroidJUnit4::class)
class InvoiceFlowTest {
    @get:Rule
    val rule = createAndroidComposeRule<MainActivity>()

    @Test
    fun addsAnInvoiceAndStillShowsItAfterTheScreenIsRecreated() {
        val customer = "Customer ${System.nanoTime()}"
        rule.waitUntilExactlyOneExists(hasText("Add invoice"))
        rule.onNodeWithText("Add invoice").performClick()
        rule.onNodeWithText("Customer").performTextInput(customer)
        rule.onNodeWithText("Amount").performTextInput("1234.50")
        rule.onNodeWithText("Due date (YYYY-MM-DD)").performTextInput("2099-01-31")
        rule.onNodeWithText("Save").performClick()
        rule.waitUntilExactlyOneExists(hasText(customer))

        rule.activityRule.scenario.recreate()

        rule.waitUntilExactlyOneExists(hasText(customer))
    }
}
```

The customer name is unique per run, because the debug app keeps its data
between runs.
