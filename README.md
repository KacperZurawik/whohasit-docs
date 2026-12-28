# WhoHasIT documentation

**WhoHasIT** (read it as "who has it?") is a web application for managing IT equipment.
It answers one question first: who has which device right now, and who had it before?
A help desk and phone-based stocktaking are planned for later versions.

This is a portfolio project. It is not a commercial product and has no paid plans.

## Status

Version 1 is in progress. The foundation, accounts, organisations, roles and the demo are ready.
The next stage is the first deployment to a server.

## Contents

| Section | What you will find |
| --- | --- |
| [Version 1 requirements](docs/requirements/version-1.md) | Equipment register, dashboard, import and export, demo |
| [Roles and permissions](docs/requirements/roles.md) | Who can see and change what |
| [Quality and security](docs/requirements/quality-and-security.md) | Accessibility, languages, performance, security |
| [Later versions](docs/requirements/later-versions.md) | Help desk, stocktaking and AI; not being built yet |
| [Architecture overview](docs/architecture/overview.md) | Modules, technology and rules |
| [Deployment process](docs/architecture/deployment.md) | From a branch to production |
| [Draft data model](docs/architecture/data-model.md) | Main records and relations |
| [Demo life cycle](docs/architecture/demo-lifecycle.md) | From one click to automatic deletion |
| [ADR 0001](docs/adr/0001-modular-monolith.md) | Build a modular monolith |
| [ADR 0002](docs/adr/0002-postgresql-tenant-isolation.md) | Isolate organisations in PostgreSQL with two layers |
| [ADR 0003](docs/adr/0003-demo-as-temporary-organisation.md) | Treat a demo as a temporary organisation |
| [ADR 0004](docs/adr/0004-sign-in-and-sessions.md) | Use cookie sessions and read roles from the database |

## About this repository

This repository is the only source of project documentation. The application code is kept in
a separate repository, which links here instead of holding copies.

The documentation never contains secrets, server addresses, credentials, private source code
or descriptions of unfixed vulnerabilities.
