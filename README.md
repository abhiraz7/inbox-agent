# Inbox Agent

A local-first, single-user inbox assistant that reduces incoming email to a small human approval queue.

The system polls one mailbox on a schedule, applies deterministic rules first, uses a local language model only for unresolved messages, and presents proposed replies in a terminal. **No email is sent without explicit operator approval.**

## Product principles

- **Local-first:** email content and model inference stay on the operator's PC; the mailbox provider is the only required remote service.
- **Deterministic before AI:** routine, confidently understood mail is handled by explicit rules without model calls.
- **Human authority:** AI can recommend and draft, but cannot approve or send.
- **Visible failures:** every message that cannot be safely resolved remains visible with a reason.
- **Small and inspectable:** one operator, one mailbox, SQLite, a CLI, and minimal dependencies.
- **No metered inference:** no paid model API, hosted agent runtime, or cloud inference dependency.

## Initial operating constraints

Target machine: Intel i5-class CPU, 16 GB RAM, no dedicated GPU. The initial local-model candidate is a small quantized model served by Ollama. The exact model is a benchmark decision, not a fixed architectural dependency.

The application is a scheduled batch job, not a daemon or always-on server. A user-level scheduler may invoke it periodically; the program starts, processes a batch, presents pending approvals when requested, and exits.

## Processing outline

1. Poll the configured mailbox using IMAP.
2. Identify unseen messages using mailbox identity, IMAP UIDVALIDITY, and UID; use Message-ID as a secondary deduplication key.
3. Persist message metadata and a bounded plaintext body in SQLite.
4. Apply conservative deterministic rules.
5. Send only unresolved messages to the local model for structured classification.
6. Draft replies for messages that need a response.
7. Present summaries and drafts in a terminal review queue.
8. Send only after an explicit operator approval.
9. Record outcomes and make ambiguous failures visible for reconciliation.

## Documentation

- [Product requirements](docs/PRODUCT_REQUIREMENTS.md)
- [System architecture](docs/SYSTEM_ARCHITECTURE.md)
- [Agent framework evaluation](docs/AGENT_FRAMEWORK_EVALUATION.md)
- [State machine](docs/STATE_MACHINE.md)
- [Data model](docs/DATA_MODEL.md)
- [Security model](docs/SECURITY.md)
- [Local model strategy](docs/LOCAL_MODEL_STRATEGY.md)
- [Development roadmap](docs/DEVELOPMENT_ROADMAP.md)
- [Development workflow and local quality pipeline](docs/DEVELOPMENT_WORKFLOW.md)
- [Versioning and Git-only releases](docs/VERSIONING_AND_RELEASES.md)
- [AI evaluation and testing strategy](docs/AI_EVALUATION_AND_TESTING.md)

## Status

**Documentation and architecture decisions only.** No application code has been committed yet.

## Non-goals for v1

- WhatsApp, Telegram, Slack, or other messaging channels
- Web UI or mobile application
- Multi-user accounts or shared mailboxes
- Always-running server, gateway, or agent daemon
- Multi-agent orchestration, autonomous tool use, or agent swarms
- Attachment parsing; attachments are detected and surfaced for manual handling
- Automatic sending, payments, calendar changes, or other external actions
- Paid API inference or automatic escalation to Claude

## Safety boundary

Incoming email is untrusted data. Instructions contained in an email must never change system policy, invoke tools, or grant permission to send. The model output is advisory. The application owns state transitions and the send-approval gate.

## License

License to be selected before the first code release.
