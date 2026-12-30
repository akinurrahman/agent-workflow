---
name: android-architecture
description: Architecture spec for an Android app in Kotlin with Jetpack Compose, split into :shared (a Kotlin Multiplatform library with models, business rules, the Room 3 database, DAOs and repositories) and :app (Compose screens, ViewModels, Navigation 3, theme, WorkManager) - one folder per feature, imports that point one way from screen to ViewModel to repository to DAO, mappers, one UI state per ViewModel, enum labels, the confirm dialog, money as Long paise, transactions, surviving rotation and process death, background work that catches up and never adds an entry twice, Room migrations that never lose data, speed, permissions, privacy, accessibility, previews, and the rules for when an abstraction earns a file. Use this skill whenever creating a feature or a screen, adding an entity, a column, a DAO query, a repository method, a ViewModel, a form, a navigation key, a worker, a permission, a setting or a Gradle dependency, or changing the theme or the database. Consult it even when the request sounds routine ("add a status field", "make an edit screen", "remind me every month") - the conventions here are project-specific and cannot be inferred from surrounding files.
---

# Android architecture

The architecture of an Android app in Kotlin, with Jetpack
Compose with Material 3, coroutines and Flow, Room 3 on SQLite, DataStore for
settings, Koin, kotlinx-datetime, Navigation 3 and WorkManager. Two Gradle
modules, `:shared` and `:app`. There is no server.

`<pkg>` below means the app's package folder, e.g. `com/example/app`.

The rules below and the files in `references/` are the whole spec. The worked
example starts at `references/example-overview.md`.

This skill is the shape of the code. It does not cover:

- What to test and which cases are required. That is
  `android-kit:testing-standards`.
- Commits, and the gate before reporting done:
  `android-kit:git-conventions`, `android-kit:verify`.
- Library versions. They live in the app's `gradle/libs.versions.toml` and
  nowhere else.

## How to use this skill

1. Read the rules below. They are short and every one of them is
   load-bearing.
2. Open the `references/example-*.md` files matching what you are building.
   Adding a query? Read `references/example-database.md`. Building a whole
   feature? Read all of them, starting with `references/example-overview.md`.
3. Build only what the request asks for, following the build order at the
   end.
4. Run the architecture checks, right after the rules, before reporting
   complete.

### Which reference to read

Each file holds the detail for one area. Read it before you start there.

| File                                    | Read it when                                                                         |
| --------------------------------------- | ------------------------------------------------------------------------------------ |
| `references/example-overview.md`        | you build a whole feature. Folder tree, build order, what was deliberately not built |
| `references/example-shared.md`          | build step 1: the enum, the models, the rules, money and dates                       |
| `references/example-database.md`        | build step 2: entities, the DAO, the database class and its migration                |
| `references/example-repository.md`      | build step 3: the mapper, the repository and its transactions                        |
| `references/example-viewmodel.md`       | build step 4: the list and form ViewModels                                           |
| `references/example-screens.md`         | build step 5: the list and form screens, the confirm dialog, previews                |
| `references/example-background.md`      | build step 6: the worker and the catch-up when the app opens                         |
| `references/example-repeating.md`       | you add entries that repeat, or one action that touches two features                 |
| `references/example-wiring.md`          | build step 7: Koin modules, navigation, the application, activity and manifest       |
| `references/example-tests.md`           | you write a test: where each kind sits and how it is wired                           |
| `references/gradle-setup.md`            | you set up a module, add a dependency, or touch a build file                         |
| `references/state-and-restore.md`       | you add state that must survive rotation or Android closing the app                  |
| `references/background-work.md`         | you add a job, a reminder, or anything due on a date                                 |
| `references/database-safety.md`         | you change an entity, an index, a converter, or the database builder                 |
| `references/money-and-dates.md`         | you store, add up, split, show or parse an amount or a date                          |
| `references/theme-and-dialogs.md`       | you need a color, a text style, a gap, or a dialog                                   |
| `references/performance.md`             | you build a list, add a total, or prepare a release                                  |
| `references/permissions-and-privacy.md` | you ask for a permission, write a log line, or lock the app                          |
| `references/accessibility.md`           | you add anything a user can tap or read                                              |

**If something you need is not covered here**, copy the nearest existing
feature in the repo rather than inventing new structure, and say in your
summary which one you copied and why. When the code and this skill disagree,
follow the skill for new code, flag the mismatch, and do not fix the old code
unless asked.

### Google's own skills

Google publishes skills at `github.com/android/skills`. Where one covers a
topic, this skill names it instead of repeating it. When it is not installed,
say so, and use the page on `developer.android.com` instead.

| Skill                                 | Covers                                                     |
| ------------------------------------- | ---------------------------------------------------------- |
| `jetpack-compose-performance`         | finding and fixing slow or janky screens                   |
| `r8-analyzer`                         | keep rules, and why the release build is large             |
| `navigation-3`                        | deep links, several back stacks, two-pane layouts, results |
| `edge-to-edge`                        | content hidden behind the system bars or the keyboard      |
| `android-permissions-security`        | the permission flow and exported components                |
| `glance-canonical-layouts`            | home screen widget layouts                                 |
| `glance-appwidget-updates-and-memory` | refreshing a widget, and its memory limits                 |

When a Google skill and this one disagree, this one wins for this project.

Never write an API, a plugin id or a Gradle task from memory. Check it on
`developer.android.com` or `kotlinlang.org`: these libraries change names
between major versions. If you cannot confirm it, say so.

## Output style and scope

No em dashes anywhere you write: code comments, UI text, commit messages, or
the summary you report back. Use a hyphen, a comma, or rewrite the sentence.
Code follows ktlint through Spotless (`./gradlew spotlessApply`).

Build what was asked and stop. Do not refactor neighbouring code, do not
rename things you were not asked about, do not create files for work that has
not been requested yet. If you spot something worth changing outside the
request, mention it in your summary instead of doing it.

A request to add one field touches the entity, its migration, exported schema
and migration test, the model, the mapper, the repository method that writes
it, and the screen that shows it. Nothing else.

## Two kinds of rule

**Structural. Always, from the first line of code.** Skipping one produces a
bug, not just an untidy file: the numbered rules below.

**Earn it. Needs a trigger before it exists.** Build the simple form first.

| Thing                                             | Trigger                                                                |
| ------------------------------------------------- | ---------------------------------------------------------------------- |
| A composable in its own file                      | it has a second caller, or the screen file passes ~300 lines           |
| A shared component in `:app`'s `ui/`              | a second feature needs it. Not the first                               |
| Paging 3                                          | the list can pass a few hundred rows                                   |
| A use case class between ViewModel and repository | two ViewModels put together the same reads. Never for writes (rule 10) |
| A transaction                                     | one action makes two writes, or reads and then writes (rule 10)        |
| A DataStore setting                               | the user can change it, and it is not a record                         |
| A third Gradle module                             | build time or a second app needs it. Never one per feature             |
| A string resource for UI text                     | the app gets a second language. Then all of them move at once          |

An abstraction with one caller and no second caller in sight is not an
abstraction. It is indirection. The repository interface is the one standing
exception: its second implementation is the fake that ViewModel tests use.

## The rules that actually matter

**1. One folder per feature. Imports point one way.**
`<pkg>/invoices` exists in both modules: rules and data in `:shared`, screens
and ViewModels in `:app`. Screen, ViewModel, repository, DAO, in that order,
and nothing imports backwards. A feature uses another feature's repository or
model, never its DAO, entity, ViewModel or screen. `core/` holds what has no
feature.

**2. Only repositories touch DAOs.**
The database class, DAOs, entities, mappers and the repository implementation
are `internal` to `:shared`, so `:app` cannot import them: the compiler holds
this rule. `:app` sees models, rules and repository interfaces. Never make
one of them public to get past a compile error. Inside `:shared` it is held
by hand.

**3. Business rules live in `:shared` as plain Kotlin.**
What is valid, what is allowed, what an amount adds up to, what is due: a
function over plain values, tested in milliseconds without a phone. The
repository runs the rule before it writes, so no screen can skip it. A
ViewModel or a screen may call a rule to decide what to show
(`if (invoice.canMarkPaid)`). It never holds one: an `if` on a status, an
amount or a date in `:app` belongs in `:shared`.

A refused write is a normal result, not an exception: `save` returns a
sealed `SaveInvoiceResult`, and `when` makes the caller handle every case.

**4. A Room entity never leaves its repository. A mapper lists the fields.**
`InvoiceEntity.toInvoice()` copies the fields one by one, with named
arguments. The table can then change without the screens knowing. In the
other direction the repository builds the entity field by field from the
draft, and sets the fields a user may not choose, like the status.

**5. A ViewModel exposes one UI state. Screens take state and callbacks.**
One `StateFlow` of one data class per ViewModel, so a screen can never show
half of an old state and half of a new one. Each screen is two composables:

- `InvoiceListRoute` gets the ViewModel, collects its state and passes it
  on. It takes navigation as callbacks (`onEdit`).
- `InvoiceListScreen` takes the state and callbacks, and nothing else. It
  can be previewed and tested without a ViewModel.

Neither imports the back stack, like a React component that takes `onEdit`
and never calls `useNavigate`. "Saved, now close" is a field in the state
(`isDone`), not an event stream that can be missed.

**6. Each enum has its label in one place.**
The label is a property of the enum: `enum class InvoiceStatus(val label:
String)`. No `when` that maps a status to text, anywhere. The color for a
value is the one thing that lives in `:app`, in one composable per enum
(`InvoiceStatusText`), because `:shared` knows nothing about the theme. That
`when` has no `else`, so a new value fails to compile until it has a color.

Room stores an enum by its name. Renaming a value is a data change and needs
a migration. Changing its label is not.

**7. Colors, type and spacing come from the theme only.**
`MaterialTheme.colorScheme`, `MaterialTheme.typography` and the app's
`Spacing`. No `Color(0x...)`, no `.sp`, and no raw `.dp` for a gap outside
`theme/`. Dark mode works because of this. Detail in
`references/theme-and-dialogs.md`.

**8. One shared confirm dialog, a centered alert.**
`ConfirmDialog` in `ui/` is the only way to ask "are you sure". Never a
bottom sheet for a confirmation, and never a second dialog that asks the same
question in another style. It names the record and its confirm button names
the action: "Mark as paid", not "OK".

**9. Money is a `Long` in minor units. One formatter for the whole app.**
An amount is a whole number of paise, in the model, the database and every
sum. Never `Double` or `Float`: they cannot hold most decimal amounts
exactly. The name carries the unit, `amountMinor`. `formatMoney` is the only
code that turns an amount into text, and `parseMoney` the only code that
reads one. Splitting an amount gives the leftover paise to the first parts,
so the parts always add up. Detail in `references/money-and-dates.md`.

**10. Writes that belong together run in one transaction.**
Two writes for one action, or a read that decides a write, run inside
`database.inTransaction`, the one in `core/database` that every repository
shares. Android can close the app between any two lines, and a transaction is
all or nothing. ViewModels never call two repository methods for one action:
add one method that does both.

An action that touches two features is one method too, on the repository of
the feature where it starts. `ExpenseRepository.bill` opens the transaction
and calls `InvoiceRepository.save` inside it. The inner call joins the outer
transaction, so an exception in either undoes both. A refused write is a
result, and undoes nothing: call the one that can refuse first, and write the
rest only when it worked. Two repositories never use each other in both
directions. The code is in `references/example-repeating.md`.

**11. Android is the only app.**
Android is the only app. `jvm()` exists for tests and to keep Android classes
out of `commonMain`. No iOS target yet.

`commonMain` imports nothing from `android.*`, `java.*` or `javax.*`. Code
that needs a `Context` goes in `androidMain`, and is a few lines: today only
the database location. Nothing goes in `jvmMain`. The app and the tests both
use `BundledSQLiteDriver`, so both run the same SQLite.

The compiler holds half of this. An `android.*` import fails in the `jvm()`
build, which `:shared:jvmTest` runs. A `java.*` or `javax.*` import gets
through every build and lint, because both targets run on Java, so it is
checked by hand. This prints nothing when all is well:

```sh
git grep --untracked -nE "javax?\." -- shared/src/commonMain
```

**12. Every screen gets its own ViewModel.**
Without the two decorators below, Navigation 3 keeps ViewModels on the
activity, and every invoice opens with the first invoice's form. `NavDisplay`
always gets both, in this order:

```kotlin
entryDecorators = listOf(
    rememberSaveableStateHolderNavEntryDecorator(),
    rememberViewModelStoreNavEntryDecorator(),
),
```

`koinViewModel()` inside an entry then belongs to that entry, and is cleared
when the entry leaves the back stack. The back stack is
`rememberNavBackStack(...)`, a list of `@Serializable` keys that implement
`NavKey`. A key carries ids, never a whole object. Only `AppNavigation.kt`
changes the back stack.

**13. Assume Android will close the app at any moment.**
Rotation rebuilds the screen and keeps the ViewModel. When the app is in the
background Android may also end the whole process, and then the ViewModel is
gone too. So:

- Records are in the database, the moment they are saved.
- A half-filled form is in `SavedStateHandle`, written on every change.
- What the user sees but could redo (an open dialog, a scroll position) is
  in `rememberSaveable`.
- Plain `remember` only for what may be lost.

Lists never go in saved state: it is small, and the database has them. Every
form has a test that recreates its ViewModel. Detail in
`references/state-and-restore.md`.

**14. Background work can run late, twice, or not at all.**
Four things hold for anything due on a date:

- The job is a repository method, like `catchUpOverdue()`, that does
  everything due up to today. The worker only calls it.
- The app calls the same method each time it opens, because Android may
  never have run the worker.
- Running it twice adds nothing the second time. A unique index on what
  makes the entry unique (this invoice, this due date) holds that, and the
  insert ignores a conflict. A check in code alone does not: two runs can
  pass it together.
- An entry that repeats is added once for each missed date, never once for all
  of them.

Workers are scheduled with `enqueueUniquePeriodicWork`, so opening the app
does not stack copies. Detail in `references/background-work.md`.

**15. The user's data exists only on their phone. Never risk it.**

- Never `fallbackToDestructiveMigration` in any form, and never
  `allowDataLossOnRecovery`. A missing migration must crash a test, not empty
  someone's records.
- Every entity change raises `version`, and lands with its migration, its
  exported schema and its migration test, in one commit.
- The schema files in `shared/schemas` are committed. An older one that
  shows up as changed means the version was not raised: Room overwrites it
  without a word.
- The debug build has its own app id (rule 21), so tests never touch real
  data.

Detail in `references/database-safety.md`.

**16. Fast on a cheap phone, in the release build.**

- State is collected with `collectAsStateWithLifecycle()`, never
  `collectAsState()`, so nothing runs behind a closed screen.
- Every lazy list has a stable `key`, the row's id.
- Totals and counts are SQL (`SUM`, `COUNT`), never a loop over loaded rows.
- R8 is on for release, and the release build is what gets tested for speed.
  A debug build is always slow and proves nothing.

Baseline Profiles, paging and how to measure are in
`references/performance.md`.

**17. Ask for a permission only when the feature needs it.**
At the tap that needs it, never at first launch. The app keeps working when
the user says no: the feature says what is missing, and everything else is
unchanged. Check again every time, because it can be taken back in settings.

**18. No personal data in logs or crash reports.**
No amounts, names, notes or message text, in any log level, exception message
or crash report field. Log ids, counts and what happened:
`"overdue check, changed=3"`. An exception from `:shared` never carries the
record in its message.

**19. Everyone can use every screen.**
Touch targets are at least 48dp. Every icon that does something has a content
description that names the action and the record, and a decorative one has
`null`. Layouts hold at the largest font size: no fixed heights around text,
and screens that can grow scroll. Color is never the only sign of a state.
Detail in `references/accessibility.md`.

**20. Every screen and shared component has a `@Preview`.**
A private function at the end of the file, inside `AppTheme`, with made-up
data: light and dark for each, large font too for screens, and one for each
state that looks different (empty, error). A preview takes state, so a screen
that cannot be previewed is breaking rule 5.

**21. The debug build is a separate app.**
`applicationIdSuffix = ".debug"` and its own name ("Invoices Debug"), so both
sit on one phone and nobody mixes them up. Running device tests can uninstall
the app under test and its data with it. That must never be the real one.

**22. Dependencies come through Koin and constructors.**
A class takes what it needs in its constructor. `sharedModule`,
`sharedAndroidModule` and `appModule` are the only places that build things.
Only what Android itself creates (an activity, a worker) uses `by inject()`.
The current date is a dependency too: take `Today`, never call the clock in a
rule or a repository, or the tests cannot pick the date.

## Architecture checks

Run these before reporting complete. The general gate (format, lint, tests,
build) is `android-kit:verify`.

1. Database, DAOs, entities, mappers and repository implementations are
   `internal`
2. No rule in `:app`: no `if` there on a status, an amount or a date that
   `:shared` should answer
3. No entity in a repository interface; every mapper lists its fields
4. One `StateFlow` per ViewModel; no screen composable takes a ViewModel or
   the back stack
5. No text for an enum value outside the enum
6. No raw color, text size or gap outside `theme/`
7. Every confirmation is `ConfirmDialog`
8. Every amount is a `Long` named `...Minor`; no `Double` or `Float` near
   money; no amount formatted by hand
9. Two writes, or a read that decides a write, share one transaction, also
   when they are in two features
10. `commonMain` imports nothing from `android.*`, `java.*` or `javax.*`, and
    there is no `jvmMain` code. Run the search in rule 11: the compiler does
    not stop `java.*`
11. `NavDisplay` has both decorators, saveable state first
12. Every form keeps its input in `SavedStateHandle`
13. Work due on a date catches up when the app opens, and a unique index stops
    a second entry
14. An entity change has its version, migration, exported schema and
    migration test; no destructive fallback anywhere
15. `collectAsStateWithLifecycle()` everywhere; every lazy list has a `key`;
    totals are SQL
16. Every permission is asked for at the tap that needs it, and refusing it is
    handled
17. No amount, name or message text in a log line or an exception message
18. Every tappable thing is 48dp and named; every new screen was looked at
    with a large font
19. Every new screen and shared component has its previews
20. No version number outside `gradle/libs.versions.toml`
21. No file created that the request did not need

## Import direction

Arrows point at what a file may import:

```
:app      Screen -> ViewModel -> repository interface, models, rules
             |
             +----> ui/, theme/

:shared   repository implementation -> DAO -> entity
             |
             +----> mapper, rules, models
```

- `:shared` never depends on `:app`.
- `core/`, `ui/` and `theme/` import nothing from a feature. The database
  class is the exception: Room needs every entity listed in one place.
- `AppNavigation.kt` and the Koin modules know every feature. Nothing imports
  `AppNavigation.kt` except the activity.

## Comments

Default is zero comments. A comment earns its line when a line looks wrong
and is not, when a value comes from outside the file, or when an order or a
timing matters and the code cannot show it.

- `// Android may never have run the worker, so catch up here too.` earns its
  place. `// load invoices` above `load()` does not.
- No file banners, no section dividers, no commented-out code, no TODO
  placeholders, no KDoc that repeats the signature.

The example puts its reasoning in prose between the code blocks, not inside
them. Generated code follows the code blocks, not the prose.

## Folder contract

```
shared/
├── schemas/                             exported by Room, committed
└── src/
    ├── commonMain/kotlin/<pkg>/
    │   ├── core/                        Money, Schedule, Today, SharedModule
    │   │   └── database/                AppDatabase, converters, inTransaction
    │   └── <feature>/
    │       ├── <Entity>Status.kt        an enum and its labels
    │       ├── <Entity>.kt              the model and its draft
    │       ├── <Entity>Rules.kt         business rules, problems
    │       ├── <Entity>Entity.kt        internal, the table
    │       ├── <Entity>Dao.kt           internal, the SQL
    │       ├── <Entity>Mapper.kt        internal, entity to model
    │       ├── <Entity>Repository.kt    the interface and its results
    │       └── Room<Entity>Repository.kt   internal
    ├── androidMain/kotlin/<pkg>/core/   the database location
    ├── commonTest/                      rules, money, dates
    ├── jvmTest/                         repositories, migrations
    └── androidDeviceTest/               one test that opens the real database

app/src/
├── main/kotlin/<pkg>/
│   ├── MainApplication.kt, MainActivity.kt, AppNavigation.kt, AppModule.kt
│   ├── theme/                           colors, type, Spacing
│   ├── ui/                              shared components
│   └── <feature>/
│       ├── <Entity>Keys.kt              navigation keys
│       ├── <Entity>ListViewModel.kt     state class and ViewModel
│       ├── <Entity>ListScreen.kt        Route, Screen, private parts, previews
│       └── <Work>Worker.kt              only when the feature has a job
├── main/AndroidManifest.xml             the application class, backup, permissions
├── main/res/                            the app's name, the backup rules
├── debug/res/values/strings.xml         the debug app's name
├── test/                                ViewModels and screens, on the PC
└── androidTest/                         a few full flows, on a device
```

Not every feature needs every file. Never create an empty one.

## Naming

- Feature folders are plural, `invoices`. Files and classes are singular and
  start with the entity, `InvoiceListScreen`.
- `<Entity>` is the model, `<Entity>Draft` what a user typed, `<Entity>Entity`
  the table row.
- A repository method says what happens: `observeAll` returns a `Flow`, `find`
  answers once, `markPaid` and `catchUpOverdue` act.
- Screens come in pairs, `InvoiceListRoute` and `InvoiceListScreen`, with
  `InvoiceListState` and `InvoiceListViewModel`.
- Callbacks are `on` plus the act: `onMarkPaid`. ViewModel functions are the
  act: `markPaid`.
- Tables are plural snake_case, columns snake_case with `@ColumnInfo`.
- A `Boolean` reads as a question: `isSaving`, `canEdit`.

## Build order

One feature end to end, then the next. For each, skipping anything the
request does not need:

1. The enum, the model and its draft, and the rules with their tests.
2. The entity, the DAO, the database version and its migration, with the
   migration test.
3. The mapper, the repository interface and its implementation, with their
   tests.
4. The ViewModels and their state classes, with their tests.
5. The screens with their previews and tests.
6. The worker, if anything is due on a date, and the catch-up call.
7. The navigation keys, the Koin modules and `AppNavigation.kt`. Then run the
   app, look at it, and run the architecture checks.
