# Example: ViewModels

Build step 4. A ViewModel is close to a custom hook that holds a page's state:
it calls the repository and exposes one object to render.

`invoices/InvoiceListViewModel.kt`. Two flows become one state. The
ViewModel never reloads the list after a write: Room sends the new rows.

```kotlin
package com.example.app.invoices

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch

data class InvoiceListState(
    val isLoading: Boolean = true,
    val invoices: List<Invoice> = emptyList(),
    val owedMinor: Long = 0,
)

class InvoiceListViewModel(private val repository: InvoiceRepository) : ViewModel() {
    val state: StateFlow<InvoiceListState> =
        combine(repository.observeAll(), repository.observeOwedMinor()) { invoices, owedMinor ->
            InvoiceListState(isLoading = false, invoices = invoices, owedMinor = owedMinor)
        }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), InvoiceListState())

    fun markPaid(id: Long) {
        viewModelScope.launch { repository.markPaid(id) }
    }
}
```

`invoices/InvoiceFormViewModel.kt`. One ViewModel for add and edit.

```kotlin
package com.example.app.invoices

import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.serialization.saved
import androidx.lifecycle.viewModelScope
import com.example.app.core.formatMoneyInput
import com.example.app.core.parseMoney
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import kotlinx.datetime.LocalDate
import kotlinx.serialization.Serializable

@Serializable
data class InvoiceFormInput(
    val customer: String = "",
    val amount: String = "",
    val dueDate: String = "",
)

data class InvoiceFormState(
    val isNew: Boolean,
    val isLoading: Boolean,
    val input: InvoiceFormInput = InvoiceFormInput(),
    val problems: Set<InvoiceProblem> = emptySet(),
    val isSaving: Boolean = false,
    val isRefused: Boolean = false,
    val isDone: Boolean = false,
)

class InvoiceFormViewModel(
    private val id: Long?,
    savedStateHandle: SavedStateHandle,
    private val repository: InvoiceRepository,
) : ViewModel() {
    private var savedInput: InvoiceFormInput? by savedStateHandle.saved { null }

    private val mutableState = MutableStateFlow(
        InvoiceFormState(
            isNew = id == null,
            isLoading = id != null && savedInput == null,
            input = savedInput ?: InvoiceFormInput(),
        ),
    )
    val state: StateFlow<InvoiceFormState> = mutableState.asStateFlow()

    init {
        if (id != null && savedInput == null) load(id)
    }

    fun change(input: InvoiceFormInput) {
        savedInput = input
        mutableState.update { it.copy(input = input, problems = emptySet(), isRefused = false) }
    }

    fun save() {
        if (state.value.isSaving) return
        mutableState.update { it.copy(isSaving = true) }
        viewModelScope.launch {
            val result = repository.save(id, state.value.input.toDraft())
            mutableState.update {
                when (result) {
                    is SaveInvoiceResult.Saved -> it.copy(isSaving = false, isDone = true)

                    is SaveInvoiceResult.Invalid -> it.copy(
                        isSaving = false,
                        problems = result.problems,
                    )

                    SaveInvoiceResult.Refused -> it.copy(isSaving = false, isRefused = true)
                }
            }
        }
    }

    private fun load(id: Long) {
        viewModelScope.launch {
            val invoice = repository.find(id)
            mutableState.update {
                if (invoice == null) {
                    it.copy(isLoading = false, isRefused = true)
                } else {
                    it.copy(isLoading = false, input = invoice.toInput())
                }
            }
        }
    }
}

private fun InvoiceFormInput.toDraft() = InvoiceDraft(
    customer = customer,
    amountMinor = parseMoney(amount),
    dueDate = LocalDate.Formats.ISO.parseOrNull(dueDate),
)

private fun Invoice.toInput() = InvoiceFormInput(
    customer = customer,
    amount = formatMoneyInput(amountMinor),
    dueDate = dueDate.toString(),
)
```

- `savedInput` is written on every change, so a half-filled form comes back
  after Android closes the app. `null` means nothing was typed, and only then
  is the stored invoice loaded.
- `isSaving` is set before the coroutine starts, so a double tap saves once.
- `when` on the sealed result has no `else`. A new outcome does not compile
  until the form handles it.
