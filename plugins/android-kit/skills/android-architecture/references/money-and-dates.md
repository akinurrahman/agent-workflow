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

Count from the start date, never from the previous entry:

```kotlin
fun monthlyOccurrence(start: LocalDate, index: Int): LocalDate = start.plus(index, DateTimeUnit.MONTH)
```

A rule that starts on 31 January is due on 28 February and then on 31 March.
Adding a month to 28 February gives 28 March, and the rule never finds the
31st again.

A 28-day repeat is not a monthly one. It is
`start.plus(index * 28, DateTimeUnit.DAY)`, and drifts through the month on
purpose. Ask which of the two is meant when a request says "every 4 weeks" or
"every month".
