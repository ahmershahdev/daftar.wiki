# Accounts and sign-in

Only staff have accounts, and only an admin can create them. There is no public sign-up.

## Signing in

- **Password**, at `/accounts/login/`. Five attempts per five minutes per IP.
- **Google**, if `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are set. A Google account gets in only when its verified
  address matches exactly one active user. It cannot create an account.
- **Two-factor**: after either method, staff enter a 6-digit code from an authenticator app (or a recovery code).
  The first time, they are sent to set it up: scan the QR code, enter a code, save the 10 recovery codes.

## Forgot password

`/accounts/password/forgot/` emails a 6-digit code. It expires in 10 minutes, works once and allows 5 guesses. A new
request cancels the previous code. The page says the same thing whether or not the address has an account. After
the reset, every other signed-in browser is signed out and the user gets an email.

## Account security page

`/accounts/security/` (the shield icon in the header) shows:

- the signed-in browsers, with device, sign-in method, IP and last activity, and buttons to sign out one or all others;
- two-factor status, with buttons for new recovery codes, moving to a new phone, or turning it off (non-staff only);
- recent security activity from the audit log.

## For admins

In **Users** in the admin, select users and choose **Sign out of every browser** or **Reset two-factor**. Signed-in
browsers and the audit log are read-only lists in the admin. Email addresses are unique ignoring case.

`manage.py verify_audit_log` checks that no audit event was edited or removed. It exits non-zero on a broken chain.

## Settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `TWO_FACTOR_REQUIRED_FOR_STAFF` | `true` | Staff must set up two-factor before using the desk |
| `SESSION_IDLE_TIMEOUT` | `1800` | Seconds of inactivity before a session ends |
| `DJANGO_ADMINS` | empty | Addresses that also get alerts about permission changes |
| `RESEND_API_KEY`, `DEFAULT_FROM_EMAIL` | empty | Without a key, emails are printed to the console |
