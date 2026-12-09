# oMLX

*The inference engine behind every model in this folder — an OpenAI-compatible server running on the host machine.*

oMLX serves the local LLMs that OpenCode talks to. It runs on a MacBook Pro (M5 Max, 40-core GPU, 128 GB) — see [[oMLX-Server]] for the hardware specs. The server is a Python/uvicorn app exposing an OpenAI-compatible API.

## Version

| Property | Value |
| --- | --- |
| Server version | 0.8.5 |
| API title | oMLX API |

The version is reported only via `/openapi.json` (the `info.version` field); there is no `/version` endpoint.

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `/v1/models` | List served models with `max_model_len` |
| `/v1/chat/completions` | Inference — what the OpenCode `omlx` provider calls |
| `/health` | Health status and engine-pool stats |
| `/openapi.json` | API spec, including the server version |
| `/admin/api/models` | All models on disk, with loaded state |
| `/admin/api/global-settings` | Full server configuration — scheduler, memory guard, cache, sampling defaults |

Auth is a Bearer token; the endpoint and key come from the `OMLX_BASE_URL` and `OMLX_API_KEY` environment variables. The admin API (`/admin/api/*`) accepts the same key — `/openapi.json` lists the full surface.

## Global settings

Live source: `/admin/api/global-settings` (the full config is served there). Notable settings:

| Setting | Value |
| --- | --- |
| `model.model_fallback` | `false` — a request for a model that is not available is rejected instead of being routed to the default model |
| `memory.prefill_memory_guard` | `true` — on, tier `aggressive` (`memory_guard_tier`) |
| `scheduler.max_concurrent_requests` | `8` |
| `scheduler.embedding_batch_size` | `32` |
| `scheduler.chunked_prefill` | `false` — off |
| `scheduler.concurrent_priority` | `"balanced"` |
| `scheduler.prefill_priority` | `"context"` — long-prompt handling: max context |
| `cache.enabled` | `true` — on |
| `cache.hot_cache_only` | `false` |
| `cache.hot_cache_max_size` | `"0"` — hot cache off |
| `cache.ssd_cache_max_size` | `"278GB"` — cold cache fixed at 15% of the disk |
| `cache.hot_cache_write_through` | `false` |
| `cache.initial_cache_blocks` | `256` |
| `cache.ane_compile_cache` | `false` — reuse compiled ANE programs: off |
| `cache.gdn_snapshot_storage` | `"auto"` |
| `cache.gdn_ssd_pending_max_size` | `"512MB"` — SSD write buffer |
| `cache.gdn_sidecar_precision` | `"fp32"` — SSD snapshot precision |
| `idle_timeout.idle_timeout_seconds` | `1800` — 30 minutes |
| `server.distributed_inference_enabled` | `false` — off |
| `server.burst_decode_mode` | `"balanced"` |
| `server.preserve_mid_system_cache` | `true` — on; preserves the prefix cache for mid-conversation system notes |
| `server.gpu_keep_warm_idle_window` | `300.0` — keeps the GPU awake for 5 minutes after requests |
| `server.max_audio_upload_size` | `"100MB"` |
| `server.sse_keepalive_mode` | `"chunk"` |

Sampling defaults:

| Setting | Value |
| --- | --- |
| `sampling.max_context_window_policy` | `null` — no global context-window cap |
| `sampling.max_context_window` | `32768` — fallback context window |
| `sampling.max_tokens` | `32768` |
| `sampling.temperature` | `1.0` |
| `sampling.top_p` | `0.95` |
| `sampling.top_k` | `0` |
| `sampling.repetition_penalty` | `1.0` — disabled |

Per-model TTLs are unset on all seven served models, so each model's keep-warm window falls back to the global `idle_timeout.idle_timeout_seconds` (1800 s).

`/health` additionally reports a `default_model` (`Qwen4-35B-A3B-oQ8e-mtp`, set via the oMLX GUI) — oMLX's configured default model, but not a routing default: with `model_fallback` off, API requests are never switched to it, so it does not interact with the model the harness selects.

## Engine pool

From `/health`:

| Property | Value |
| --- | --- |
| Memory ceiling | ~100 GB+ (configured; drifts with KV-cache allocation) |

## Model pinning

oMLX keeps pinned models resident in the engine pool, past the keep-warm window. Pinning is a per-model setting (`is_pinned`, set in the admin panel, reported by `/admin/api/models`) and is orthogonal to TTLs — per-model TTLs remain unset, so the global 1800 s window still applies to unpinned models. One model is pinned:

| Model | Size | Routed to |
| --- | --- | --- |
| Qwen3.6-35B-A3B-oQ4e-mtp | 22.11 GB (actual) | `general`, `explore`, `title`, `summary`, `compaction` |

Qwen4-35B-A3B-oQ8e-mtp (the default model; `plan`, `build`, `architect`, `debugger`) was unpinned deliberately so gemma (`scribe`) can load on demand — see the budget note. The other five served models are not pinned. Sizes are as reported by `/admin/api/models`; actual sizes drift with KV-cache allocation.

Budget note: the pool ceiling is ~100 GB+ and engine-pool overhead counts against it. oMLX evicts unpinned models under memory pressure (LRU; pinned models are protected) — verified: with Qwen4 + Qwen3.6 resident, a gemma inference request (the `scribe` path) preflight-evicts the unpinned residents and loads gemma (~35 GB actual); the next Qwen4 request then evicts gemma and reloads Qwen4. Both transitions are automatic — gemma's load took seconds, and Qwen4's reload recovered the requesting session mid-turn. The earlier failure mode — HTTP 507, 'unload another model' — occurred only when both workhorses were pinned, leaving nothing evictable. Trade-off: `scribe` and Qwen4 work ping-pong — each evicts the other — so alternating them pays a model reload each way. The same headroom math applies to the Qwen3.8 quants: MoE expert offload keeps ~20 GB resident each, but alongside both workhorses the remaining ~8 GiB is too tight — oMLX evicted them within minutes of their last request, so `specialist` (oQ6e) pays a load cost after idle.

## Served models

All seven models in this vault, with their native and server-side context lengths. Served windows are deliberately below native — gemma-4-31B-it excepted, raised to its native length — see [[oMLX-Server]] for the decision and its revisit trigger; live values come from `/v1/models` (`max_model_len`).

| Model | Native context | Served context |
| --- | --- | --- |
| [[Qwen3.6-35B-A3B-oQ4e-mtp]] | 262144 | 131072 |
| [[Qwen4-35B-A3B-oQ8e-mtp]] | 1048576 | 262144 |
| [[Inkling-2-Mini-oQ4e-mtp]] | 1048576 | 131072 |
| [[gemma-4-31B-it-oQ8e-mtp]] | 262144 | 262144 |
| [[Qwen3.8-Flash-Next-oQ6e-mtp]] | 262144 | 131072 |
| [[Qwen3.8-Flash-Next-oQ4e-mtp]] | 262144 | 131072 |
| [[Qwen3.8-Flash-Next-oQ3.5e-mtp]] | 262144 | 131072 |

## How OpenCode connects

The `omlx` provider in the harness config uses the `@opencode/ai/providers/openai-compatible` package pointed at `OMLX_BASE_URL` — see [[OpenCode-Setup]] for the full provider block and agent routing.

## Inkling activity watcher

On Dec 9 an unidentified client hit [[Inkling-2-Mini-oQ4e-mtp]] — ~12 requests with prompts 87k–128k and a constant `max_tokens=19661` (15% of its 131072 served context), plus a 512-token probe. It was not this VM's opencode (no DB/log traces; last local use Dec 8) and not VS Code chat (which uses `max_tokens=16384` for Inkling). The client was never identified; the distinctive `max_tokens=19661` requests have not recurred since Dec 9.

A watcher catches any return:

- **Service:** `omlx-inkling-watch.service` (systemd user, linger enabled), script `~/.local/bin/omlx-inkling-watch.sh`.
- **Log:** appends every event to `~/.local/state/omlx-inkling-watch/events.log`, with a desktop notification.

If the watcher fires while nothing of yours is running:

1. On the Mac, run `lsof -i :8000` immediately — a connection from the Try Omarchy runtime means the client is inside the VM; any other process is the client. Also check the oMLX GUI's chat page and bench feature, the oMLX console access logs, and a Mac-side opencode DB.
2. Then rotate the oMLX API key.

Caveat: the Try Omarchy app (QEMU host) proxies all guest→oMLX traffic via SLIRP, so Mac-side `lsof` shows VM traffic as its own localhost connection — it is a proxy, not a client.
