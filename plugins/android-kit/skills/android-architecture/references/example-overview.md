# Example: overview

The `invoices` example feature as a whole: its folder tree, what was
deliberately not built, and the build order.

A made-up feature: a list of invoices, each with a customer, an amount, a due
date and a status. The user adds and edits them, marks them paid, and gets one
reminder for each one that goes overdue. The package is `com.example.app`.

A second, smaller feature, `expenses`, is there for two things invoices do not
show: a repeating rule that adds one entry per missed date, and one action that
touches two features. It has no screens.

**Structure and imports are exact. Every block compiled and its tests
passed.** The reasoning sits in prose between the code blocks, not inside
them. Generated code follows the code blocks.

```
shared/src/
├── commonMain/kotlin/com/example/app/
│   ├── core/
│   │   ├── Money.kt
│   │   ├── Schedule.kt
│   │   ├── Today.kt
│   │   ├── SharedModule.kt
│   │   └── database/
│   │       ├── AppDatabase.kt
│   │       └── Transaction.kt
│   ├── expenses/
│   │   ├── ExpenseRuleEntity.kt
│   │   ├── ExpenseEntity.kt
│   │   ├── ExpenseDao.kt
│   │   ├── ExpenseRepository.kt
│   │   └── RoomExpenseRepository.kt
│   └── invoices/
│       ├── InvoiceStatus.kt
│       ├── Invoice.kt
│       ├── InvoiceRules.kt
│       ├── InvoiceEntity.kt
│       ├── InvoiceReminderEntity.kt
│       ├── InvoiceDao.kt
│       ├── InvoiceMapper.kt
│       ├── InvoiceRepository.kt
│       └── RoomInvoiceRepository.kt
└── androidMain/kotlin/com/example/app/core/
    └── SharedAndroidModule.kt

app/src/main/
├── AndroidManifest.xml
└── res/
    ├── values/strings.xml
    └── xml/data_extraction_rules.xml

app/src/main/kotlin/com/example/app/
├── MainApplication.kt
├── MainActivity.kt
├── AppNavigation.kt
├── AppModule.kt
├── theme/Theme.kt
├── ui/ConfirmDialog.kt
└── invoices/
    ├── InvoiceKeys.kt
    ├── InvoiceStatusText.kt
    ├── InvoiceListViewModel.kt
    ├── InvoiceListScreen.kt
    ├── InvoiceFormViewModel.kt
    ├── InvoiceFormScreen.kt
    └── OverdueWorker.kt
```

Each layer has its own file:

- `example-shared.md`: the enum, the models, the rules, money and dates
- `example-database.md`: the entities, the DAO, the database class
- `example-repository.md`: the mapper, the interface, the implementation
- `example-viewmodel.md`: the list and form ViewModels
- `example-screens.md`: the theme, the dialog, the list and form screens
- `example-background.md`: the worker and the catch-up
- `example-repeating.md`: the expenses feature
- `example-wiring.md`: Koin, navigation, the application, the activity and the
  manifest
- `example-tests.md`: one test file of each kind

---

## What was deliberately not built

Each of these is a real pattern with a real trigger. Adding it before the
trigger fires is what makes a codebase hard to read.

| Not built                                | Build it when                                                                                               |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `MarkInvoicePaidUseCase`                 | two ViewModels put together the same reads from two repositories. A class that calls one method is a rename |
| `InvoiceRow.kt`                          | another screen shows the same row, or the list screen passes ~300 lines                                     |
| `InvoiceReminder` model and repository   | a screen shows reminders. Today only the unique index needs the table                                       |
| Expense models, rules and screens        | a user enters expenses. They follow the invoice files one for one                                           |
| An invoice detail screen                 | there is something to show that the form does not already show                                              |
| Paging                                   | the list can pass a few hundred rows                                                                        |
| `AppTextField` in `ui/`                  | a second feature needs the same field                                                                       |
| An interface for the DAO or the database | never. Tests use the real database in memory                                                                |
| A base ViewModel                         | never. The few lines it would save are the ones worth reading                                               |

## Build order

One feature end to end, then the next. Status, models, rules and their tests.
Entity, DAO, database version and migration. Mapper, repository and its tests.
ViewModels, screens, worker, wiring. Then run the app and look at it.

Not layer by layer across features. Writing every entity first means finding
out that one is wrong after three migrations already build on it.
