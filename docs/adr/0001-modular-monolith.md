# ADR 0001: Build a modular monolith

- Status: accepted
- Date: 2026-12-27

## Context

WhoHasIT has several distinct areas: identity, the equipment register, a help desk, stocktaking,
notifications and AI. They share data, and many operations must either succeed or fail together. One
developer builds and runs the project, on small servers.

## Decision

Build one application, deployed as one container image and divided into modules.

- The modules are Identity and Organisations, Register, Help desk, Inventory, Notifications and AI.
- A module does not use another module's tables. It calls that module's public operations.
- Each module is a separate C# project. Its types are `internal` unless they belong to its public
  operations, so the compiler enforces most of the boundary.
- Automated architecture tests check what the compiler cannot. They arrive with the first modules.
- A module is created with its first feature, not in advance.
- Modules call each other directly through interfaces, without a mediator library.

## Consequences

- A change and its events can be saved in one database transaction.
- There is one application to deploy, monitor and debug.
- All modules scale and are released together.
- The boundaries need discipline. A shortcut through another module's tables would be easy to write,
  which is why the tests matter.

## Alternatives considered

- **Microservices.** They allow independent scaling and releases, which this project does not need, at
  the cost of network failures, distributed transactions and more infrastructure.
- **A layered monolith without modules.** It is simpler at first, but any code can change equipment data,
  so the register's rules would be hard to protect.
