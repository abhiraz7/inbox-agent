# Data Model

## Design principles

Use SQLite directly with the standard library. Keep the schema small and readable. No ORM, vector database, embeddings store or external database service.

The initial model is intentionally two core tables plus a small audit table. A single messages table is not sufficient for safe IMAP deduplication and delivery auditing.

## messages

One row per logical email record.

| Field | Purpose |
|---|---|
| `id` | Local primary key |
| `message_id` | RFC Message-ID when present; not assumed unique or always available |
| `mailbox_key` | Stable local identifier for the configured account and folder |
| `uidvalidity` | IMAP UIDVALIDITY value for the selected mailbox |
| `uid` | IMAP UID within that UIDVALIDITY epoch |
| `sender` | Decoded From header |
| `recipients` | Original To/Cc metadata |
| `subject` | Decoded subject |
| `received_at` | Parsed Date header; retain raw value if parsing fails |
| `body_text` | Bounded normalized plaintext body |
| `has_attachments` | Attachment presence indicator |
| `thread_key` | Optional normalized subject/reference grouping hint; not a unique identity |
| `classification` | Validated label or NULL |
| `summary` | Local model summary or NULL |
| `draft` | Proposed reply or NULL |
| `status` | State from the documented state machine |
| `reason` | Deterministic or processing reason |
| `created_at`, `updated_at` | Local record timestamps |

### Identity and deduplication

The primary ingestion identity is the tuple `(mailbox_key, uidvalidity, uid)`. IMAP UIDs are only unique within a mailbox and a UIDVALIDITY epoch. A UIDVALIDITY change means the client must not assume old UIDs identify the same messages.

Message-ID is useful as a secondary correlation key, but it may be absent, duplicated, malformed or copied by mailing lists. Do not make it the sole primary key.

## mailbox_sync

Stores the last successful synchronization metadata per mailbox/folder:
- mailbox key;
- folder name;
- last observed UIDVALIDITY;
- last successful UID / checkpoint;
- last successful poll timestamp.

The implementation must still handle expunges and UIDVALIDITY changes safely.

## message_events

Append-only audit history:
- event id;
- message local id;
- event timestamp;
- event type;
- previous and next state;
- reason / actor;
- optional delivery attempt identifier.

Do not store credentials or full message bodies in this table.

## Delivery attempt metadata

Track SMTP attempt state separately from the message's current state, either in a compact `delivery_attempts` table or equivalent explicit columns. Record:
- attempt identifier;
- approved payload fingerprint;
- started timestamp;
- SMTP result / error class;
- completion timestamp;
- whether outcome is known or uncertain.

This is needed because a network interruption can happen after the SMTP server accepts a message but before the client records success.

## Data retention

- Store only the body content needed for classification and review; truncate to a documented limit.
- Avoid persisting raw MIME and attachment bytes in v1.
- Keep operational event history sufficient to explain decisions.
- Provide a manual local backup procedure for the SQLite file.
- Never commit a live database, mailbox export, email sample or credential file.
