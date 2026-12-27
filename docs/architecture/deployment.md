# Deployment process

This is the target process. Continuous integration comes first; the two environments are added in
later stages of version 1.

```mermaid
flowchart TD
    branch["Feature branch"] --> pr["Pull request"]
    pr --> checks{"Build, tests<br/>and scans pass?"}
    checks -- "No" --> branch
    checks -- "Yes" --> merge["Merge to main"]
    merge --> image["Build one container image"]
    image --> dev["Deploy to development<br/>automatically"]
    dev --> review{"Manual check<br/>passes?"}
    review -- "No" --> branch
    review -- "Yes" --> trigger["Start production deployment<br/>by hand"]
    trigger --> prod["Deploy the same image<br/>to production"]
    prod -. "problem found" .-> rollback["Return to the<br/>previous image"]
```

## Rules

- **Build once.** Production receives the exact image that was checked on development. It is not
  rebuilt.
- **Production is a deliberate step.** Only a person can start that deployment.
- **Environments are separate.** Each has its own server, database and secrets.
- **Development is not public** and contains only generated data.
- **Migrations are backward compatible.** The previous version of the application must work with the
  new database schema, so returning to the previous image stays possible. Removing a column
  therefore takes two releases: first stop using it, then drop it.
