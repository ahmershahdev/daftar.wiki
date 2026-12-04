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
