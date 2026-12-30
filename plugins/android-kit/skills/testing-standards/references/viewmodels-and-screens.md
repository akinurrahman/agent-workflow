# ViewModels and screens

Detail for rules 11 and 12 in `SKILL.md`. Tests in `app/src/test`, on the PC.

## ViewModels

| Piece        | Required                                                                            |
| ------------ | ----------------------------------------------------------------------------------- |
| A list       | loading first, then the rows and the total; a write shows up without a reload       |
| A form, new  | an empty save shows every problem and stores nothing; a good one stores and is done |
| A form, edit | loads the record; an unknown id says so                                             |
| Any form     | typed text comes back after `recreate()`, also over a stored record                 |
| A save       | a second tap while saving stores once; a refusal is shown and keeps the text        |
| Problems     | they go away when the user types again                                              |

Assert `state.value`, and what the fake repository now holds. Do not assert
that a function on the fake was called: check its effect.

A half-typed amount such as `12.` must come back as `12.`, so use one like it
in the recreate test.

## The fake repository

- It is written by hand and calls the real rules: `draft.problems()`,
  `canEdit`, `canMarkPaid`.
- It answers an unknown id the way the real one does.
- What it does not do, like marking invoices overdue, is tested on the real
  repository and nowhere else.

## Screens

| Piece        | Required                                                                              |
| ------------ | ------------------------------------------------------------------------------------- |
| A list       | the values of a row, the empty text, loading; a tap on a row opens that id            |
| A row action | the dialog names the record, cancel runs nothing, confirm runs once with the right id |
| Hidden acts  | an action the rule refuses is not shown                                               |
| A form       | each problem under its own field, the button off while saving, typing calls back      |
| Navigation   | two records opened one after the other each show their own data                       |

Find things the way a screen reader does: visible text, a label, a content
description. If a test cannot find a button, a blind user cannot either.

A screen test shows a state object it made itself. One navigation test uses
the real `AppNavigation` with the fake repository, because the decorators in
it are what keep the forms apart.

How a screen looks, in dark mode and with large text, is checked in its
previews by eye, not by a test.
