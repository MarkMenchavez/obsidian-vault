# gemma-4-31B-it-oQ8e-mtp

*The `scribe` agent's model — gemma used for writing tasks, with thinking enabled (16384-token budget).*
*Selected on oMLX's recommendation as the "smarter, but slower" option; see [[oMLX-Server]].*
*Served at its native context window: the scribe reads whole repositories to document them, which needs more than 131072 — see [[oMLX-Server]].*
*Server-side settings read from [[oMLX]].*

## Basic Settings

| Setting | Value |
| --- | --- |
| Model Alias | gemma-4-31B-it-oQ8e-mtp |
| Model Type | Autodetect |
| TTL (Seconds) | Default (1800) |
| Pinned | Off |
| Enable Thinking | On |

## Generation Defaults

| Setting               | Value   |
| --------------------- | ------- |
| Native Context Window | 262144  |
| Context Window        | 262144  |
| Max Tokens            | 32768   |
| Temperature           | 1       |
| Top P                 | 0.95    |
| Top K                 | 64      |
| Min P                 | Default |
| Repetition Penalty    | Default |
| Presence Penalty      | Default |
| Force Sampling        | Off     |

## Acceleration

| Setting | Value |
| --- | --- |
| Lightning MTP | On |
| Adaptive max depth | Model default |
| DFlash | Off |
| VLM MTP | Off |

## Memory Saving

| Setting | Value |
| --- | --- |
| KV cache compression | On |
| Format | Affine8 |

## Advanced Settings

| Setting | Value |
| --- | --- |
| Use external engine | Off |
| Trust Remote Code | Off |
| Thinking Budget | On 16384 |
| GPU Power Limit | Off |
| Limit Tool Result Tokens | On 12288 |
| Guided Grammar | Off |
| Reasoning Parser | gemma_4 |
| Chat Template Kwargs | None |
| LoRA Adapter | None |

## Experimental Features

| Setting | Value |
| --- | --- |
| SpecPrefill | Off |

## OpenCode

*Client-side values from the main-project `opencode.json`; see [[OpenCode-Setup]].*

| Property | Value |
| --- | --- |
| Client context limit | 262144 |
| Client output limit | 32768 |
| Tools | Yes |
| Image input | Yes |
| Reasoning | Supported, toggle only (`#off` variant) |
| Effort levels | — |

Used by OpenCode agents: `scribe` (base model, thinking on). The `#off` variant — `chat_template_kwargs: {enable_thinking: false}` — is defined but unused; like Qwen3.6, it must be explicit because `toggle: true` builds no variants for the `openai-compatible` package. Verified directly against oMLX: the base model thinks; `enable_thinking: false` disables thinking; oMLX additionally maps `reasoning_effort: off` to thinking-off, though the client declares no effort levels for this model.

Loading note: gemma loads on demand via oMLX preflight eviction — with Qwen4 unpinned, a `scribe` request evicts the unpinned residents (Qwen4, Inkling) and loads gemma; the next Qwen4 request evicts gemma back out. Verified end-to-end; pinned models (Qwen3.6) are never evicted. See the budget note in [[oMLX]].

*Reasoning off is offered as an `off` variant that sends `chat_template_kwargs: {enable_thinking: false}` per request.*
