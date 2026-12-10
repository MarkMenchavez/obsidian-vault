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

The Mac is used as a laptop/desktop workstation, not a headless server: macOS and desktop apps share the 128 GB. oMLX's memory planning assumes a dedicated headless box — it requests 95% of RAM as GPU-wired memory — so its proposals do not account for interactive use. Any memory budgeting (wired limit, engine-pool ceiling) must leave headroom for macOS and other host workloads first.

## Why the specs matter

The 128 GB of unified memory is shared by CPU and GPU, and oMLX reserves ~100 GB+ of it for the model engine pool (see [[oMLX]]). How much of it the GPU may wire is governed by macOS's `iogpu.wired_limit_mb` — that setting shapes which models oMLX recommends and which quants fit, as detailed below. The 40 GPU cores and the unified-memory bandwidth behind them determine the serving throughput.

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

oMLX recommends increasing `iogpu.wired_limit_mb`; the decision is to leave it unset (see below). The setting changes what oMLX proposes:

| Wired limit | Best-match quant | On disk | Effect |
| --- | --- | --- | --- |
| Default (current) | Qwen3.8-Flash-Next oQ3.5e | 90.7 GB | Fits within the default limit |
| Raised (oMLX-recommended) | Qwen3.8-Flash-Next oQ4e | 100.3 GB | Unlocks bigger models; oMLX lists oQ6e as available |

This is why the two otherwise-unrouted quantizations (oQ3.5e and oQ4e) were downloaded — each is oMLX's best match at a different wired-limit setting. oQ6e (140.9 GB, larger than the machine's physical memory) runs in production anyway: the `specialist` agent uses it even with the wired limit unraised.

Disk sizes are model-file sizes reported by oMLX (`/admin/api/oq/models`).

### Decision: keep the wired limit unset

Decided not to raise `iogpu.wired_limit_mb`. Rationale:

- Every routed model works correctly at the default limit. The only observed cost is slower serving on the rarely used `specialist` agent — and that agent runs Qwen3.8-Flash-Next oQ6e (140.9 GB on disk, beyond the machine's 128 GB), which streams regardless of the wired limit, so raising it would not fix that slowness.
- The documented risk of an unset limit — first-token stalls after idle (jundot/omlx issues #5516 and #4040) — has not been observed on this host.
- oMLX's internal memory management already covers the gap: `/admin/api/global-settings` reports a nonzero effective wired limit (~107.5 GiB) even though the sysctl is unset. Note: the admin API reports oMLX's effective limit and request, not the sysctl value — verify with `sysctl iogpu.wired_limit_mb` on the host.

Revisit trigger: first-token stalls after idle appear, or a workload needs a quant that no longer fits. Then set the limit persistently — `sudo sysctl iogpu.wired_limit_mb=<MiB>` does not survive reboots; a LaunchDaemon is required. macOS caps GPU-wired memory at roughly 66–75% of unified memory by default, and oMLX's 95% proposal (124518 MiB on this machine, jundot/omlx issue #2800) assumes a headless box — the chosen value must leave headroom for macOS and desktop workloads.

## Decision: keep served context windows below native

Every model except gemma-4-31B-it is served with a context window below its native length: Qwen4-35B-A3B and Inkling-2-Mini are native at 1048576 tokens and served at 262144 and 131072; Qwen3.6-35B-A3B and the three Qwen3.8-Flash-Next quants are native at 262144 and served at 131072. Per-model values are in each model note's Generation Defaults and in [[oMLX]]'s served-models table; the live values come from `/v1/models` (`max_model_len`).

Decided not to raise served windows to native wholesale. Rationale:

- The KV cache scales with the context window: serving at native length would reserve cache for contexts no routed workload uses, on a machine whose unified memory is shared with macOS and desktop workloads (see Host machine).
- The other models' routed workloads stay within their served windows.

gemma-4-31B-it is the deliberate exception, served at its native 262144: the `scribe` agent reads whole repositories to document them, and research showed that needs more than 131072.

Revisit trigger: a workload demands more than its served window — observed truncation (e.g. compaction over a long session) or a researched need as with gemma. Then raise that model's served window only as far as the workload demands, and re-check the memory budget first: unlike raising max tokens, raising the context window grows the KV cache.

## oMLX deployment

| Property | Value |
| --- | --- |
| App | `/Applications/oMLX.app` (macOS) |
| CLI | `/Applications/oMLX.app/Contents/MacOS/omlx-cli` |
| Server version | 0.8.6rc1 |
| MLX engine | 0.32.5 |
| mlx-lm | 0.32.3.dev8+g0d4d3d04f |
| mlx-vlm | 0.8.1 |
| Update channel | stable |

Sources: `/admin/api/stats` (`engines` block for the component versions, `cli_prefix` for the CLI path). The channel was briefly switched to `release_candidate` to install 0.8.6rc1, then switched back to `stable` — an rc build runs on the stable channel. Caution: `/admin/api/update-check` kept reporting the old channel after the switch-back — a cached response; the GUI confirms `stable`. This server returns stale/cached responses in other places too (a deleted drafter model kept appearing in `/admin/api/models`), so when the API and the GUI disagree, trust the GUI. The upgrade left the MLX component versions unchanged.

Note: the admin API (`/admin/api/*`) accepts the same Bearer key as inference — `OMLX_API_KEY` grants admin access, not just model access.

## Exposure and keys

| Property | Value |
| --- | --- |
| Bind address | `0.0.0.0:8000` — every interface on the Mac |
| Authentication | Single Bearer key (`OMLX_API_KEY`) |
| Admin API | `/admin/api/*` accepts the same key as inference |

Anyone on the LAN who obtains the key gets full admin control — model management, settings, stats, sub-keys — not just inference, and the OpenCode provider only needs the inference endpoints. oMLX supports sub-keys (`/admin/api/sub-keys`); issuing a restricted key for OpenCode and keeping the master key for admin use is the obvious hardening step. Status: single key in use, hardening not done.
