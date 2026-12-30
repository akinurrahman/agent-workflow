# Rules, money and dates

Detail for rules 1, 2, 4 and 5 in `SKILL.md`. Plain Kotlin tests in
`shared/src/commonTest`.

## Rules

| The rule has      | Cases                                                         |
| ----------------- | ------------------------------------------------------------- |
| A required field  | empty, and only spaces                                        |
| A length limit    | at the limit passes, one more fails                           |
| A number limit    | the largest that passes, one more fails                       |
| Several problems  | an empty draft returns all of them at once                    |
| An allowed action | every status: the ones that allow it and the ones that do not |
| Trimming          | spaces around the text do not count, and are not stored       |

Assert the whole set of problems, `assertEquals(setOf(...), draft.problems())`.
A check for one of them passes when three others are wrong.

## Money

| Case                                     | Assert                                                       |
| ---------------------------------------- | ------------------------------------------------------------ |
| Zero                                     | how it is shown, and whether the rule allows it              |
| One paisa                                | shown as 0.01, stored as 1                                   |
| Below one rupee, negative                | the sign is not lost                                         |
| Very large                               | the maximum in the rules file, in the text and in the sum    |
| Typed text                               | with commas, one decimal, no decimal; three decimals refused |
| Text to amount and back                  | the same amount                                              |
| An uneven split                          | the parts, and that they add up                              |
| A split of less than the number of parts | 1 paisa in 3 parts is 1, 0, 0                                |
| A percentage                             | which way it rounds, and that the parts still add up         |
| A sum of no rows                         | zero, not an error                                           |

The sum of a split is one loop over several totals, so an odd one cannot slip
through:

```kotlin
for (total in listOf(0L, 1L, -100L, 100L, Long.MAX_VALUE)) {
    assertEquals(total, splitEvenly(total, 7).sum())
}
```

Write amounts in tests the way they read, `1_234_50` for 1,234.50.

## Dates

| Case                        | Assert                                                |
| --------------------------- | ----------------------------------------------------- |
| The day itself and the next | due today is not overdue, overdue tomorrow            |
| Monthly from the 31st       | the last day of a short month, then the 31st again    |
| February, leap and not      | the 28th or the 29th                                  |
| Three months missed         | three dates, in order                                 |
| Every 28 days               | two or three dates in a row, across a month's end     |
| The first date              | due on the start date, not the day before             |
| Nothing due                 | an empty list the day before the next date            |
| Twice on one day            | the second call, given the last date, returns nothing |
| Across a new year           | December to January                                   |

Write the expected dates out by hand. A test that works them out with the same
arithmetic as the code repeats the bug.
