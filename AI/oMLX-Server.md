# oMLX Server

*The machine oMLX runs on: a 128 GB MacBook Pro (M5 Max) on the local network, serving inference to the Omarchy VM where Obsidian and OpenCode live.*

The inference engine itself — API surface, health, engine pool — is documented in [[oMLX]]; this note covers the hardware and network topology.

## Host machine

| Property | Value |
| --- | --- |
| Model | MacBook Pro |
| Chip | Apple M5 Max |
| GPU cores | 40 |
| Unified memory | 128 GB |
| Hostname | MacBookProM5Max.local |
| LAN address | 192.168.1.98 (private) |

Source: oMLX `/admin/api/device-info` and `/admin/api/server-info`, verified 2026-12-07. The ~108.7 GiB engine-pool ceiling in [[oMLX]] lines up with the 128 GB of unified memory.

## oMLX deployment

| Property | Value |
| --- | --- |
| App | `/Applications/oMLX.app` (macOS) |
| CLI | `/Applications/oMLX.app/Contents/MacOS/omlx-cli` |
| Listening on | `0.0.0.0:8000` |
| Server version | 0.8.5 |
| MLX engine | 0.32.5 |
| mlx-lm | 0.32.3.dev8+g0d4d3d04f |
| mlx-vlm | 0.8.1 |
| Update channel | stable |

Note: the admin API (`/admin/api/*`) accepts the same Bearer key as inference — `OMLX_API_KEY` grants admin access, not just model access.

## Network topology

| Hop | Address |
| --- | --- |
| MacBook Pro (oMLX server), LAN | `192.168.1.98:8000` |
| Omarchy VM, QEMU user-mode networking | `10.0.2.15/24` |
| VM → host alias (QEMU) | `10.0.2.2` |
| `OMLX_BASE_URL` as seen from the VM | `http://10.0.2.2:8000/v1` |

The VM reaches the server through QEMU's host alias, so it works regardless of the Mac's LAN IP changing; other LAN devices would use `192.168.1.98:8000` directly.

## The VM (client side)

| Property | Value |
| --- | --- |
| OS | Omarchy Linux (kernel 7.3.6-29-omarchy) |
| Virtualization | QEMU |
| vCPU | 8 |
| RAM | 7.7 GiB |
| Role | Obsidian + the OpenCode harness; this vault |

## Throughput snapshot

From `/admin/api/stats`, 2026-12-07 (cumulative since server start):

| Property | Value |
| --- | --- |
| Average prefill | 1892.3 tokens/s |
| Average generation | 80.1 tokens/s |
| Cache efficiency | 93.6% |
| Total requests | 1080 |
| Total tokens served | 93827321 |
