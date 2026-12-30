# Example: shared

Build step 1: everything about an invoice that is true without a phone. Plain
Kotlin, no Android, no Room.

`invoices/InvoiceStatus.kt`. The label lives on the value.

```kotlin
package com.example.app.invoices

enum class InvoiceStatus(val label: String) {
    UNPAID("Unpaid"),
    OVERDUE("Overdue"),
    PAID("Paid"),
}
```

`invoices/Invoice.kt`. `Invoice` is a stored, valid record. `InvoiceDraft` is
what a user typed, so its fields may be missing.

```kotlin
package com.example.app.invoices

import kotlinx.datetime.LocalDate

data class Invoice(
    val id: Long,
    val customer: String,
    val amountMinor: Long,
    val dueDate: LocalDate,
    val status: InvoiceStatus,
)

data class InvoiceDraft(val customer: String, val amountMinor: Long?, val dueDate: LocalDate?)
```

`invoices/InvoiceRules.kt`. `problems()` returns every problem at once, so the
form can show them together. `canEdit` and
`canMarkPaid` are equal today and stay separate: they answer different
questions, and only one of them may change.

```kotlin
package com.example.app.invoices

const val CUSTOMER_MAX_LENGTH = 80
const val AMOUNT_MAX_MINOR = 1_000_000_000_00L

enum class InvoiceProblem(val message: String) {
    CUSTOMER_MISSING("Enter a customer"),
    CUSTOMER_TOO_LONG("Use at most $CUSTOMER_MAX_LENGTH characters"),
    AMOUNT_INVALID("Enter an amount above zero"),
    AMOUNT_TOO_LARGE("Enter a smaller amount"),
    DUE_DATE_MISSING("Enter a date like 2027-01-31"),
}

fun InvoiceDraft.problems(): Set<InvoiceProblem> = buildSet {
    if (customer.isBlank()) add(InvoiceProblem.CUSTOMER_MISSING)
    if (customer.trim().length > CUSTOMER_MAX_LENGTH) add(InvoiceProblem.CUSTOMER_TOO_LONG)
    if (amountMinor == null || amountMinor <= 0) add(InvoiceProblem.AMOUNT_INVALID)
    if (amountMinor != null && amountMinor > AMOUNT_MAX_MINOR) add(InvoiceProblem.AMOUNT_TOO_LARGE)
    if (dueDate == null) add(InvoiceProblem.DUE_DATE_MISSING)
}

val Invoice.canEdit: Boolean get() = status != InvoiceStatus.PAID

val Invoice.canMarkPaid: Boolean get() = status != InvoiceStatus.PAID
```

`core/Money.kt`. Shared by every feature.

```kotlin
package com.example.app.core

import kotlin.math.absoluteValue

private val moneyPattern = Regex("""(\d+)(?:\.(\d{1,2}))?""")

fun formatMoney(minor: Long): String {
    val sign = if (minor < 0) "-" else ""
    val rupees = (minor / 100).toString().removePrefix("-")
    val paise = (minor % 100).absoluteValue.toString().padStart(2, '0')
    return "$sign₹${groupIndian(rupees)}.$paise"
}

fun formatMoneyInput(minor: Long): String = formatMoney(minor).filter {
    it.isDigit() || it == '.' ||
        it == '-'
}

fun parseMoney(text: String): Long? {
    val match = moneyPattern.matchEntire(text.trim().replace(",", "")) ?: return null
    val (rupees, paise) = match.destructured
    return (rupees + paise.padEnd(2, '0')).toLongOrNull()
}

fun splitEvenly(totalMinor: Long, parts: Int): List<Long> {
    require(parts > 0)
    val share = totalMinor / parts
    val leftover = (totalMinor % parts).toInt()
    return List(parts) { index ->
        when {
            index < leftover -> share + 1
            index < -leftover -> share - 1
            else -> share
        }
    }
}

private fun groupIndian(digits: String): String {
    if (digits.length <= 3) return digits
    val head = digits.dropLast(3).reversed().chunked(2).joinToString(",").reversed()
    return "$head,${digits.takeLast(3)}"
}
```

`core/Today.kt`. The clock, as something a test can replace.

```kotlin
package com.example.app.core

import kotlin.time.Clock
import kotlinx.datetime.LocalDate
import kotlinx.datetime.TimeZoneContext
import kotlinx.datetime.todayIn

fun interface Today {
    operator fun invoke(): LocalDate
}

val systemToday = Today { Clock.System.todayIn(TimeZoneContext.System.currentTimeZone()) }
```
