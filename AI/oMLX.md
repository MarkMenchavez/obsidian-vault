# oMLX

*The inference engine behind every model in this folder — an OpenAI-compatible server running on the host machine.*

oMLX serves the local LLMs that OpenCode talks to. It runs on a MacBook Pro (M5 Max, 128 GB) — see [[oMLX-Server]] for the hardware and network topology. The server is a Python/uvicorn app exposing an OpenAI-compatible API, reachable from this Linux VM at the QEMU host alias `10.0.2.2:8000`.

## Version

| Property | Value |
| --- | --- |
| Server version | 0.8.5 |
| API title | oMLX API |
| Verified | 2026-12-07 |

The version is reported only via `/openapi.json` (the `info.version` field); there is no `/version` endpoint.

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `/v1/models` | List served models with `max_model_len` |
| `/v1/chat/completions` | Inference — what the OpenCode `omlx` provider calls |
| `/health` | Health status and engine-pool stats |
| `/openapi.json` | API spec, including the server version |

Auth is a Bearer token; the endpoint and key come from `OMLX_BASE_URL` and `OMLX_API_KEY` (set in `~/.bashrc`).

## Engine pool

Snapshot from `/health` on 2026-12-07:

| Property | Value |
| --- | --- |
| Models available | 7 |
| Models loaded | 2 |
| Memory ceiling | 116694392912 bytes (~108.7 GiB) |
| Current model memory | 88397346707 bytes (~82.3 GiB) |
| Server default model | Qwen3.6-35B-A3B-oQ4e-mtp |

## Served models

All seven models in this vault, with their server-side context lengths:

- [[Qwen4-35B-A3B-oQ8e-mtp]] — 262144
- [[Qwen3.6-35B-A3B-oQ4e-mtp]] — 131072
- [[Qwen3.8-Flash-Next-oQ6e-mtp]] — 131072
- [[Qwen3.8-Flash-Next-oQ4e-mtp]] — 131072
- [[Qwen3.8-Flash-Next-oQ3.5e-mtp]] — 131072
- [[gemma-4-31B-it-oQ8e-mtp]] — 131072
- [[Inkling-2-Mini-oQ4e-mtp]] — 131072

## How OpenCode connects

The `omlx` provider in the harness config uses the `@opencode/ai/providers/openai-compatible` package pointed at `OMLX_BASE_URL` — see [[OpenCode-Setup]] for the full provider block and agent routing.
