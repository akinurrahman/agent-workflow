# Test data, naming and assertions

Detail for rules 14 to 17 in `SKILL.md`.

## Test data

| Rule                                                          | Why                                             |
| ------------------------------------------------------------- | ----------------------------------------------- |
| One small function per record, with defaults                  | a test states only what matters to it           |
| A new in-memory database per test, closed after               | no test sees another's rows                     |
| Unique names on a device                                      | the debug app keeps its data between runs       |
| Fixed dates, and `Today` passed in                            | the same result on every day of the year        |
| A list order test uses rows that cannot tie                   | rows with one due date can come in either order |
| Built through the repository when it can be                   | the row is one the app could really have        |
| Made-up people and amounts, never copied from someone's phone | tests are pushed, and records are private       |

Setting the date is one line in the test, before the call it matters to. A
test that needs a day to pass changes the date, it never waits.

## Naming

| Kind        | Pattern                           | Example                                                            |
| ----------- | --------------------------------- | ------------------------------------------------------------------ |
| Class       | the class under test, plus `Test` | `RoomInvoiceRepositoryTest`                                        |
| Success     | what happens, present tense       | `saves an invoice and trims the customer`                          |
| Limit       | both sides in the name            | `marks an invoice overdue the day after it is due, not on the day` |
| Refusal     | add what did not happen           | `refuses to edit a paid invoice, changing nothing`                 |
| Rollback    | what is undone, and by what       | `saves no invoice when the expense cannot be marked billed`        |
| Migration   | the versions and what is kept     | `1 to 2 keeps every invoice`                                       |
| On a device | the same words in camelCase       | `keepsAnInvoiceAfterTheDatabaseIsClosedAndOpenedAgain`             |

## How exact an assertion is

| Assert                          | Use                                                   |
| ------------------------------- | ----------------------------------------------------- |
| A stored record, once per kind  | the whole object, `assertEquals(Invoice(...), found)` |
| A refusal                       | the exact result with all its problems                |
| A list                          | the values in order, when order matters               |
| A later test of the same record | only the field this test is about                     |
| An exception                    | only where a write is broken on purpose               |

## What not to test

| Not this                                    | Instead                                      |
| ------------------------------------------- | -------------------------------------------- |
| Room storing a row, Compose drawing text    | your query, your state                       |
| A private function                          | the public one that uses it                  |
| A fake returning what it was given          | the code that reads the value                |
| A mapper on its own                         | the repository test that reads a full record |
| A preview                                   | nothing, it is looked at                     |
| A label or a message with no rule behind it | one check that it reaches the screen         |

## Flaky tests

| Cause                              | Fix                                                   |
| ---------------------------------- | ----------------------------------------------------- |
| The real clock or time zone        | pass `Today`                                          |
| `viewModelScope` with no test main | `Dispatchers.setMain` before, `resetMain` after       |
| Koin still running from a test     | `stopKoin()` after each test that starts it           |
| A fixed wait                       | wait for the text or the state                        |
| Rows left on a device              | a unique name, and looking only for that one          |
| Rows that tie in a sort            | different dates, or a second sort column in the query |
