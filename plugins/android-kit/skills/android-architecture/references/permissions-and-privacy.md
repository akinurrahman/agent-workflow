# Permissions and privacy

Detail for rules 17 and 18 in `SKILL.md`. For the full permission flow and
exported components, use Google's `android-permissions-security` skill.

## Asking

1. Check whether a permission is needed at all. The photo picker and the
   share sheet need none.
2. Ask at the tap that needs it, so the reason is on screen.
3. When Android says an explanation is due, show one first, with a way to say
   no.
4. On a refusal, keep going without the feature and say what is missing, in
   place. After repeated refusals Android stops showing its dialog, so
   asking again does nothing.
5. Check again on every use. Permissions are taken back in settings, and
   Android removes unused ones by itself.

A permission is a line in the manifest that every user sees in the store.
Add it in the same commit as the feature that needs it, and name it in the
plan. Some, like reading SMS, also need the store's approval: say so before
building on one.

## What may be logged

| Fine                             | Never                                 |
| -------------------------------- | ------------------------------------- |
| an id, a count, a duration       | an amount, a total                    |
| the name of the step that failed | a customer, a contact, a phone number |
| an exception's type and stack    | text the user typed, message text     |

The same goes for exception messages, crash report fields, notification text
on a locked screen, and sample data: use made-up names in previews and tests.

A `data class` prints every field in `toString()`, so logging a model or a
state object logs all of it. Log `invoice.id`.

## The lock

An app lock uses `BiometricPrompt` from `androidx.biometric`, and lets the
user fall back to the phone's own PIN or pattern. Android 10 and older do not
accept every mix of fingerprint and PIN, so check with `canAuthenticate`
first. It asks when the app opens
and when it comes back after a while in the background. Until it succeeds, no
record is on the screen. A phone with no screen lock set must still open the
app, or the user is shut out of their own data: ask how the app should treat
it.

The recent-apps view shows a picture of the last screen. An app with a lock
hides it with `FLAG_SECURE`.
