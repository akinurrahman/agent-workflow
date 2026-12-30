# Theme and dialogs

Detail for rules 6, 7 and 8 in `SKILL.md`. The code is in
`example-screens.md`.

## The theme

`theme/Theme.kt` is the app's design tokens, like CSS variables: two color
schemes, the type scale if it differs from Material's, and `Spacing`.

| Need                     | Use                                                            |
| ------------------------ | -------------------------------------------------------------- |
| a color                  | the role that says what it is for: `error`, `onSurfaceVariant` |
| text                     | `MaterialTheme.typography.titleMedium` and its neighbours      |
| a gap or padding         | `Spacing.small`, `medium`, `large`                             |
| a new color, size or gap | add it to `theme/` first, with a light and a dark value        |

Text on a background takes the matching `on` color: `onPrimary` on `primary`.
That pair is what keeps the contrast right in both modes.

A size that is not a gap (an icon, a 48dp target) may be a `.dp` where it is
used. A gap may not.

## Confirm

Ask only before something that is hard to undo. A dialog in front of every
save teaches people to tap through it.

- The title is the question, "Mark as paid?". The message names the record
  and the amount.
- The confirm button names the action. `isDestructive = true` colors it when
  data is lost.
- The screen keeps the id it is asking about in `rememberSaveable`, so the
  question is still there after a rotation.

A form or a list of choices may use a bottom sheet or a screen. Only the
confirmation may not.
