# Demo life cycle

A demo is an ordinary organisation with an expiry time. The reasons are in
[ADR 0003](../adr/0003-demo-as-temporary-organisation.md).

```mermaid
stateDiagram-v2
    state "Guest demo" as Guest
    state "Demo account" as Account
    state "Reminder sent" as Reminder
    state "Deleted" as Deleted

    [*] --> Guest: One click, sample data copied
    [*] --> Account: Registration, sample data copied
    Guest --> Guest: Reset to initial data
    Guest --> Account: Creates an account and keeps changes
    Account --> Account: Reset to initial data
    Account --> Reminder: 1 day before expiry
    Guest --> Deleted: 24 hours after start
    Reminder --> Deleted: 7 days after registration
    Deleted --> [*]
```

## Rules

- Resetting the data does not extend the expiry time.
- A guest who leaves the demo cannot come back to it, because there is no password. The application warns
  about this first.
- A demo can have at most 500 people. Other limits come with the features they apply to.
- When a guest creates an account, the seven days are counted from registration.
- Deleting a demo account also deletes the user account and its email address.
- An expired demo is closed to requests at once, even if the clean-up job has not removed it yet.
- A guest has no email address, so a guest demo gets no reminder. The bar in the application shows
  the remaining time.
