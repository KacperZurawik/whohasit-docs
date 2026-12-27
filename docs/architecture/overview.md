# Architecture overview

WhoHasIT is a modular monolith: one deployable application, divided inside into modules with
clear boundaries. The reasons are in [ADR 0001](../adr/0001-modular-monolith.md).

```mermaid
flowchart LR
    browser["Browser<br/>React PWA"]
    proxy["Caddy<br/>HTTPS"]

    subgraph app["Application container"]
        api["ASP.NET Core<br/>API and static files"]
        subgraph modules["Modules"]
            identity["Identity and<br/>Organisations"]
            register["Register"]
            notifications["Notifications"]
            helpdesk["Help desk<br/>(version 2)"]
            inventory["Inventory<br/>(version 3)"]
            ai["AI<br/>(version 3)"]
        end
        worker["Background worker"]
    end

    db[("PostgreSQL")]
    mail["Email provider"]

    browser --> proxy --> api
    api --> modules
    helpdesk -. "asks for a change" .-> register
    inventory -. "asks for a change" .-> register
    modules --> db
    worker --> db
    worker --> mail
```

## Technology

| Area | Choice |
| --- | --- |
| Backend | ASP.NET Core on .NET 10 with Minimal APIs, EF Core 10 |
| Database | PostgreSQL 18; `jsonb` for custom fields and dashboard layouts |
| Frontend | React, TypeScript, Vite, shadcn/ui, installable as a PWA |
| Sign-in | ASP.NET Core Identity with an HttpOnly cookie |
| Email | Queue in the database and a background worker; a test inbox locally |
| Tests | xUnit, Testcontainers, Vitest, Playwright with axe |
| Delivery | Docker Compose, Caddy, GitHub Actions |

A Capacitor package of the same frontend is planned for Android in a later version.

## Module rules

1. A module never reads or writes another module's tables. It calls that module's public operations.
2. Only the Register module changes equipment data. Help desk and Inventory ask it to make a change.
3. A module is created together with its first feature. There are no empty placeholders.
4. Code inside a module is grouped by feature. An endpoint, its rules and its entity live side by side.
5. Each module has its own database schema and its own migrations.

## Rules for data

- **Organisation isolation.** Every business record has an `OrganisationId`. An EF Core filter and
  PostgreSQL Row-Level Security both enforce it. See [ADR 0002](../adr/0002-postgresql-tenant-isolation.md).
- **History.** Assignments and status changes are added, not overwritten. Equipment is retired,
  not deleted.
- **Domain events.** An event is saved in the same transaction as the change that caused it.
  Notifications and history are built from events, so neither can miss a saved change.
- **Client-generated identifiers.** Records use UUIDs that the client may create. Repeating a write
  with the same identifier does not create a duplicate.

## One origin

The API also serves the built frontend, so the browser talks to a single origin. The session cookie
therefore needs no cross-origin configuration, and one container image holds a matching pair of
frontend and API.

## More diagrams

- [Deployment process](deployment.md)
- [Draft data model](data-model.md)
- [Demo life cycle](demo-lifecycle.md)
