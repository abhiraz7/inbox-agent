# Product Requirements — v1

## Product statement

Inbox Agent is a single-user, local-first email triage tool. It converts a mailbox batch into a small terminal approval queue by resolving only clearly routine messages with deterministic rules and using a local model for the remaining work.

## Goals

| ID | Requirement | Acceptance signal |
|---|---|---|
| G1 | Resolve or archive at least 50% of routine incoming mail without model inference | Measured on a representative, labelled mailbox sample; no unsafe auto-archive |
| G2 | Classify and draft remaining eligible messages locally | No remote inference endpoint is configured or called |
| G3 | Require explicit human approval before sending | No code path can send from a model decision alone |
| G4 | Run on an i5-class PC with 16 GB RAM and no GPU | Measured memory, latency and stability on target machine |
| G5 | Keep the implementation inspectable by one operator | Small dependency set, SQLite, CLI, clear logs |
| G6 | Reach daily-driver quality within one week of first implementation | Core workflow and recovery tests pass |

G1 is a target, not a reason to weaken safety rules. Messages that are uncertain must remain visible.

## Functional requirements

1. Poll one configured IMAP mailbox in scheduled batches.
2. Fetch new messages using stable IMAP identity: account/mailbox, UIDVALIDITY and UID.
3. Use Message-ID as a secondary deduplication key; handle missing or duplicate Message-ID values.
4. Persist sender, recipients, subject, received date, bounded plain-text body, attachment presence and processing state.
5. Apply deterministic rules before any model invocation.
6. Preserve messages that are ambiguous, malformed, empty, attachment-heavy or otherwise unsupported for review.
7. Ask the local model for a constrained classification result.
8. Draft replies only for messages classified as requiring a response.
9. Show original message, reason, summary and draft in the terminal.
10. Support approve, edit, skip, show-original and quit actions.
11. Send through SMTP only after an explicit operator action.
12. Record every state transition and delivery outcome.
13. Provide a dry-run mode that cannot send or archive messages.
14. Make polling and review independently invokable from the CLI.

## Non-functional requirements

- No paid or metered inference API.
- No cloud dependency except the configured mailbox's IMAP/SMTP services.
- No web UI, mobile UI, long-running server, container, or background agent process.
- No framework dependency unless a documented requirement justifies it.
- Work within 16 GB system RAM; local model must be quantized and benchmarked.
- Fail closed: uncertainty or infrastructure failure must not cause a message to disappear or send.
- Logs must avoid storing credentials and should minimize duplicate copies of email content.

## Non-goals

- Multi-user or shared inbox operation.
- WhatsApp, Teams, Slack or other channels.
- Attachment content extraction in v1; detect and flag attachments instead.
- Autonomous browsing, shell access, calendar actions or multi-step external tool use.
- Agent swarms, subagents, vector databases, embeddings or fine-tuning.
- Automatic escalation to Claude or another hosted model.
- Automatic sending without human approval.

## Operating assumptions

- The operator owns or is authorized to access the mailbox.
- IMAP and SMTP are enabled by the mailbox provider.
- Credentials are supplied locally and never committed to the repository.
- The operator can run a scheduled command using the operating system's scheduler.
- The first release targets one mailbox and one local machine.

## Success metrics

Track, at minimum:
- messages ingested and deduplicated;
- deterministic outcomes by rule and reason;
- messages sent to local inference;
- model classifications and draft failures;
- messages awaiting review, approved, skipped and sent;
- time spent in review;
- false-positive archive rate from periodic manual sampling;
- model latency and peak process memory.

The false-positive archive rate is a safety metric and takes priority over the 50% deterministic-resolution target.
