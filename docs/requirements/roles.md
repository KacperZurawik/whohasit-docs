# Roles and permissions

The server checks permissions on every operation. Hiding a button in the interface is a
convenience, not a security measure.

| Role | Access |
| --- | --- |
| Administrator | Everything in the organisation, including configuration, dictionaries, the global dashboard layout and organisation export |
| IT technician | All equipment, all tickets, stocktaking, and a view of SLA data |
| Support group member | The queue of their own group and equipment linked to its tickets. Sees the SLA deadline but cannot change it |
| User | Their own equipment, tickets and requests, and acceptance of completed work |
| Approver | The person named in a request, usually a line manager |

Two of these are not account types:

- **Support group member** describes membership of a group. Any account can belong to one.
- **Approver** is a part someone plays in one specific request.

Tickets, requests, support groups, SLA and stocktaking arrive in [later versions](later-versions.md).
Version 1 uses the administrator, IT technician and user roles.

## People in an organisation

| Operation | Administrator | IT technician | User |
| --- | --- | --- | --- |
| See the list of people | Yes | Yes | No |
| Add a person, change a name or role | Yes | No | No |

- A technician sees the list because equipment is assigned to people.
- Nobody can change their own role, so an organisation always keeps an administrator.
- Every change keeps the previous name and role, together with who changed it and when.
- People cannot be removed yet. That is decided together with
  [assignments](../architecture/data-model.md#open-questions).

All access is limited to the user's own organisation, whatever their role.

## Role switcher in a demo

An administrator of a demo can view it as a user or a technician and switch back at any time.

- The server applies the chosen role to every operation, so the switcher shows what that role can really do.
- The choice belongs to one signed-in browser. The person's own role and its history do not change.
- Only someone whose own role is administrator can use the switcher or reset the demo, so neither can be
  used to gain permissions.
