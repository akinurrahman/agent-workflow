# Money and dates

Detail for rules 9 and 22 in `SKILL.md`. The code is in `example-shared.md`.

## Money

| Do                             | With                                                |
| ------------------------------ | --------------------------------------------------- |
| store and pass an amount       | `Long` paise, named `amountMinor`                   |
| show it                        | `formatMoney(minor)`                                |
| put it in a text field to edit | `formatMoneyInput(minor)`                           |
| read what was typed            | `parseMoney(text)`, `null` when it is not an amount |
| split it                       | `splitEvenly(totalMinor, parts)`                    |
| add up rows                    | `SUM(amount_minor)` in the DAO                      |

- `0.1 + 0.2` is not `0.3` in a `Double`, the same as in JavaScript. A `Long`
  has no such gap.
- Splitting 100 paise three ways is 34, 33, 33. The leftover paise go to the
  first parts, one each. Rounding each part on its own loses or invents a
  paisa.
- A percentage is `minor * percent / 100`. Multiply first, and say in the
  rule which way it rounds.
- Every amount has a maximum in its rules file. It keeps sums far away from
  the largest `Long`, and catches a slipped finger.
- `SUM` over no rows is `NULL`. Write `COALESCE(SUM(amount_minor), 0)`.

## Dates

A due date is a `LocalDate`: a day on a calendar, with no time and no zone.
Something that happened at a moment is an `Instant`. Never keep a due date as
an `Instant`, or it moves a day when the user travels.

The database stores a `LocalDate` as text, `2027-01-31`, which sorts in date
order and can be read in a schema test.

`Today` gives the current date in the phone's time zone. Rules take a date
as an argument, and repositories take `Today` in the constructor.

## Repeating dates

`core/Schedule.kt` answers one question: from the start date, the last date
already added and today, which dates are still due, oldest first.

```kotlin
package com.example.app.core

import kotlinx.datetime.DateTimeUnit
import kotlinx.datetime.LocalDate
import kotlinx.datetime.plus

fun monthlyDueBy(start: LocalDate, lastAdded: LocalDate?, today: LocalDate): List<LocalDate> =
    dueBy(lastAdded, today) { index -> start.plus(index, DateTimeUnit.MONTH) }

fun everyDaysDueBy(
    start: LocalDate,
    days: Int,
    lastAdded: LocalDate?,
    today: LocalDate,
): List<LocalDate> {
    require(days > 0)
    return dueBy(lastAdded, today) { index -> start.plus(index * days, DateTimeUnit.DAY) }
}

private fun dueBy(
    lastAdded: LocalDate?,
    today: LocalDate,
    occurrence: (Int) -> LocalDate,
): List<LocalDate> = generateSequence(0) { it + 1 }
    .map(occurrence)
    .takeWhile { it <= today }
    .filter { lastAdded == null || it > lastAdded }
    .toList()
```

- The start date is the first due date. `lastAdded` is `null` until something
  was added.
- Nothing due gives an empty list, and so does asking again with the last date
  it gave.
- Each date is counted from the start date, never from the previous one.

A rule that starts on 31 January is due on 28 February and then on 31 March.
Adding a month to 28 February gives 28 March, and the rule never finds the
31st again.

A 28-day repeat is not a monthly one. `everyDaysDueBy` with 28 drifts through
the month on purpose. Ask which of the two is meant when a request says "every 4 weeks" or
"every month".
