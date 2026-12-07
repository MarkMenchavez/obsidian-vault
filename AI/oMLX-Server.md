# oMLX Server

*The machine oMLX runs on — the hardware that determines which models can be served, and at which quantization.*

The inference engine itself — API surface, health, engine pool — is documented in [[oMLX]]; this note covers the host hardware and deployment. The OpenCode VM connects through QEMU's host alias; endpoint details live in [[oMLX]].

## Host machine

| Property | Value |
| --- | --- |
| Model | MacBook Pro |
| Chip | Apple M5 Max |
| GPU cores | 40 |
| Unified memory | 128 GB |

Source: oMLX `/admin/api/device-info`, verified 2026-12-07.

## Why the specs matter

The 128 GB of unified memory is shared by CPU and GPU, and oMLX reserves ~108.7 GiB of it for the model engine pool (see [[oMLX]]). The quantization tiers in the model aliases — oQ8e, oQ6e, oQ4e, oQ3.5e — trade precision for memory footprint, which is what lets several models coexist in the pool: the highest-precision quant (oQ8e) goes to the default and flagship models, while fast-work and spare roles run lower quants. The 40 GPU cores and unified-memory bandwidth behind them produce the throughput in the snapshot below.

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

## Throughput snapshot

From `/admin/api/stats`, 2026-12-07 (cumulative since server start):

| Property | Value |
| --- | --- |
| Average prefill | 1892.3 tokens/s |
| Average generation | 80.1 tokens/s |
| Cache efficiency | 93.6% |
| Total requests | 1080 |
| Total tokens served | 93827321 |
