# Inkling-2-Mini-oQ4e-mtp

*The `reviewer` and `debugger` agent model — a small reasoning model with a 16-step budget.*
*Selected as a Hugging Face-trending model; see [[oMLX-Server]].*
*Server-side settings read from [[oMLX]].*

## Basic Settings

| Setting | Value |
| --- | --- |
| Model Alias | Inkling-2-Mini-oQ4e-mtp |
| Model Type | Autodetect |
| TTL (Seconds) | 300 |
| Enable Thinking | On |

## Generation Defaults

| Setting | Value |
| --- | --- |
| Context Window | 131072 |
| Max Tokens | 16384 |
| Temperature | 1 |
| Top P | Default |
| Top K | Default |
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
| Client context limit | 65536 |
| Client output limit | 8192 |
| Tools | Yes |
| Image input | Yes |
| Reasoning | Supported (no toggle or effort levels) |
| Default effort | low |

Used by OpenCode agents: `reviewer` and `debugger` (16 steps each).

*The server allows 16384 max tokens and a 131072 context window; OpenCode caps client output at 8192 and client context at 65536.*
