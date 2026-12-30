# Performance

Detail for rule 16 in `SKILL.md`. For a screen that is already slow, use
Google's `jetpack-compose-performance` skill. For keep rules and app size,
use `r8-analyzer`.

## Lists

- `items(invoices, key = { it.id })`. Without a key, adding a row at the top
  rebuilds every row and moves the user's place.
- The row takes the model and callbacks, never the whole screen state.
- Formatting an amount in a row is fine. Sorting, filtering or adding up in a
  composable is not: do it in SQL, or in the ViewModel's `combine`.
- `LazyColumn` for anything that can grow. Never a `Column` with a loop
  inside a scroll.

A list that can pass a few hundred rows earns Paging 3: the DAO returns a
`PagingSource` through Room's paging artifact, which needs its own return type
converter (`PagingSourceDaoReturnTypeConverter`), and the screen loads a page
at a time. The worked example does not use it, so read Room's page first.

## Queries

- An index for every column a frequent query filters or sorts by, declared on
  the entity. It is a schema change, so it needs a migration.
- Never one query per row. Join, or load by a list of ids.

## The release build

R8 removes unused code and shortens the rest, like a production bundle. It is
on for release only, so a release can break where debug worked. Build it
whenever a dependency, a keep rule or a build file changes, and open it on a
phone before every release.

Compare speed only on the release build, on the cheapest phone the app is
meant for. An emulator borrows the PC's processor and says nothing about it.

## Baseline Profiles

A Baseline Profile is a list of the code used at startup and on the main
screens. Android compiles that code when the app is installed, so the first
launch is not the slow one. Add one before the first public release: the
Baseline Profile module template in Android Studio, one journey per main
screen, generated with `./gradlew :app:generateBaselineProfile` on a device.
Regenerate it when the main screens change.
