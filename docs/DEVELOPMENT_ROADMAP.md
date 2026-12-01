# Development Roadmap

## Current phase: documentation and design

No application code is part of the current milestone. Resolve the product and safety decisions before implementation.

## Phase 0 — Documentation baseline

- [x] Product requirements
- [x] System architecture
- [x] Agent framework evaluation
- [x] State machine
- [x] Data model
- [x] Security model
- [x] Local model strategy
- [x] Development roadmap
- [ ] Review unresolved decisions with the operator
- [ ] Define measurable acceptance tests

## Phase 1 — Mailbox ingestion

- Connect to one IMAP mailbox.
- Fetch headers and bounded plaintext.
- Detect attachments without parsing them.
- Implement UIDVALIDITY-aware deduplication.
- Persist messages and sync checkpoints.
- Provide dry-run and inspectable logs.

Exit condition: repeated polling does not duplicate messages; mailbox or parsing failures remain visible.

## Phase 2 — Deterministic triage

- Define explicit, configurable rules.
- Add conservative sender/newsletter handling.
- Record every rule match and reason.
- Keep ambiguous messages in review.
- Build a labelled test set and measure precision.

Exit condition: demonstrate the deterministic-resolution target without unacceptable false-positive archival.

## Phase 3 — Local model

- Install and configure Ollama locally.
- Benchmark candidate quantized models on target hardware.
- Add structured classification.
- Validate output schema and allowed labels.
- Add local reply drafting for eligible messages.

Exit condition: no network inference calls; acceptable quality, latency and memory.

## Phase 4 — Terminal approval and SMTP

- Show original message, summary and draft.
- Implement approve, edit, skip, view and quit.
- Bind approval to the exact payload.
- Add SMTP delivery and delivery-attempt tracking.
- Add ambiguous-delivery reconciliation.

Exit condition: tests prove no send is possible without explicit approval.

## Phase 5 — Daily-driver hardening

- Add scheduled batch invocation.
- Test crashes, timeouts, malformed messages and disk errors.
- Add backup/restore instructions.
- Review audit output and retention.
- Run a supervised pilot before enabling mailbox archival.

Exit condition: one week of supervised use with no silent drops or unauthorized sends.

## Change control

Any new framework, cloud service, channel, background process or external action requires a written decision explaining:
- the unmet requirement;
- why the existing design is insufficient;
- cost and operational burden;
- security and privacy impact;
- testing and rollback plan.
