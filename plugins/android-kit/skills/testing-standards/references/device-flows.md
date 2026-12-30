# Device flows

Detail for rule 13 in `SKILL.md`. These run on a phone or an emulator, take
minutes, and install the debug app.

## Worth a device test

| Behaviour                                           | Why the PC cannot prove it                      |
| --------------------------------------------------- | ----------------------------------------------- |
| The database closed and opened again                | the real file, and the SQLite built for Android |
| The app starts and shows its first screen           | the manifest, Koin and the theme together       |
| One main flow per feature: add, see it, still there | the real database behind the real screens       |
| A permission or the phone's lock                    | the system's own dialog                         |

## Not worth one

| Behaviour                   | Where it goes                  |
| --------------------------- | ------------------------------ |
| A rule, a message, a format | `commonTest`                   |
| A query, a rollback         | `jvmTest`                      |
| A migration                 | `jvmTest`, once per version    |
| Each state of a screen      | the screen test                |
| A second flow in a feature  | its screen and ViewModel tests |

## When to run them

| The change touched                                                      | Run                                  |
| ----------------------------------------------------------------------- | ------------------------------------ |
| an entity, a migration, the database class or its builder               | `:shared:connectedAndroidDeviceTest` |
| what a user does: a screen, a form, navigation, the start, the manifest | `:app:connectedDebugAndroidTest`     |
| anything, before a release                                              | both                                 |

While a feature is built in phases, they run once, at the end. Skip them only
when nothing in the table changed, and say so in one line.

No device means "not run, no device". It is never a pass, and never a reason
to delete or weaken the test.

## Writing one

- Wait for text to appear, `waitUntilExactlyOneExists(hasText(...))`. Never a
  fixed time.
- Use a name nobody used before, `"Customer ${System.nanoTime()}"`. The debug
  app keeps its data between runs.
- Prove that something was stored by recreating the screen or opening the
  database again, not by looking at the same screen.
- Dates far in the future or the past, so the result does not change with the
  day it runs.
- camelCase names.
