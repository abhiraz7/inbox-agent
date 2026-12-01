# Local Model Strategy

## Objective

Select a small local model that can classify email and draft concise replies on an i5-class CPU with 16 GB system RAM and no dedicated GPU.

The application must not depend on a specific model vendor or agent framework. The model is replaceable behind a narrow local inference adapter.

## Initial candidate

Start by benchmarking a 3B–4B parameter instruct model in a 4-bit quantization through Ollama. Qwen 3 4B is a candidate, not a final commitment. Compare it against a smaller Qwen 2.5 instruct model only if it provides a useful quality or speed baseline.

Do not select a model from parameter count alone. Quantization format, runtime overhead, context length, prompt size and CPU generation speed affect actual memory and latency.

## Workload separation

The model has two bounded jobs:

1. **Classification:** return one allowed category, confidence/rationale fields if useful, whether a reply is needed, a short summary and flags such as attachment/uncertainty.
2. **Drafting:** produce a concise reply based on the message and limited supplied context. Drafting is skipped when the message does not need a response.

No open-ended planning or tool-use loop is required.

## Benchmark method

Create a small, manually reviewed evaluation set from redacted or synthetic messages covering:
- routine notifications;
- newsletters and marketing;
- personal and work requests;
- urgent or time-sensitive mail;
- spam and phishing-like messages;
- messages with missing or ambiguous context;
- prompt-injection attempts;
- empty bodies and attachment-bearing messages.

For each candidate, measure:
- classification accuracy by category;
- false-positive rate for automatic resolution/archive;
- recall of messages that require a reply;
- quality and factual faithfulness of drafts;
- invalid structured-output rate;
- median and p95 latency;
- peak resident memory;
- cold-start time.

## Selection rule

Safety and correctness outrank speed. A model that incorrectly resolves important messages is not acceptable even if it is faster.

Use deterministic rules for the routine majority. Use the model only on unresolved messages. If the local model is unavailable or output validation fails, leave the message pending for review.

## Runtime constraints

- Ollama listens locally; no remote model provider is configured.
- Do not expose the Ollama endpoint to the public network.
- Keep prompts and email bodies bounded.
- Avoid unnecessarily large context windows on a 16 GB machine.
- Do not load multiple large models concurrently.
- Record model name, quantization and runtime version in evaluation notes.

## Claude's role

Claude Pro may be used interactively by the operator to review architecture, analyze difficult examples or help debug. It is not a fallback inference route in the application. There is no automatic cloud escalation.

## Open questions for the benchmark

- Exact i5 generation and core count.
- Operating system and available free RAM.
- Typical email body length and daily message volume.
- Whether the model can consistently emit schema-valid output at acceptable latency.
