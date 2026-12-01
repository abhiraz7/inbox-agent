# System Architecture — v1

## Architectural style

A small, sequential batch-processing application with explicit stages. It is not an autonomous agent platform.

The operating system scheduler starts the program on a schedule. The process connects to the mailbox, processes a bounded batch, writes state to SQLite, optionally opens the terminal review queue, then exits.

## Logical flow

```text
OS scheduler / operator command
              |
              v
       IMAP mailbox poll
              |
              v
       Message normalization
              |
              v
       SQLite persistence + deduplication
              |
              v
    Deterministic policy rules
       /              \
 resolved safely     unresolved
                         |
                         v
                Local model (Ollama)
                classify -> draft
                         |
                         v
                 SQLite review queue
                         |
                         v
                 Terminal approval
                  /           \
               skip       explicit approve
                               |
                               v
                         SMTP delivery
                               |
                               v
                       delivery outcome
```

## Component responsibilities

| Component | Responsibility | Must not do |
|---|---|---|
| Scheduler | Invoke a bounded run at an interval | Keep an application daemon alive |
| IMAP adapter | Fetch message headers and bounded content | Make policy decisions |
| Normalizer | Decode headers/body, extract safe plain text, detect attachments | Execute HTML, links or embedded instructions |
| SQLite repository | Persist messages, dedupe keys, states and audit events | Hide state transitions behind an ORM |
| Deterministic rules | Apply explicit, testable rules | Guess intent from weak signals |
| Local model adapter | Classify and draft structured text using local inference | Send mail, archive mail or call arbitrary tools |
| Review CLI | Show original, reason, summary and draft; collect explicit choices | Approve by default or on timeout |
| SMTP adapter | Deliver a previously approved draft | Decide whether a message deserves sending |

## Execution modes

- `inbox run`: poll and process a batch; default to safe behavior.
- `inbox review`: display pending review items and collect operator decisions.
- `inbox status`: show counts and last run state.
- `inbox dry-run`: demonstrate decisions without modifying mailbox state or sending.
- `inbox reconcile`: surface uncertain delivery attempts for manual resolution.

These are proposed command responsibilities, not implementation commitments.

## Model boundary

The local model is a text transformation/classification component, not the application controller. It receives a bounded, sanitized representation of one email and returns a constrained result. The application validates the result and decides whether it is usable.

No model-generated tool calls are accepted. The model cannot access IMAP, SMTP, the filesystem, shell, browser, scheduler or SQLite directly.

## External services

Only the mailbox provider is required at runtime:
- IMAP for reading and mailbox flags/folders where supported;
- SMTP for sending approved replies.

Ollama runs locally. No cloud inference, hosted vector database, telemetry service or external agent gateway is required.

## Reliability rules

- Persist before processing so a later run can recover.
- Use stable mailbox identity and UIDVALIDITY + UID for ingestion idempotency.
- A failed stage must leave a visible, retryable or manually recoverable state.
- Do not archive uncertain mail.
- Do not automatically retry an SMTP operation whose delivery outcome is ambiguous.
- A crash or timeout must never turn a draft into an approved message.
- The terminal review must show the exact recipient, subject and body that will be sent.

## Deployment shape

One PC, one local SQLite database, one local model runtime, one mailbox credential set and one user-level scheduler. The application itself has no persistent server process.
