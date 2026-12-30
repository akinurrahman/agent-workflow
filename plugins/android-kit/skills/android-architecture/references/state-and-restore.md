# State and restore

Detail for rules 5, 12 and 13 in `SKILL.md`.

## What survives what

A browser tab keeps its state until it is closed. An Android screen does not.
It is rebuilt on rotation, and Android may end the whole process while the
app is in the background, then bring the user back to the same screen as if
nothing happened.

| Kept in                | Survives rotation | Survives Android ending the process | Use for                                           |
| ---------------------- | ----------------- | ----------------------------------- | ------------------------------------------------- |
| `remember`             | no                | no                                  | what may be lost: an animation, a focus request   |
| `rememberSaveable`     | yes               | yes                                 | small UI state: an open dialog's id, a chosen tab |
| ViewModel field        | yes               | no                                  | loaded data, a save in progress                   |
| `SavedStateHandle`     | yes               | yes                                 | what the user typed                               |
| `rememberNavBackStack` | yes               | yes                                 | where the user is                                 |
| Room, DataStore        | yes               | yes                                 | records, settings                                 |

Saved state is for the system closing the app. When the user swipes the app
away, saved state is gone and only Room and DataStore remain. That is
expected: they closed it.

Saved state is small and written on the main thread. Ids and typed text only,
never a list and never a whole record.

## A form

The form in `example-viewmodel.md` holds its input in one `@Serializable`
class and writes it on every change:

```kotlin
private var savedInput: InvoiceFormInput? by savedStateHandle.saved { null }
```

`null` means the user has typed nothing yet, so an edit form loads the stored
invoice. Anything else is what they typed, and it wins over the stored
invoice when the screen comes back.

The input is text, as typed. `"12."` is a half-typed amount, not an error, and
it must come back as `"12."`. Parsing happens on save.

## Checking it

- A test with `viewModelScenario` calls `recreate()`, which saves the state,
  throws the ViewModel away and builds a new one (`example-tests.md`).
- By hand: turn on "Don't keep activities" in the phone's developer options,
  fill half a form, go to the home screen and come back.

## One state

Build the state from repository flows with `combine` and
`stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)`.
The five seconds keep the query running through a rotation and stop it when
the user leaves. A form has no flow to follow, so it holds a
`MutableStateFlow` and updates it with `copy`.
