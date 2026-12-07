# oMLX Server

*The machine oMLX runs on — the hardware that determines which models can be served, and at which quantization.*

The inference engine itself — API surface, health, engine pool — is documented in [[oMLX]]; this note covers the host hardware and deployment. Endpoint details live in [[oMLX]].

## Host machine

| Property | Value |
| --- | --- |
| Model | MacBook Pro |
| Chip | Apple M5 Max |
| GPU cores | 40 |
| Unified memory | 128 GB |

Source: oMLX `/admin/api/device-info`.

The Mac is used as a laptop/desktop workstation, not a headless server: macOS, desktop apps, and a TryOmarchy VM (which runs this vault and the OpenCode environment — see [[OpenCode-Harness]]) share the 128 GB. oMLX's memory planning assumes a dedicated headless box — it requests 95% of RAM as GPU-wired memory — so its proposals do not account for the VM or interactive macOS use. Any memory budgeting (wired limit, engine-pool ceiling) must subtract the VM's allocation and macOS headroom first.

## Why the specs matter

The 128 GB of unified memory is shared by CPU and GPU, and oMLX reserves ~108.7 GiB of it for the model engine pool (see [[oMLX]]). How much of it the GPU may wire is governed by macOS's `iogpu.wired_limit_mb` — that setting shapes which models oMLX recommends and which quants fit, as detailed below. The 40 GPU cores and the unified-memory bandwidth behind them determine the serving throughput.

## Model selection

Most of the served models came from two sources: oMLX's hardware recommendations and Hugging Face's trending models.

| Selection source | Model |
| --- | --- |
| oMLX — best match | Qwen3.8-Flash-Next |
| oMLX — smarter, but slower | gemma-4-31B-it |
| oMLX — faster, but less capable | Qwen3.6-35B-A3B |
| HF trending | Qwen4-35B-A3B (oQ8e quant, 57.8 GB) |
| HF trending | Inkling-2-Mini (oQ4e quant, 15.7 GB) |

Both HF-trending picks also appear in oMLX's popular list (`/admin/api/hf/recommended`): the Qwen4-35B-A3B family tops the trending chart — its oQ4e quant leads with 66.4k downloads, the oQ8e quant selected here has 13.3k — and Inkling-2-Mini-oQ4e-mtp follows with 64.8k downloads and 98 likes.

### The `iogpu.wired_limit_mb` factor

oMLX recommends increasing `iogpu.wired_limit_mb`; that has not been done (tracked in [[TODO]]). The setting changes what oMLX proposes:

| Wired limit | Best-match quant | On disk | Effect |
| --- | --- | --- | --- |
| Default (current) | Qwen3.8-Flash-Next oQ3.5e | 90.7 GB | Fits within the default limit |
| Raised (oMLX-recommended) | Qwen3.8-Flash-Next oQ4e | 100.3 GB | Unlocks bigger models; oMLX lists oQ6e as available |

This is why the two otherwise-unrouted quantizations (oQ3.5e and oQ4e) were downloaded — each is oMLX's best match at a different wired-limit setting. oQ6e (140.9 GB, larger than the machine's physical memory) runs in production anyway: the `specialist` agent uses it even with the wired limit unraised.

Disk sizes are model-file sizes reported by oMLX (`/admin/api/oq/models`).

## oMLX deployment

| Property | Value |
| --- | --- |
| App | `/Applications/oMLX.app` (macOS) |
| CLI | `/Applications/oMLX.app/Contents/MacOS/omlx-cli` |
| Server version | 0.8.5 |
| MLX engine | 0.32.5 |
| mlx-lm | 0.32.3.dev8+g0d4d3d04f |
| mlx-vlm | 0.8.1 |
| Update channel | stable |

Note: the admin API (`/admin/api/*`) accepts the same Bearer key as inference — `OMLX_API_KEY` grants admin access, not just model access.

## Exposure and keys

| Property | Value |
| --- | --- |
| Bind address | `0.0.0.0:8000` — every interface on the Mac |
| Authentication | Single Bearer key (`OMLX_API_KEY`) |
| Admin API | `/admin/api/*` accepts the same key as inference |

Anyone on the LAN who obtains the key gets full admin control — model management, settings, stats, sub-keys — not just inference, and the OpenCode provider only needs the inference endpoints. oMLX supports sub-keys (`/admin/api/sub-keys`); issuing a restricted key for OpenCode and keeping the master key for admin use is the obvious hardening step. Status: single key in use, hardening not done.
