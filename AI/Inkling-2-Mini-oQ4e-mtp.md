# Inkling-2-Mini-oQ4e-mtp

*The `reviewer` agent model — a small reasoning model.*
*Selected as a Hugging Face-trending model; see [[oMLX-Server]].*
*Deliberately not pinned in oMLX: pinning it would consume engine-pool headroom the unpinned models need on demand — see the budget note in [[oMLX]]. Do not re-pin.*
*Server-side settings read from [[oMLX]].*

## Basic Settings

| Setting | Value |
| --- | --- |
| Model Alias | Inkling-2-Mini-oQ4e-mtp |
| Model Type | Autodetect |
| TTL (Seconds) | Default (1800) |
| Pinned | Off |
| Enable Thinking | On |

## Generation Defaults

| Setting               | Value   |
| --------------------- | ------- |
| Native Context Window | 1048576 |
| Context Window        | 131072  |
| Max Tokens            | 16384   |
| Temperature           | 1       |
| Top P                 | Default |
| Top K                 | Default |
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
| MoE Expert Offload | Off |
| KV cache compression | On |
| Format | Affine8 |

## Advanced Settings

| Setting                  | Value    |
| ------------------------ | -------- |
| Use external engine      | Off      |
| Trust Remote Code        | Off      |
| Thinking Budget          | On 16384 |
| GPU Power Limit          | Off      |
| Limit Tool Result Tokens | On 12288 |
| Guided Grammar           | Off      |
| Reasoning Parser         | None     |
| Chat Template Kwargs     | None     |
| LoRA Adapter             | None     |

## Experimental Features

| Setting | Value |
| --- | --- |
| LoopCD | Off |
| SpecPrefill | Off |

## OpenCode

*Client-side values from the main-project `opencode.json`; see [[OpenCode-Setup]].*

| Property | Value |
| --- | --- |
| Client context limit | 131072 |
| Client output limit | 16384 |
| Tools | Yes |
| Image input | Yes |
| Reasoning | Supported (toggle; effort: none, minimal, low, medium, high, xhigh, max) |
| Default effort | low |

Used by OpenCode agents: `reviewer`.

Verified directly against oMLX: thinking cannot be disabled per request for this model. `none` still produces genuine `reasoning_content` (content-checked), and `chat_template_kwargs: {enable_thinking: false}` does not disable it either. oMLX's options list for this model is low→max; `none` and `minimal` are accepted but do not map to thinking-off. The ladder scales on average — `minimal` through `xhigh` lengthen reasoning — but per-request variance is high: the same level can produce very different reasoning lengths across runs. No routed agent uses `none`; `reviewer` uses `low`.
