# gemma-4-31B-it-oQ8e-mtp

*The `scribe` agent's model — non-reasoning gemma used for writing tasks.*
*Selected on oMLX's recommendation as the "smarter, but slower" option; see [[oMLX-Server]].*
*Server-side settings read from [[oMLX]].*

## Basic Settings

| Setting | Value |
| --- | --- |
| Model Alias | gemma-4-31B-it-oQ8e-mtp |
| Model Type | Autodetect |
| TTL (Seconds) | 300 |
| Enable Thinking | On |

## Generation Defaults

| Setting | Value |
| --- | --- |
| Context Window | 131072 |
| Max Tokens | 32768 |
| Temperature | 1 |
| Top P | 0.95 |
| Top K | 64 |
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
| Reasoning Parser | qemma4 |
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
| Client context limit | 131072 |
| Client output limit | 32768 |
| Tools | Yes |
| Image input | Yes |
| Reasoning | Supported, toggleable |
| Effort levels | — |

Used by OpenCode agents: `scribe`.
