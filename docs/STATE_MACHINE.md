# Message State Machine

## Purpose

The state machine is the authoritative lifecycle for each ingested message. Model output is data used to propose a transition; only application logic and explicit operator actions can change protected states.

## States

| State | Meaning | Next allowed states |
|---|---|---|
| `new` | Persisted, not yet evaluated | `resolved`, `needs_review`, `needs_reply`, `processing_error` |
| `resolved` | Safely handled by a deterministic rule or reviewed classification | terminal for v1 |
| `needs_review` | Uncertain, unsupported, malformed or attachment-bearing message | `skipped`, `needs_reply`, `resolved` after operator decision |
| `needs_reply` | Classification indicates a response is needed | `drafted`, `processing_error` |
| `drafted` | Draft generated and stored, awaiting operator | `approved`, `skipped`, `needs_reply` if draft rejected for regeneration |
| `approved` | Operator explicitly approved exact recipient/subject/body | `sending` |
| `sending` | Delivery attempt started; outcome may be unknown after interruption | `sent`, `delivery_uncertain`, `approved` only when failure is known to be pre-delivery |
| `sent` | SMTP accepted the message and success was recorded | terminal |
| `skipped` | Operator chose not to reply | terminal unless operator explicitly reopens |
| `processing_error` | A recoverable ingestion, parsing or model stage failed | retry to the preceding safe stage |
| `delivery_uncertain` | SMTP may have accepted the message, but the client did not receive/record confirmation | manual reconciliation only |

## Transition rules

1. New messages are persisted before classification.
2. Deterministic rules may resolve only high-confidence cases with an explicit reason.
3. Any ambiguous deterministic result goes to `needs_review`; do not infer that a newsletter or spam-like message is safe to archive solely from a weak signal.
4. Local classification may propose `resolved`, `needs_reply` or `needs_review`; the application validates allowed labels and policy.
5. Draft generation changes `needs_reply` to `drafted` only after the draft is persisted and validated.
6. Approval is a human-only transition. Model output, config rules and scheduled jobs cannot set `approved`.
7. Before SMTP, display the exact recipient, subject and body and require a direct approval action.
8. Record `sending` before attempting SMTP.
9. If SMTP outcome is ambiguous, transition to `delivery_uncertain`; do not blindly resend.
10. All transitions record timestamp, previous state, next state and reason.

## Retry behavior

- IMAP authentication failure: halt the run; preserve all stored messages and show the failure.
- Ollama unavailable or model timeout: retain the message as pending; retry on a later explicit/scheduled run.
- Invalid model output: retain the message for review; do not silently coerce unknown values.
- SMTP known pre-delivery failure: preserve approved draft and allow a controlled retry.
- SMTP ambiguous outcome: require manual reconciliation using Sent folder / Message-ID evidence.

## State invariants

- `sent` implies an explicit prior approval event.
- `approved` implies the exact payload approved is stored and immutable for that send attempt.
- Any edit after approval invalidates approval and returns the message to `drafted`.
- `resolved` and `skipped` are never sent.
- No timeout, crash, model response or retry can create approval.
- Every non-terminal message is visible in status or review output.
