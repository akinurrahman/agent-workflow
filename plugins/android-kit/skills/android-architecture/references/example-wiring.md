# Example: wiring

Build step 7. The files that know every feature.

`core/SharedModule.kt` in `commonMain`. A Koin module lists how to
build each thing, once, and Koin hands it to whoever asks.

```kotlin
package com.example.app.core

import com.example.app.core.database.AppDatabase
import com.example.app.core.database.buildAppDatabase
import com.example.app.expenses.ExpenseRepository
import com.example.app.expenses.RoomExpenseRepository
import com.example.app.invoices.InvoiceRepository
import com.example.app.invoices.RoomInvoiceRepository
import org.koin.dsl.module

val sharedModule = module {
    single<Today> { systemToday }
    single<AppDatabase> { buildAppDatabase(get()) }
    single<InvoiceRepository> { RoomInvoiceRepository(get(), get()) }
    single<ExpenseRepository> { RoomExpenseRepository(get(), get(), get()) }
}
```

`core/SharedAndroidModule.kt` in `androidMain`. The only code in `:shared`
that needs a `Context`.

```kotlin
package com.example.app.core

import android.content.Context
import androidx.room3.Room
import androidx.room3.RoomDatabase
import com.example.app.core.database.AppDatabase
import org.koin.android.ext.koin.androidContext
import org.koin.dsl.module

val sharedAndroidModule = module {
    single<RoomDatabase.Builder<AppDatabase>> { appDatabaseBuilder(androidContext()) }
}

internal fun appDatabaseBuilder(context: Context): RoomDatabase.Builder<AppDatabase> =
    Room.databaseBuilder<AppDatabase>(
        context = context.applicationContext,
        name = context.getDatabasePath("app.db").absolutePath,
    )
```

`AppModule.kt`. Koin fills `SavedStateHandle` by itself, and the key comes
from the screen.

```kotlin
package com.example.app

import com.example.app.invoices.InvoiceFormKey
import com.example.app.invoices.InvoiceFormViewModel
import com.example.app.invoices.InvoiceListViewModel
import org.koin.core.module.dsl.viewModel
import org.koin.dsl.module

val appModule = module {
    viewModel { InvoiceListViewModel(get()) }
    viewModel { (key: InvoiceFormKey) -> InvoiceFormViewModel(key.id, get(), get()) }
}
```

`invoices/InvoiceKeys.kt`. A key is a route with its params.

```kotlin
package com.example.app.invoices

import androidx.navigation3.runtime.NavKey
import kotlinx.serialization.Serializable

@Serializable
data object InvoiceListKey : NavKey

@Serializable
data class InvoiceFormKey(val id: Long? = null) : NavKey
```

`AppNavigation.kt`. The only file that changes the back stack. The order of
the decorators matters (rule 12).

```kotlin
package com.example.app

import androidx.compose.runtime.Composable
import androidx.lifecycle.viewmodel.navigation3.rememberViewModelStoreNavEntryDecorator
import androidx.navigation3.runtime.entryProvider
import androidx.navigation3.runtime.rememberNavBackStack
import androidx.navigation3.runtime.rememberSaveableStateHolderNavEntryDecorator
import androidx.navigation3.ui.NavDisplay
import com.example.app.invoices.InvoiceFormKey
import com.example.app.invoices.InvoiceFormRoute
import com.example.app.invoices.InvoiceListKey
import com.example.app.invoices.InvoiceListRoute

@Composable
fun AppNavigation() {
    val backStack = rememberNavBackStack(InvoiceListKey)
    val goBack: () -> Unit = { if (backStack.size > 1) backStack.removeLastOrNull() }

    NavDisplay(
        backStack = backStack,
        onBack = goBack,
        entryDecorators = listOf(
            rememberSaveableStateHolderNavEntryDecorator(),
            rememberViewModelStoreNavEntryDecorator(),
        ),
        entryProvider = entryProvider {
            entry<InvoiceListKey> {
                InvoiceListRoute(
                    onAdd = { backStack.add(InvoiceFormKey()) },
                    onEdit = { id -> backStack.add(InvoiceFormKey(id)) },
                )
            }
            entry<InvoiceFormKey> { key ->
                InvoiceFormRoute(key = key, onDone = goBack)
            }
        },
    )
}
```

`MainApplication.kt`. Runs once per process, also when only a worker starts.

```kotlin
package com.example.app

import android.app.Application
import com.example.app.core.sharedAndroidModule
import com.example.app.core.sharedModule
import com.example.app.invoices.scheduleOverdueCheck
import org.koin.android.ext.koin.androidContext
import org.koin.core.context.startKoin

class MainApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@MainApplication)
            modules(sharedModule, sharedAndroidModule, appModule)
        }
        scheduleOverdueCheck(this)
    }
}
```

`MainActivity.kt`.

```kotlin
package com.example.app

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.lifecycleScope
import androidx.lifecycle.repeatOnLifecycle
import com.example.app.expenses.ExpenseRepository
import com.example.app.invoices.InvoiceRepository
import com.example.app.theme.AppTheme
import kotlinx.coroutines.launch
import org.koin.android.ext.android.inject

class MainActivity : ComponentActivity() {
    private val invoices: InvoiceRepository by inject()
    private val expenses: ExpenseRepository by inject()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                invoices.catchUpOverdue()
                expenses.catchUpRepeating()
            }
        }
        setContent { AppTheme { AppNavigation() } }
    }
}
```

`src/main/AndroidManifest.xml`. The list of what Android may start.
`android:name` on `application` is what makes Android run `MainApplication`.
Without it the app builds, then crashes when the first screen asks Koin for
something.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:name=".MainApplication"
        android:allowBackup="false"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@android:style/Theme.Material.Light.NoActionBar">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

`src/main/res/xml/data_extraction_rules.xml`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="root" path="." />
        <exclude domain="file" path="." />
        <exclude domain="database" path="." />
        <exclude domain="sharedpref" path="." />
        <exclude domain="external" path="." />
    </cloud-backup>
    <device-transfer>
        <exclude domain="root" path="." />
        <exclude domain="file" path="." />
        <exclude domain="database" path="." />
        <exclude domain="sharedpref" path="." />
        <exclude domain="external" path="." />
    </device-transfer>
</data-extraction-rules>
```

These backup settings keep the data on this phone only: no copy to the Google
account and none to a new phone. Ask before choosing them, because a lost phone
then means lost records (`database-safety.md`). A real app also sets
`android:icon`.
