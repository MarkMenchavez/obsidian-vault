# Qwen3.8-Flash-Next-oQ6e-mtp

*The `specialist` agent's model — runs at xhigh reasoning.*
*The Qwen3.8-Flash-Next family is oMLX's "best match" recommendation for this hardware; see [[oMLX-Server]].*
*Server-side settings read from [[oMLX]].*

## Basic Settings

| Setting | Value |
| --- | --- |
| Model Alias | Qwen3.8-Flash-Next-oQ6e-mtp |
| Model Type | Autodetect |
| TTL (Seconds) | Default (1800) |
| Pinned | Off |
| Enable Thinking | On |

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
| Thinking Budget | On 24576 |
| GPU Power Limit | Off |
| Limit Tool Result Tokens | On 16384 |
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
| Effort levels | off, low, medium, xhigh |
| Default effort | medium |

Used by OpenCode agents: `specialist` (xhigh).

Verified directly against oMLX: the `low`/`medium`/`xhigh` ladder scales reasoning monotonically (93 → 212 → 375 chars), and `reasoning_effort: off` disables thinking — the template ladder is `off, low, medium, xhigh`; out-of-ladder values (e.g. `high`) do not raise, oMLX maps them internally (`high` ≈ `xhigh`). The `#xhigh` variant resolves end-to-end despite `toggle: true` (the effort list builds variants; the missing-variant issue is specific to toggle-only models). `#off` is defined via `off` in the effort list (the Qwen4 pattern) and verified end-to-end; no global agent uses it, but project-level configs may — see [[OpenCode-Setup]]. Residency: MoE expert offload keeps ~20 GB resident, but alongside both workhorses (~82 GB) the ~8 GiB headroom is too tight — oMLX evicted this model within minutes of its last request, so `specialist` pays a load cost (~16 s warm) after idle.
