# ADR 0004: Use cookie sessions and read roles from the database

- Status: accepted
- Date: 2026-12-27

## Context

People enter the application as guests with one click or with an email address and password. The browser
and the API share one origin. Permissions must be checked on the server for every operation, and a change
of role must take effect at once. The security reference is OWASP ASVS 5.0, level 1.

## Decision

### Sessions

- ASP.NET Core Identity manages accounts, password hashes and email tokens.
- The session is an encrypted cookie marked `HttpOnly`, `Secure` and `SameSite=Lax`. Scripts cannot read
  it. `Lax` lets a link from a QR label or an email open the application while signed in.
- The keys that protect cookies are stored in the database, so a new container does not sign everyone out.
- The cookie identifies the account and one session only. The session, organisation, role and expiry time
  are read from the database for each request.
- Each sign-in creates a session record that lasts 14 days. Signing out deletes it, so a copied cookie
  stops working too. Changing a password ends the other sessions, and resetting it ends all of them.
- A guest gets a real account without an email address or password. Creating a demo account later adds
  them to the same account, so nothing has to be moved.

### Protection against forged requests

Every request that changes data must carry an antiforgery token in a header. The API checks it explicitly,
because the built-in check in .NET 10 covers forms, not JSON.

### Passwords

- At least 8 characters. The interface recommends 15 or more.
- No rules about capital letters, digits or symbols.
- The 5,000 most common passwords of at least 8 characters are rejected.
- Changing a password requires the current one.

### Limits on attempts

| Action | Limit | Counted for |
| --- | --- | --- |
| Sign-in | 10 in 15 minutes | Network address and email together |
| Sign-in | 50 in 1 hour | Network address |
| Second-step code | 10 in 15 minutes | Account, in all networks together |
| Registration, password reset | 5 in 1 hour | Network address |
| Starting a guest demo | 10 in 1 hour | Network address |

These are starting values. A wrong password never locks an account for everyone, because that would let
an attacker lock out its owner. The limit on second-step codes does count the whole account, but only
someone who already knows the password can reach it.

Sign-in, registration and password reset give the same answer whether or not an email address is known.

### Two-factor authentication

It is optional for users. The second step is a six-digit code from an authenticator app (TOTP) that changes
every 30 seconds.

- Turning it on needs the password and a first code, which proves that the app has the key. It ends the
  other sessions and gives ten recovery codes for a lost phone. Each works once and they are shown once.
- Turning it off needs the password and a code.
- The previous and the next code are accepted too, because the clock of a phone can be a little off. A code
  that was used, or an older one, is refused.
- The key and the recovery codes are encrypted in the database.
- Resetting the password does not turn it off. Someone who loses both the phone and the recovery codes loses
  access, and the demo is deleted within seven days anyway.
- A guest has no password, so the second step is available only after creating an account.

The client sends the email address, password and code together. The server does not remember a half-finished
sign-in, so there is no second kind of session to protect.

## Consequences

- Taking away a role works immediately, at the cost of one small query per request.
- The limits are kept in memory. They reset when the application restarts and would need shared storage if
  the application ran in several copies.
- The Android application planned for later must also keep a cookie session.

## Alternatives considered

- **JSON Web Tokens in the browser.** Scripts could read a stored token, and a token stays valid until it
  expires, so removing a role would not work at once.
- **Roles stored in the cookie.** This saves a query, but an old role would stay active until the cookie is
  renewed.
- **Codes in text messages or emails.** Text messages cost money and a phone number can be taken over. An email
  code protects little, because the same mailbox can reset the password.
- **Passkeys.** They also protect against fake websites, but need more work on every kind of device. They can be
  added later next to the codes.
- **An external identity provider.** It is powerful, but adds a service to run and does not fit guests who
  enter with one click.
