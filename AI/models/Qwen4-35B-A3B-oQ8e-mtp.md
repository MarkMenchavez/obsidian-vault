# Qwen4-35B-A3B-oQ8e-mtp

*The default model and main workhorse — handles `plan`, `build`, `architect`, and `debugger`.*
*Selected from the Hugging Face-trending Qwen4-35B-A3B family; see [[oMLX-Server]].*
*Server-side settings read from [[oMLX]].*

## Basic Settings

| Setting | Value |
| --- | --- |
| Model Alias | Qwen4-35B-A3B-oQ8e-mtp |
| Model Type | Autodetect |
| TTL (Seconds) | Default (1800) |
| Pinned | Off |
| Enable Thinking | On |

Unpinned deliberately (was pinned): oMLX evicts unpinned models under memory pressure, so an unpinned Qwen4 lets gemma (`scribe`) load on demand — see the budget note in [[oMLX]].

## Generation Defaults

| Setting | Value |
| --- | --- |
| Native Context Window | 1048576 |
| Context Window | 262144 |
| Max Tokens | 32768 |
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
| Prefill Accelerator | Off |

## Memory Saving

| Setting | Value |
| --- | --- |
| SSD N-gram Offload | Off |
| MoE Expert Offload | Off |
| KV cache compression | On |
| Format | Affine8 |

## Advanced Settings

| Setting                  | Value         |
| ------------------------ | ------------- |
| Use external engine      | Off           |
| Trust Remote Code        | On (Required) |
| Thinking Budget          | On 16384      |
| GPU Power Limit          | Off           |
| Limit Tool Result Tokens | On 16384      |
| Guided Grammar           | Off           |
| Reasoning Parser         | qwen_3        |
| Chat Template Kwargs     | None          |
| LoRA Adapter             | None          |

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
| Reasoning | Supported, toggleable |
| Effort levels | off, low, high, xhigh |
| Default effort | low |

Used by OpenCode agents: `plan` (high), `build` (low), `architect` (high), `debugger` (high), and as the default model.

All four effort levels verified directly against oMLX: `off` disables thinking entirely (no `reasoning_content`); `low`, `high`, `xhigh` scale reasoning length monotonically. oMLX accepts `off` even though its generic options list (low→max) omits it.
