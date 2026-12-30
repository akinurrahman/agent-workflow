# Example: background work

Build step 6. The work itself is `catchUpOverdue()` in
`example-repository.md`. This is only what calls it.

`invoices/OverdueWorker.kt`. `KEEP` leaves an already scheduled check alone,
so its daily rhythm does not start over each time the app opens.

```kotlin
package com.example.app.invoices

import android.content.Context
import androidx.work.CoroutineWorker
import androidx.work.ExistingPeriodicWorkPolicy
import androidx.work.PeriodicWorkRequestBuilder
import androidx.work.WorkManager
import androidx.work.WorkerParameters
import java.util.concurrent.TimeUnit
import org.koin.core.component.KoinComponent
import org.koin.core.component.inject

private const val OVERDUE_CHECK = "overdue-check"

class OverdueWorker(context: Context, params: WorkerParameters) :
    CoroutineWorker(context, params),
    KoinComponent {
    private val repository: InvoiceRepository by inject()

    override suspend fun doWork(): Result {
        repository.catchUpOverdue()
        return Result.success()
    }
}

fun scheduleOverdueCheck(context: Context) {
    WorkManager.getInstance(context).enqueueUniquePeriodicWork(
        OVERDUE_CHECK,
        ExistingPeriodicWorkPolicy.KEEP,
        PeriodicWorkRequestBuilder<OverdueWorker>(1, TimeUnit.DAYS).build(),
    )
}
```

The second caller is `MainActivity` in `example-wiring.md`, inside
`repeatOnLifecycle(Lifecycle.State.STARTED)`. It runs each time the app comes
to the front, and is the one that can be relied on. The repeating expenses in
`example-repeating.md` have only that caller: nobody sees an expense before the
app is open, so a worker would add nothing.

The rules behind this are in `background-work.md`.
