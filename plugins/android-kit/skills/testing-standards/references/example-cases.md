# Example: the cases of one feature

The `invoices` example of `android-kit:android-architecture`, as a list of
test names. Use it as the pattern for how far to go. A name in bold is one
that is easy to forget.

## Rules, `commonTest`

- returns every problem of an empty draft
- refuses a customer of only spaces
- **accepts a customer at the length limit, refuses one longer**
- **refuses zero, accepts one paisa**
- **accepts the largest amount, refuses one paisa more**
- allows editing and paying for unpaid and overdue, not for paid

## Repository, `jvmTest`

- saves an invoice and trims the customer
- stores nothing for a refused draft
- changes only the edited invoice
- **refuses to edit a paid invoice, changing nothing**
- refuses to edit an id that does not exist
- marks an invoice paid once
- lists by due date
- adds up what is owed, leaving out paid invoices
- **shows zero owed with no invoices**
- marks an invoice overdue the day after it is due, not on the day
- **saves a new invoice with a past due date as overdue, with its reminder**
- **keeps an overdue invoice overdue when it is edited, with one reminder**
- makes an overdue invoice unpaid again when its due date moves to today
- adds one reminder when the check runs twice at once
- **rolls back the status when the reminder cannot be written**

## Migration, `jvmTest`

- 1 to 2 keeps every invoice
- 2 to 3 keeps every reminder

## ViewModels, `app/src/test`

- shows loading, then the invoices and the total
- shows every problem and saves nothing for an empty form
- saves once when save is tapped twice
- keeps the text when the save is refused
- **keeps a half-filled form when Android kills the app**
- **keeps typed changes over the stored invoice when Android kills the app**

## Screens, `app/src/test`

- shows the customer, the amount and the status of each invoice
- says there are no invoices yet
- marks an invoice paid only after the dialog is confirmed
- **offers no payment for a paid invoice**
- puts each problem under its field
- opens each invoice with its own form
- starts a new form empty after a half-filled one was cancelled
- schedules one check however often the app starts

## On a device

- keeps an invoice after the database is closed and opened again
- adds an invoice and still shows it after the screen is recreated

The worked example in `example-tests.md` shows some of these in code. The rest
follow the same shapes.
