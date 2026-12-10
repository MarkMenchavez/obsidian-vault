# Qwen4-35B-A3B-oQ8e-mtp

*The default model and main workhorse — handles `plan`, `build`, `architect`, `debugger`, and the built-in/maintenance agents (`general`, `explore`, `title`, `summary`, `compaction`).*
*Selected from the Hugging Face-trending Qwen4-35B-A3B family; see [[oMLX-Server]].*
*Server-side settings read from [[oMLX]].*

## Basic Settings

| Setting | Value |
| --- | --- |
| Model Alias | Qwen4-35B-A3B-oQ8e-mtp |
| Model Type | Autodetect |
| TTL (Seconds) | Default (1800) |
| Pinned | On |
| Enable Thinking | On |

Pinned deliberately (was unpinned): Qwen4 stays resident in the engine pool past the keep-warm window. Qwen3.6 is now the unpinned workhorse, so gemma (`scribe`) still has a model it can evict to load — see the budget note in [[oMLX]].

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
| Lightning MTP | Off |
| Adaptive max depth | Model default |
| DFlash | On |
| VLM MTP | Off |
| INT8 Activation Prefill | On |
| Minimum Prompt Tokens | 128 |
| Prefill Accelerator | Off |

DFlash 2 drafting uses `RadixArk/Qwen4-35B-A3B-Dflash2` as a batched drafter — a ~0.8 GB helper model (block=4, adaptive, target layers [19, 23, 27, 31, 35]), enabled in the oMLX admin GUI. The alias still says `mtp`, but speculation now runs through DFlash 2; the server log at model load confirms the drafter. The drafter is hidden from the API (`is_hidden=true`; absent from `/v1/models`) — that affects exposure only; drafting runs inside the Qwen4 engine.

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

Used by OpenCode agents: `plan` (high), `build` (low), `architect` (high), `debugger` (high), `general` and `explore` (low, 12 steps), `compaction` (low, 4 steps), `title` (off, 2 steps), `summary` (off, 4 steps), and as the default model.

All four effort levels verified directly against oMLX: `off` disables thinking entirely (no `reasoning_content`); `low`, `high`, `xhigh` scale reasoning length monotonically. oMLX accepts `off` even though its generic options list (low→max) omits it.
