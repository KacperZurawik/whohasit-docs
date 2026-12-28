# Draft data model

This is a starting point for version 1, not a final schema. It shows the main records and leaves out
most columns. Each stage updates it to match what was built.

```mermaid
erDiagram
    ORGANISATION ||--o{ MEMBER : has
    USER_ACCOUNT |o--o| MEMBER : "signs in as"
    USER_ACCOUNT ||--o{ USER_SESSION : opens
    MEMBER ||--o{ MEMBER_CHANGE : "is changed in"
    ORGANISATION ||--o{ ASSET_TYPE : defines
    ORGANISATION ||--o{ ASSET_STATUS : defines
    ASSET_TYPE ||--o{ CUSTOM_FIELD : describes
    ASSET_TYPE ||--o{ ASSET : classifies
    ASSET_TYPE ||--o{ ACCESSORY : classifies
    ASSET ||--o{ ASSET_ASSIGNMENT : "is given out in"
    MEMBER ||--o{ ASSET_ASSIGNMENT : receives
    ASSET ||--o{ ASSET_STATUS_CHANGE : records
    ASSET_STATUS ||--o{ ASSET_STATUS_CHANGE : "is set in"
    ACCESSORY ||--o{ ACCESSORY_ASSIGNMENT : "is given out in"
    MEMBER ||--o{ ACCESSORY_ASSIGNMENT : receives
    ORGANISATION ||--o{ DASHBOARD_LAYOUT : configures
    ORGANISATION ||--o{ DOMAIN_EVENT : records

    ORGANISATION {
        uuid Id PK
        text Name
        text Kind "guest demo or account demo"
        timestamptz ExpiresAt
        text Language "pl, en or de"
        timestamptz ReminderSentAt "empty until the reminder"
    }
    USER_ACCOUNT {
        uuid Id PK
        text Email "empty for a guest"
        boolean IsGuest "until an address is confirmed"
        boolean TwoFactorEnabled
        bigint LastCodeStep "period of the last used code"
    }
    USER_SESSION {
        uuid Id PK "random"
        uuid UserId FK
        timestamptz ExpiresAt
        text ViewAs "role chosen in the role switcher, usually empty"
    }
    MEMBER {
        uuid Id PK
        uuid OrganisationId FK
        uuid UserId FK "empty for a person without an account"
        text DisplayName
        text Role
    }
    MEMBER_CHANGE {
        uuid Id PK
        uuid OrganisationId FK
        uuid MemberId FK
        uuid ChangedById FK
        timestamptz ChangedAt
        text PreviousDisplayName
        text PreviousRole
    }
    ASSET_TYPE {
        uuid Id PK
        uuid OrganisationId FK
        jsonb Names "pl, en, de"
        boolean IsActive
    }
    ASSET_STATUS {
        uuid Id PK
        uuid OrganisationId FK
        jsonb Names "pl, en, de"
        text Category "available, assigned, in repair, retired"
        boolean IsActive
    }
    CUSTOM_FIELD {
        uuid Id PK
        uuid OrganisationId FK
        uuid AssetTypeId FK
        text Kind "text, number, date, list"
    }
    ASSET {
        uuid Id PK
        uuid OrganisationId FK
        uuid AssetTypeId FK
        text SerialNumber
        uuid LabelId "random, used in the QR link"
        jsonb CustomValues
    }
    ASSET_ASSIGNMENT {
        uuid Id PK
        uuid OrganisationId FK
        uuid AssetId FK
        uuid MemberId FK
        timestamptz AssignedAt
        timestamptz ReturnedAt "empty while assigned"
    }
    ASSET_STATUS_CHANGE {
        uuid Id PK
        uuid OrganisationId FK
        uuid AssetId FK
        uuid StatusId FK
        timestamptz ChangedAt
    }
    ACCESSORY {
        uuid Id PK
        uuid OrganisationId FK
        uuid AssetTypeId FK
        integer Quantity
    }
    ACCESSORY_ASSIGNMENT {
        uuid Id PK
        uuid OrganisationId FK
        uuid AccessoryId FK
        uuid MemberId FK
        integer Quantity
    }
    DASHBOARD_LAYOUT {
        uuid Id PK
        uuid OrganisationId FK
        text Scope "role or person"
        jsonb Tiles
    }
    DOMAIN_EVENT {
        uuid Id PK
        uuid OrganisationId FK
        text Type
        jsonb Payload
        timestamptz OccurredAt
    }
```

## Notes

- `USER_ACCOUNT` and `USER_SESSION` have no `OrganisationId`, because sign-in happens before the
  organisation is known. Access to an organisation comes from `MEMBER`.
- In version 1 an account belongs to one organisation.
- `MEMBER` is a person in an organisation. The account is optional, so equipment can be assigned to people
  who never sign in, such as the employees in the sample company.
- `LabelId` differs from `Id`, so a lost label can be replaced without changing the equipment record.
- Relations that cross module boundaries are references by identifier. The owning module checks them.

## Open questions

| Question | To be decided in |
| --- | --- |
| Which details of an assignment stay visible after a person leaves the organisation? | Equipment and assignments stage |
