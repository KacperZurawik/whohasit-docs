# ADR 0003: Treat a demo as a temporary organisation

- Status: accepted
- Date: 2026-12-27

## Context

Visitors should be able to try the application with one click, change anything and see realistic data.
Their changes must not affect other visitors, and everything must disappear after a fixed time. A guest
can also create an account and keep the changes made so far.

## Decision

A demo is an ordinary organisation with a kind (`guest demo` or `account demo`) and an expiry time.

- Starting a demo creates an organisation and copies the sample data into it.
- Isolation between demos is the same mechanism that isolates all organisations
  ([ADR 0002](0002-postgresql-tenant-isolation.md)).
- When a guest creates an account, the organisation stays the same. Only its kind, owner and expiry time
  change, so no data is copied.
- The server rejects requests to an expired demo immediately. A background job then deletes its data, and
  for a demo account also the user account and email address.
- Demo-only features, such as the role switcher, check the kind of organisation on the server.
- Registration always creates a demo. Version 1 has no permanent organisations.
- People in the sample company are members without accounts, so nobody can sign in as them.
- Administrators cannot invite real people by email, which would invite spam.
- Application notifications go to a demo inbox stored in the database, never to a real address.

Deleting expired demos is the one exception to the rule that equipment is retired and not deleted.

### Backups

Demo data must stay out of backups. In version 1 every organisation is a demo, so there is no organisation
data to back up.

Permanent organisations would share tables with demos and need a solution. The first candidate is a separate
backup role with a Row-Level Security policy that hides demo organisations, used with the
`--enable-row-security` option of `pg_dump` and confirmed by a restore test. The fallback is a separate
database for demos.

## Consequences

- The demo runs the same code as the real product, so it also tests it.
- Every business table must be covered by the clean-up job. A test will check this.
- Creating demos costs storage and time, so the number of new demos per address, the number of records and
  file sizes are limited.

## Alternatives considered

- **One shared demo organisation, reset periodically.** It is cheap, but visitors would see and overwrite
  each other's changes.
- **A read-only demo.** It is safe, but does not show how the application is used.
- **A separate installation for demos.** It keeps data apart, but adds a second environment to run and makes
  turning a guest into an account harder.
