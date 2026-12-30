# Example: screens

Build step 5. Theme, shared dialog, then the two screens.

`theme/Theme.kt`. The colors here are made up.

```kotlin
package com.example.app.theme

import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.darkColorScheme
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.Composable
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp

object Spacing {
    val small = 8.dp
    val medium = 16.dp
    val large = 24.dp
}

private val lightColors = lightColorScheme(primary = Color(0xFF1F5FA8), error = Color(0xFFB3261E))
private val darkColors = darkColorScheme(primary = Color(0xFFA6C8FF), error = Color(0xFFF2B8B5))

@Composable
fun AppTheme(content: @Composable () -> Unit) {
    MaterialTheme(
        colorScheme = if (isSystemInDarkTheme()) darkColors else lightColors,
        content = content,
    )
}
```

`ui/ConfirmDialog.kt`.

```kotlin
package com.example.app.ui

import androidx.compose.material3.AlertDialog
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.Composable
import androidx.compose.ui.tooling.preview.PreviewLightDark
import com.example.app.theme.AppTheme

@Composable
fun ConfirmDialog(
    title: String,
    message: String,
    confirmLabel: String,
    onConfirm: () -> Unit,
    onDismiss: () -> Unit,
    isDestructive: Boolean = false,
) {
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text(title) },
        text = { Text(message) },
        confirmButton = {
            TextButton(onClick = onConfirm) {
                Text(
                    text = confirmLabel,
                    color = with(MaterialTheme.colorScheme) {
                        if (isDestructive) error else primary
                    },
                )
            }
        },
        dismissButton = { TextButton(onClick = onDismiss) { Text("Cancel") } },
    )
}

@PreviewLightDark
@Composable
private fun ConfirmDialogPreview() {
    AppTheme {
        ConfirmDialog(
            title = "Mark as paid?",
            message = "Asha Traders will no longer be reminded.",
            confirmLabel = "Mark as paid",
            onConfirm = {},
            onDismiss = {},
        )
    }
}
```

`invoices/InvoiceStatusText.kt`. The one place a status gets a color. The word
comes from the enum.

```kotlin
package com.example.app.invoices

import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.tooling.preview.PreviewLightDark
import com.example.app.theme.AppTheme

@Composable
fun InvoiceStatusText(status: InvoiceStatus) {
    val color = when (status) {
        InvoiceStatus.UNPAID -> MaterialTheme.colorScheme.onSurfaceVariant
        InvoiceStatus.OVERDUE -> MaterialTheme.colorScheme.error
        InvoiceStatus.PAID -> MaterialTheme.colorScheme.primary
    }
    Text(text = status.label, color = color, style = MaterialTheme.typography.labelLarge)
}

@PreviewLightDark
@Composable
private fun InvoiceStatusTextPreview() {
    AppTheme { InvoiceStatusText(InvoiceStatus.OVERDUE) }
}
```

`invoices/InvoiceListScreen.kt`. `InvoiceListRoute` knows the ViewModel,
`InvoiceListScreen` does not.

```kotlin
package com.example.app.invoices

import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.ExtendedFloatingActionButton
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.ListItem
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.material3.TopAppBar
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.semantics.contentDescription
import androidx.compose.ui.semantics.semantics
import androidx.compose.ui.tooling.preview.PreviewFontScale
import androidx.compose.ui.tooling.preview.PreviewLightDark
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.example.app.core.formatMoney
import com.example.app.theme.AppTheme
import com.example.app.theme.Spacing
import com.example.app.ui.ConfirmDialog
import kotlinx.datetime.LocalDate
import org.koin.compose.viewmodel.koinViewModel

@Composable
fun InvoiceListRoute(
    onAdd: () -> Unit,
    onEdit: (Long) -> Unit,
    viewModel: InvoiceListViewModel = koinViewModel(),
) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    InvoiceListScreen(
        state = state,
        onAdd = onAdd,
        onEdit = onEdit,
        onMarkPaid = viewModel::markPaid,
    )
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun InvoiceListScreen(
    state: InvoiceListState,
    onAdd: () -> Unit,
    onEdit: (Long) -> Unit,
    onMarkPaid: (Long) -> Unit,
) {
    var confirmingId by rememberSaveable { mutableStateOf<Long?>(null) }

    Scaffold(
        topBar = { TopAppBar(title = { Text("Invoices") }) },
        floatingActionButton = {
            ExtendedFloatingActionButton(onClick = onAdd) { Text("Add invoice") }
        },
    ) { padding ->
        when {
            state.isLoading -> CenteredBox(Modifier.padding(padding)) {
                CircularProgressIndicator(
                    Modifier.semantics {
                        contentDescription =
                            "Loading invoices"
                    },
                )
            }

            state.invoices.isEmpty() -> CenteredBox(Modifier.padding(padding)) {
                Text("No invoices yet")
            }

            else -> LazyColumn(modifier = Modifier.padding(padding).fillMaxSize()) {
                item(key = "owed") {
                    Text(
                        text = "Owed to you: ${formatMoney(state.owedMinor)}",
                        style = MaterialTheme.typography.titleMedium,
                        modifier = Modifier.padding(Spacing.medium),
                    )
                }
                items(state.invoices, key = { it.id }) { invoice ->
                    InvoiceRow(
                        invoice = invoice,
                        onClick = { onEdit(invoice.id) },
                        onMarkPaid = { confirmingId = invoice.id },
                    )
                    HorizontalDivider()
                }
            }
        }
    }

    state.invoices.find { it.id == confirmingId }?.let { invoice ->
        ConfirmDialog(
            title = "Mark as paid?",
            message = "${invoice.customer}, ${formatMoney(invoice.amountMinor)}",
            confirmLabel = "Mark as paid",
            onConfirm = {
                confirmingId = null
                onMarkPaid(invoice.id)
            },
            onDismiss = { confirmingId = null },
        )
    }
}

@Composable
private fun CenteredBox(modifier: Modifier = Modifier, content: @Composable () -> Unit) {
    Box(modifier = modifier.fillMaxSize(), contentAlignment = Alignment.Center) { content() }
}

@Composable
private fun InvoiceRow(invoice: Invoice, onClick: () -> Unit, onMarkPaid: () -> Unit) {
    ListItem(
        modifier = Modifier.clickable(enabled = invoice.canEdit, onClick = onClick),
        headlineContent = { Text(invoice.customer) },
        supportingContent = {
            Column {
                Text("${formatMoney(invoice.amountMinor)}, due ${invoice.dueDate}")
                InvoiceStatusText(invoice.status)
            }
        },
        trailingContent = {
            if (invoice.canMarkPaid) {
                TextButton(
                    onClick = onMarkPaid,
                    modifier = Modifier.semantics {
                        contentDescription =
                            "Mark ${invoice.customer} as paid"
                    },
                ) { Text("Paid") }
            }
        },
    )
}

@PreviewLightDark
@PreviewFontScale
@Composable
private fun InvoiceListScreenPreview() {
    AppTheme {
        InvoiceListScreen(
            state = InvoiceListState(
                isLoading = false,
                invoices = listOf(
                    Invoice(
                        1,
                        "Asha Traders",
                        1_23_456_50,
                        LocalDate(2027, 1, 31),
                        InvoiceStatus.OVERDUE,
                    ),
                    Invoice(
                        2,
                        "Blue Door Cafe",
                        4_500_00,
                        LocalDate(2027, 2, 28),
                        InvoiceStatus.UNPAID,
                    ),
                ),
                owedMinor = 1_27_956_50,
            ),
            onAdd = {},
            onEdit = {},
            onMarkPaid = {},
        )
    }
}

@PreviewLightDark
@Composable
private fun InvoiceListScreenEmptyPreview() {
    AppTheme {
        InvoiceListScreen(InvoiceListState(isLoading = false), onAdd = {
        }, onEdit = {}, onMarkPaid = {})
    }
}
```

The dialog keeps the invoice's id, not the invoice, so it shows the current
data and closes by itself if the invoice is gone. Every row has a "Paid"
button, so each one carries a name with the customer in it.

`invoices/InvoiceFormScreen.kt`.

```kotlin
package com.example.app.invoices

import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.imePadding
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.material3.TopAppBar
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.rememberUpdatedState
import androidx.compose.ui.Modifier
import androidx.compose.ui.semantics.contentDescription
import androidx.compose.ui.semantics.semantics
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.tooling.preview.PreviewFontScale
import androidx.compose.ui.tooling.preview.PreviewLightDark
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.example.app.theme.AppTheme
import com.example.app.theme.Spacing
import org.koin.compose.viewmodel.koinViewModel
import org.koin.core.parameter.parametersOf

@Composable
fun InvoiceFormRoute(
    key: InvoiceFormKey,
    onDone: () -> Unit,
    viewModel: InvoiceFormViewModel = koinViewModel { parametersOf(key) },
) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    val currentOnDone by rememberUpdatedState(onDone)
    LaunchedEffect(state.isDone) { if (state.isDone) currentOnDone() }
    InvoiceFormScreen(
        state = state,
        onChange = viewModel::change,
        onSave = viewModel::save,
        onCancel = onDone,
    )
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun InvoiceFormScreen(
    state: InvoiceFormState,
    onChange: (InvoiceFormInput) -> Unit,
    onSave: () -> Unit,
    onCancel: () -> Unit,
) {
    Scaffold(
        topBar = {
            TopAppBar(title = { Text(if (state.isNew) "New invoice" else "Edit invoice") })
        },
    ) { padding ->
        Column(
            modifier = Modifier
                .padding(padding)
                .imePadding()
                .verticalScroll(rememberScrollState())
                .padding(Spacing.medium),
            verticalArrangement = Arrangement.spacedBy(Spacing.medium),
        ) {
            if (state.isLoading) {
                CircularProgressIndicator(
                    Modifier.semantics {
                        contentDescription =
                            "Loading invoice"
                    },
                )
                return@Column
            }
            FormField(
                label = "Customer",
                value = state.input.customer,
                problem = state.problems.message(
                    InvoiceProblem.CUSTOMER_MISSING,
                    InvoiceProblem.CUSTOMER_TOO_LONG,
                ),
                onChange = { onChange(state.input.copy(customer = it)) },
            )
            FormField(
                label = "Amount",
                value = state.input.amount,
                problem = state.problems.message(
                    InvoiceProblem.AMOUNT_INVALID,
                    InvoiceProblem.AMOUNT_TOO_LARGE,
                ),
                keyboardType = KeyboardType.Decimal,
                onChange = { onChange(state.input.copy(amount = it)) },
            )
            FormField(
                label = "Due date (YYYY-MM-DD)",
                value = state.input.dueDate,
                problem = state.problems.message(InvoiceProblem.DUE_DATE_MISSING),
                onChange = { onChange(state.input.copy(dueDate = it)) },
            )
            if (state.isRefused) {
                Text(
                    "This invoice can no longer be changed.",
                    color = MaterialTheme.colorScheme.error,
                )
            }
            Button(
                onClick = onSave,
                enabled = !state.isSaving,
                modifier = Modifier.fillMaxWidth(),
            ) {
                Text("Save")
            }
            TextButton(onClick = onCancel, modifier = Modifier.fillMaxWidth()) { Text("Cancel") }
        }
    }
}

@Composable
private fun FormField(
    label: String,
    value: String,
    problem: String?,
    onChange: (String) -> Unit,
    keyboardType: KeyboardType = KeyboardType.Text,
) {
    OutlinedTextField(
        value = value,
        onValueChange = onChange,
        label = { Text(label) },
        isError = problem != null,
        supportingText = problem?.let { { Text(it) } },
        keyboardOptions = KeyboardOptions(keyboardType = keyboardType),
        singleLine = true,
        modifier = Modifier.fillMaxWidth(),
    )
}

private fun Set<InvoiceProblem>.message(vararg fieldProblems: InvoiceProblem): String? =
    fieldProblems.firstOrNull { it in this }?.message

@PreviewLightDark
@PreviewFontScale
@Composable
private fun InvoiceFormScreenPreview() {
    AppTheme {
        InvoiceFormScreen(
            state = InvoiceFormState(
                isNew = true,
                isLoading = false,
                input = InvoiceFormInput(customer = "Asha Traders"),
                problems = setOf(InvoiceProblem.AMOUNT_INVALID),
            ),
            onChange = {},
            onSave = {},
            onCancel = {},
        )
    }
}
```

The date is a plain text field to keep the example short. A real form uses
Material's date picker, and still keeps the result in `InvoiceFormInput`.
