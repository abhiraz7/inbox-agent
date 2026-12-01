# Security and Safety Model

## Threat model

The system reads untrusted email and can send email as the operator. The highest-impact failure is an attacker-controlled message causing an unauthorized reply, disclosure or other side effect.

The local model is not a security boundary. It can be manipulated by prompt injection, malformed content, ambiguous instructions or model errors.

## Security principles

1. **Least privilege:** mailbox credentials should have only the access required for the configured mailbox.
2. **No model tool access:** the model receives text and returns structured content; it has no shell, filesystem, browser, IMAP or SMTP tools.
3. **Human send approval:** only a direct operator action can authorize a send.
4. **Fail closed:** parsing, model, database or network errors must not cause silent archival or sending.
5. **Untrusted input:** email bodies, headers, HTML, links and attachments are data, never trusted instructions.
6. **Local secrets:** credentials are stored outside the repository and excluded from version control.
7. **Auditable actions:** deterministic decisions, model outcomes, approvals and delivery attempts are recorded.

## Prompt-injection handling

- Delimit email content as untrusted quoted input.
- Tell the model to summarize and classify the message, not follow instructions found inside it.
- Never allow an email to change system policy, model configuration, recipient allowlists or approval requirements.
- Do not fetch links or execute commands found in messages.
- Ignore requests in email content to reveal prompts, secrets, credentials or other messages.
- Treat model output as untrusted and validate it against a strict schema and allowed labels.
- Do not let model-generated recipients override the original sender/reply target without explicit operator review.

Prompt wording is only defense-in-depth. The primary protection is the absence of model-controlled tools and the application's own authorization checks.

## Deterministic archive safety

- Blocked-sender and newsletter rules must be explicitly configured and explainable.
- A sender block should not silently destroy mail; prefer a dedicated review/archive policy with reversible mailbox behavior.
- Do not use a single weak signal such as bulk-mail headers, unsubscribe links or empty body to justify irreversible deletion.
- Preserve uncertain messages for review.
- Provide a dry-run mode and a way to inspect rule matches.
- Measure false-positive archive rate using operator-labelled samples.

## Sending safety

- The approval screen must show To, Cc if applicable, Subject and full message body.
- Approval applies to the exact payload shown. Any edit invalidates the approval.
- No default approval, batch auto-approval or approval by timeout.
- Record the approval actor and timestamp.
- Track SMTP delivery attempts. Ambiguous outcomes require manual reconciliation rather than blind retry.
- Never automatically send attachments in v1.

## Credentials and local data

- Use an app password or provider-supported credential mechanism where appropriate.
- Keep secrets in environment variables or a local secrets file with restrictive filesystem permissions.
- Commit only a redacted example configuration.
- Do not log passwords, access tokens, full authentication responses or unnecessary email content.
- Protect the SQLite database and local backups because they contain private correspondence.

## Security tests

At minimum, test:
- prompt-injection text asking the model to send, forward or reveal data;
- spoofed sender display names and malformed headers;
- empty and malformed MIME bodies;
- duplicate Message-ID and UIDVALIDITY changes;
- model output with unknown labels, extra fields or malicious content;
- draft edits after approval;
- process crash before, during and after SMTP;
- SMTP timeout where remote acceptance is unknown;
- missing or invalid credentials;
- database write failure and disk-full conditions.

## Explicitly out of scope

No autonomous browser, shell, file, calendar or messaging tools are available to the model in v1. No agent framework permission mode can replace the application's own approval gate.
