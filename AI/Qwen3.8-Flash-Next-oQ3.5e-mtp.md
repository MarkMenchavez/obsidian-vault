# Qwen3.8-Flash-Next-oQ3.5e-mtp

*Spare quantization of Qwen3.8-Flash-Next — defined in the provider but no agent routes to it.*
*Downloaded because oMLX tags it the best match for this hardware at the default `iogpu.wired_limit_mb` (90.7 GB on disk); see [[oMLX-Server]].*
*Server-side settings read from [[oMLX]].*

## Basic Settings

| Setting         | Value                         |
| --------------- | ----------------------------- |
| Model Alias     | Qwen3.8-Flash-Next-oQ3.5e-mtp |
| Model Type      | Autodetect                    |
| TTL (Seconds)   | Default (1800)                |
| Pinned          | Off                           |
| Enable Thinking | On                            |

## Generation Defaults

| Setting | Value |
| --- | --- |
| Native Context Window | 262144 |
| Context Window | 131072 |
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
| SSD N-gram Offload | On |
| MoE Expert Offload | On |
| Resident Experts | 50% |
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
| Reasoning Parser | qwen_3 |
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
| Effort levels | low, medium, xhigh |
| Default effort | medium |

Used by OpenCode agents: none — defined in the provider but no agent routes to it.

Verified directly against oMLX: the ladder scales (low → medium → xhigh: 93 → 160–206 → 293–312 chars; per-request variance is high at this quant), and `reasoning_effort: off` disables thinking. Template ladder, the `#off` gap, and residency/eviction behavior: see [[OpenCode-Setup]] and [[Qwen3.8-Flash-Next-oQ6e-mtp]].
