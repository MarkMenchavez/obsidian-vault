# Qwen3.6-35B-A3B-oQ4e-mtp

*The fast-work model — handles `general`, `explore`, and the background agents (`title`, `summary`, `compaction`).*
*Selected on oMLX's recommendation as the "faster, but less capable" option; see [[oMLX-Server]].*
*Used for fast AI work only — the smaller Thinking Budget and Limit Tool Result Tokens are intentional.*
*Server-side settings read from [[oMLX]].*

## Basic Settings

| Setting | Value |
| --- | --- |
| Model Alias | Qwen3.6-35B-A3B-oQ4e-mtp |
| Model Type | Autodetect |
| TTL (Seconds) | Default (1800) |
| Pinned | On |
| Enable Thinking | On |

## Generation Defaults

| Setting | Value |
| --- | --- |
| Native Context Window | 262144 |
| Context Window | 131072 |
| Max Tokens | 16384 |
| Temperature | 0.7 |
| Top P | 0.95 |
| Top K | 20 |
| Min P | Default |
| Repetition Penalty | Default |
| Presence Penalty | Default |
| Force Sampling | Off |

## Acceleration

| Setting | Value |
| --- | --- |
| Lightning MTP | On |
| Adaptive max depth | Model default |
| DFlash | Off |
| VLM MTP | Off |
| INT8 Activation Prefill | On |
| Minimum Prompt Tokens | 128 |

## Memory Saving

| Setting | Value |
| --- | --- |
| MoE Expert Offload | Off |
| KV cache compression | On |
| Format | Affine8 |

## Advanced Settings

| Setting | Value |
| --- | --- |
| Use external engine | Off |
| Trust Remote Code | Off |
| Thinking Budget | On - 4096 |
| GPU Power Limit | Off |
| Limit Tool Result Tokens | On - 8192 |
| Guided Grammar | Off |
| Reasoning Parser | qwen_3 |
| Chat Template Kwargs | None |
| LoRA Adapter | None |

## Experimental Features

| Setting | Value |
| --- | --- |
| Qwen ANE Prompt Processing | Off |
| Tune ANE Split | None |
| SpecPrefill | Off |

## OpenCode

*Client-side values from the main-project `opencode.json`; see [[OpenCode-Setup]].*

| Property | Value |
| --- | --- |
| Client context limit | 131072 |
| Client output limit | 16384 |
| Tools | Yes |
| Image input | Yes |
| Reasoning | Supported, toggleable |
| Effort levels | low, medium, high |
| Default effort | low |

Used by OpenCode agents: `general` and `explore` (low, 12 steps), `title` (2 steps), `summary` (4 steps), and `compaction` (4 steps) — the latter three turn thinking off with `reasoning_effort: none` plus `chat_template_kwargs: {enable_thinking: false}` in the request body.

*Max tokens 16384 kept deliberately — compaction summaries observed in session history stay far below the cap, and OpenCode shortens over-long histories on the input side. Revisit only if a summary is ever truncated (`finish_reason: length`): raise the client `limit.output` and the server max tokens together — raising the server alone has no effect, since OpenCode sends its own limit.*
