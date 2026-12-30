# Accessibility

Detail for rule 19 in `SKILL.md`.

## Touch

Material components reserve 48dp by themselves. Something you make tappable
does not: give it `Modifier.minimumInteractiveComponentSize()`, or a size of
at least 48dp, before `clickable`. A row that opens something is tappable
across its whole width.

## Names

TalkBack reads the screen aloud. For each thing it can land on:

| Element                                | Name                                                   |
| -------------------------------------- | ------------------------------------------------------ |
| a button with text                     | the text, unless a list repeats it                     |
| the same button on every row           | the action and the record: "Mark Asha Traders as paid" |
| an icon that acts                      | `contentDescription` naming the action                 |
| an icon beside text that says the same | `contentDescription = null`                            |
| a spinner                              | what is loading: "Loading invoices"                    |

These names are also how tests find things, so a screen that is hard to test
is usually hard to hear.

## Large text

Text sizes come from the theme and grow with the phone's setting, up to
double. So a container of text has no fixed height, a form scrolls, and a row
puts its parts on two lines instead of cutting one off. `@PreviewFontScale`
shows every size at once.

## Color

A color never says something alone. "Overdue" is red and says "Overdue". A
field with a problem is red and has a message under it.
