# ADR 0002: Isolate organisations in PostgreSQL with two layers

- Status: accepted
- Date: 2026-12-27

## Context

Many organisations use one installation, and each demo is an organisation too. Showing one
organisation's data to another would be the most serious failure the application could have. A single
forgotten condition in a query must not be enough to cause it.

## Decision

Keep all organisations in one PostgreSQL database with a shared schema. Every business record has an
`OrganisationId`, starting with the first migration. Two independent layers enforce isolation:

1. **EF Core global query filters** add the organisation condition to queries.
2. **PostgreSQL Row-Level Security (RLS)** applies the same rule inside the database. It also covers raw
   SQL and queries that skip the EF Core filter.

Details that make the second layer effective:

- **Two database roles.** Migrations run as the owner of the tables. The application connects as a
  separate role that owns nothing, is not a superuser and has no `BYPASSRLS` attribute. PostgreSQL
  does not apply RLS to superusers or, by default, to table owners.
- **The organisation is set per transaction.** Database connections are pooled and reused, so a
  session-wide setting could reach the next request. A transaction-local setting ends with its
  transaction.
- **A missing organisation means no rows.** If the setting is absent, policies match nothing.
- **Writes are checked too.** Policies cover inserted and updated rows, not only rows being read.
- **Relations include the organisation.** PostgreSQL checks foreign keys without applying RLS, so a plain
  reference could point at another organisation's record. References between business tables therefore use
  `OrganisationId` together with the identifier.
- **Access is granted table by table.** A migration grants the application role access and adds the policy in
  one step. A table that was forgotten is unreachable instead of unprotected.

Automated tests run against a real PostgreSQL server and try to read and change another organisation's
data, including with the EF Core filter turned off.

## Consequences

- One mistake in application code is not enough to expose another organisation's data.
- Every new business table needs an `OrganisationId` and a policy. A test will check that none is missing.
- Background jobs must state which organisation they work for. To find the ones that need work, a job can switch
  on a separate policy for its transaction. It allows reading the list of organisations and nothing else.
- Sign-in runs before the organisation is known, so account tables need separate, narrow rules.
- `OrganisationId` belongs at the start of most indexes, because every query filters by it.

## Alternatives considered

- **Only EF Core filters.** They are simpler, but one raw query or one ignored filter removes the
  protection.
- **A schema or database for each organisation.** Isolation is stronger, but migrations would have to run
  once per organisation, and short-lived demos would create and drop schemas constantly.
- **SQL Server.** It also supports row-level security, but PostgreSQL is open source, has no licence cost
  and offers indexable `jsonb` for custom fields.
