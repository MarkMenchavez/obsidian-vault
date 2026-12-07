# Qwen4-35B-A3B-oQ8e-mtp

## Basic Settings

| Setting | Value |
| --- | --- |
| Model Alias | Qwen4-35B-A3B-oQ8e-mtp |
| Model Type | Autodetect |
| TTL (Seconds) | 14400 |
| Enable Thinking | On |

## Generation Defaults

| Setting | Value |
| --- | --- |
| Context Window | 262144 |
| Max Tokens | 65536 |
| Temperature | 1 |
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

| Setting | Value |
| --- | --- |
| Use external engine | Off |
| Trust Remote Code | On (Required) |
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
