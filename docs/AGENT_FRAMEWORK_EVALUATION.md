# Agent Framework Evaluation

## Decision

**Do not adopt an agent framework in v1.** Use a conventional, explicit application pipeline and call the local model through Ollama's local interface for two bounded tasks: classification and reply drafting.

This is an intentional architecture choice, not a rejection of agent frameworks. The current product does not need an autonomous agent loop, tool selection, memory, planning, multi-agent coordination, or a persistent gateway. It needs predictable message processing and a human-controlled send operation.

## What the candidates actually are

| Candidate | What it is | Fit for this product |
|---|---|---|
| OpenClaw | A full local assistant platform with a long-running Gateway, agent runtime, sessions, tools, channels, plugins and scheduling | Too broad for v1; useful to study later for channel integration, tool policy, session lifecycle and agent runtime design |
| Muse | The name is used for Meta's Muse models/Model API and for the Muse coding-agent runtime integration in OpenClaw; these are not the same thing | Not a local inference option. The Meta Model API is a hosted model service; the OpenClaw Muse runtime is a coding-agent harness with its own execution and approval model |
| Claude Agent SDK | Anthropic's SDK for building agents using Claude's model and tool loop | Not suitable for the v1 runtime because inference is remote; useful to study as an example of a managed agent loop |
| Claude Code | Anthropic's coding agent for developer workflows | Use manually during development for documentation review, architecture critique and debugging; do not embed it into the inbox runtime |
| Ollama | Local model runner exposing a local inference interface | Suitable inference backend for the constrained local classification and drafting tasks; it is not an agent framework |
| Plain Python | Explicit orchestration, deterministic rules, persistence and review flow | Best fit for v1 because every state transition and external side effect remains visible and testable |

## Why OpenClaw is not the v1 application framework

OpenClaw is designed to be a general-purpose assistant platform. Its documented architecture centers on a Gateway process that owns agent runs, tools, sessions, channel connections and automation. That conflicts with the v1 constraints:

- the application must be a scheduled batch process, not a persistent Gateway;
- only one mailbox and a terminal approval queue are required;
- no messaging channels or web UI are in scope;
- the send gate must be enforced by a small, inspectable application path;
- the product does not need general-purpose shell, browser or messaging tools.

We should study OpenClaw's documented concepts without importing its runtime: tool permissions, approval surfaces, session isolation, plugin boundaries, auditability and failure handling. Reconsider integration only if product scope later changes to multiple channels or a general assistant.

## Why Muse is not selected

The term needs precision:

1. **Meta Muse models / Model API:** hosted inference, therefore outside the zero-marginal-cost and no-cloud-inference constraints.
2. **OpenClaw's Muse runtime plugin:** a native coding-agent harness that delegates execution to the Muse executable. It is not a lightweight local-model adapter for our inbox workflow.

Neither is needed for the v1 processing pipeline. Do not add Muse as a dependency merely because it appears alongside OpenClaw in agent-runtime discussions.

## How to use Claude Pro

Claude Pro is a developer productivity tool, not a runtime dependency for Inbox Agent.

Use it manually for:
- reviewing product and architecture documents;
- comparing design alternatives;
- explaining unfamiliar agent and evaluation concepts;
- reviewing test plans and failure scenarios;
- debugging difficult issues when local tools are insufficient.

Claude's current help documentation says Claude Agent SDK and `claude -p` can, in supported sign-in modes, draw from a Claude plan's subscription limits; that is distinct from ordinary API-key billing. However, this project explicitly excludes cloud inference and requires the inbox workflow to work without Claude being available. Therefore use Claude Pro interactively as a developer tool, not as a runtime fallback. Do not automate browser sessions, extract subscription tokens, or build a product that intermediates Claude credentials. Check Anthropic's current plan and legal documentation before using subscription authentication in any separate personal automation.

## Reconsideration criteria

Re-evaluate a framework only when a concrete requirement appears that the plain pipeline cannot satisfy economically or safely. Examples:

- multiple communication channels with shared routing and session management;
- several independent tools that require a reusable tool-execution lifecycle;
- durable, multi-step tasks that must pause and resume;
- explicit need for agent-to-agent delegation.

Any proposal must document the new requirement, operational cost, additional dependencies, security boundary and measurable benefit.

## Learning objectives

This project should teach the underlying concepts without hiding them behind a framework:

- ingestion and idempotency;
- deterministic policy before probabilistic inference;
- structured model output and schema validation;
- prompt-injection resistance;
- human-in-the-loop approvals;
- state machines and recovery;
- audit logs and observability;
- evaluation datasets, false-positive analysis and regression testing;
- model latency, memory and quality trade-offs.

## References

- OpenClaw agent runtime architecture: https://docs.openclaw.ai/agent-runtime-architecture
- OpenClaw Muse runtime plugin: https://docs.openclaw.ai/plugins/muse
- Meta Model API agent frameworks: https://dev.meta.ai/docs/agent-frameworks
- Claude Agent SDK: https://docs.anthropic.com/en/docs/agents-and-tools/claude-agent-sdk/overview
- Claude Agent SDK with Claude plans: https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan\n- Claude Pro pricing and plan details: https://claude.com/pricing
- Anthropic Claude Code legal and authentication guidance: https://code.claude.com/docs/en/legal-and-compliance
