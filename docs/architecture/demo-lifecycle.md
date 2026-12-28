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
    Guest --> Account: Confirms an email address, keeps changes
    Account --> Account: Reset to initial data
    Account --> Reminder: 1 day before expiry
    Guest --> Deleted: 24 hours after start
    Reminder --> Deleted: 7 days after confirming the address
    Deleted --> [*]
```

## Rules

- Resetting the data does not extend the expiry time.
- A guest who leaves the demo cannot come back to it, because there is no password. The application warns
  about this first.
- A demo can have at most 500 people. Other limits come with the features they apply to.
- The seven days are counted from the moment the email address is confirmed. An account whose address is never
  confirmed is deleted seven days after registration.
- When a guest creates an account, nothing changes until the address is confirmed. A guest who registers in the
  last hours gets enough time to open the link, once.
- The reminder is sent once, only to a confirmed address, in the language of the demo.
- Deleting a demo account also deletes the user account and its email address.
- An expired demo is closed to requests at once, even if the clean-up job has not removed it yet. The job
  runs every minute.
- A guest has no email address, so a guest demo gets no reminder. The bar in the application shows
  the remaining time.

## A guest who types someone else's address

A guest can type any address, so it proves nothing until the link in the email is opened.

- The guest gets the same answer and sees the same screens whether or not the address has an account.
- If the owner of the address registers separately, they get a new account and organisation. The address is taken
  away from the guest, and the guest's link stops working. The guest never gets into the owner's account.
