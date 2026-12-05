# Data model

```
Country (ISO alpha-2) ─┬─< Issuer (kind, slug unique per country)
                       │
                       └── Issuer ─< Notice ─< Holiday
                                      │
                                      └─ amends → Notice
```

## Notice

| Field | Notes |
| --- | --- |
| `public_id` | UUID for public URLs; sequential IDs are never exposed |
| `issuer`, `reference_number`, `issued_on`, `scope` | catalogue data |
| `status` | draft, review, published, withdrawn; notices are withdrawn, not deleted |
| `amends` | the notice this one changes; it cannot point to itself |
| `source_url`, `wayback_url` | original and archived locations |
| `document`, `sha256` | stored file and its unique fingerprint |
| `text` | extracted text for search |
| `submitter_contact` | encrypted at rest, never shown publicly |
| `version` | incremented on every edit for optimistic locking |

## Holiday

A named date range decided by a notice. The database rejects ranges that end before they start.

## Accounts

| Model | Holds |
| --- | --- |
| `UserSession` | One row per signed-in browser: session id, device, IP, method, last activity. Deleting it signs that browser out. |
| `TOTPDevice` | The user's authenticator secret (encrypted) and the last accepted time step, to block replays. |
| `RecoveryCode` | Hashed single-use two-factor recovery codes. |
| `EmailCode` | Hashed password-reset codes with expiry, use time and attempt count. |
| `AuditEvent` | Append-only security log. Each row stores the hash of the previous one, so removing or editing a row breaks the chain. |

The README has an entity-relationship diagram of every model.

