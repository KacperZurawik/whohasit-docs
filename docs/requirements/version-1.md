# Version 1: equipment register

Version 1 records equipment and who holds it. See [roles](roles.md) for permissions and
[quality and security](quality-and-security.md) for requirements that apply to every feature.

## Equipment

- Users with permission can add, view, edit and retire equipment.
- Equipment with a serial number is recorded item by item. Small accessories are counted in pieces.
- Equipment is retired, never deleted, so its history stays available.

## Assignments

- Equipment and peripherals are assigned to people.
- Every assignment and status change is kept as history. Nothing is overwritten.

## QR labels

- A label contains only a link with a random identifier.
- Opening the link without permission reveals no data about the equipment.

## Dictionaries

- Dictionary values, such as equipment types and statuses, have names in Polish, English and German.
- A value that is in use can be deactivated but not deleted.
- Each custom status maps to one fixed category: available, assigned, in repair or retired.

## Custom fields

An administrator can define extra fields for an equipment type. A field holds text, a number,
a date or a choice from a list.

## Dashboard

- The dashboard is built from ready-made tiles.
- Each user can hide and reorder tiles.
- An administrator sets the default layout for each role and marks tiles as mandatory.

## Import

Import accepts CSV and XLSX files and has four steps:

1. Upload the file.
2. Match its columns to fields.
3. Preview new, changed and invalid rows.
4. Confirm.

Nothing is saved to the register before confirmation.

## Export

- Lists can be exported to CSV and XLSX.
- A whole organisation can be exported to a ZIP file containing JSON. That file can be loaded
  into a new demo.

## Demo

| | Guest | Demo account |
| --- | --- | --- |
| Entry | One click | Email and password |
| Data | Own copy of a sample company | Same as guest, plus import and full export |
| Deletion | 24 hours after start | 7 days after confirming the address, together with the account and email address |

- Registration always creates a demo account. Permanent organisations are not part of version 1.
- The sample company includes employees who have no accounts. Real people cannot be invited by email.
- A guest can create an account and keep the changes made so far.
- A bar shows the remaining time and links to a "How does it work?" note.
- The demo offers a role switcher, a reset to the initial data and an "Open on your phone" QR code.
- Application notifications go to a demo inbox inside the application. Real emails are limited to
  address confirmation, password reset and a reminder one day before deletion.
- Limits apply to new demos per address, the number of records and file sizes.
- Demo data is excluded from backups.

## Out of scope

- Payments, plans and pricing.
- Everything listed in [later versions](later-versions.md).
