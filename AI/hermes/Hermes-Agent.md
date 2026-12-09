# Hermes Agent

*The agent harness added to the mix — a terminal agent that runs the same [[oMLX]]-served models, reached from this vault through the Hermes Obsidian plugin.*

Hermes Agent (Nous Research) is an open-source agent framework in the same category as [[OpenCode-Harness|OpenCode]]: it runs the model loop (prompt, tools, responses) against an LLM provider. On this machine it is pointed at the local [[oMLX]] server, and this vault talks to it through the **Hermes Agent** Obsidian plugin (chat sidebar with agent file tools).

## Versions

| Component | Version |
| --- | --- |
| Hermes Agent (CLI) | 1.0.0 (2026.9.24, stable) |
| Install method | git (`~/.hermes/hermes-agent`) |
| Python | 3.14.9 |
| Obsidian plugin | 0.10.2 |

Hermes reports its version via `hermes --version`; the plugin via its `manifest.json`. Update this table after any upgrade.

## Configuration layout

| Layer | Location | Contents |
| --- | --- | --- |
| Main config | `~/.hermes/config.yaml` | Settings — never secrets |
| Secrets | `~/.hermes/.env` | API keys and credentials only |
| Persona | `~/.hermes/SOUL.md` | System-prompt persona (be-direct style) |
| Skills | `~/.hermes/skills/` | Installed skills (load on demand) |
| Memory | `~/.hermes/memories/MEMORY.md` | Persistent cross-session memory |
| Sessions | `~/.hermes/state.db` | Canonical session store (SQLite + FTS5) |
| Cron | `~/.hermes/cron/` | Scheduled jobs |
| Profiles | `~/.hermes/profiles/<name>/` | Isolated instances (none active beyond `default`) |

Unlike the OpenCode config, `~/.hermes/config.yaml` is **not** symlinked into the dotfiles repo — it is a plain local file managed through `hermes config set`.

## Model and provider

Hermes uses the same local [[oMLX]] endpoint as the other harnesses.

| Setting | Value |
| --- | --- |
| Default model | `Qwen4-35B-A3B-oQ8e-mtp` |
| Provider | `custom` (named `oMLX`) |
| Base URL | `http://10.0.2.2:8000/v1` |
| API key | set (via provider `key_env`) |
| Reasoning effort | `medium` |
| Max turns | 150 |

The default model is the same workhorse used by the OpenCode `plan`/`build`/`architect`/`debugger` agents — see [[Qwen4-35B-A3B-oQ8e-mtp]].

## Platforms and surfaces

| Setting | Value |
| --- | --- |
| Enabled platform | `api_server` (local gateway) |
| Gateway listener | `http://127.0.0.1:8642` |
| CLI toolsets | 18 enabled (browser, terminal, file, web, memory, skills, delegation, cronjob, …) |
| Streaming | Off |

The gateway's `api_server` platform is what the Obsidian plugin connects to. Other surfaces (Telegram, Discord, etc.) are not configured.

## Obsidian plugin

The **Hermes Agent** community plugin (author Jason, `jsun2020`) chats with the local gateway from inside the vault.

| Setting | Value |
| --- | --- |
| Plugin id | `hermes-agent` |
| Gateway base URL | `http://127.0.0.1:8642` (default) |
| Transport | `auto` — detects `chat` vs `runs` via `/v1/capabilities` |
| Settings file | `data.json` (per-device, gitignored — holds the gateway API key) |
| History | `history.json` (conversation transcripts, gitignored — sensitive) |

Tracked in git: `main.js`, `manifest.json`, `styles.css`. Ignored: `data.json` and `history.json` (volatile/sensitive). The plugin can send the current note or selection into the conversation.

## Environment

| Variable | Purpose |
| --- | --- |
| `API_SERVER_ENABLED` | Enables the local API server platform |
| `API_SERVER_KEY` | Gateway API key (shared with the Obsidian plugin) |

## Related notes

- [[oMLX]] — the inference engine serving the model Hermes runs
- [[Qwen4-35B-A3B-oQ8e-mtp]] — the default model
- [[OpenCode-Harness]] — the parallel agent harness on this machine
- [[dotfiles]] — config repo (note: Hermes config is not symlinked into it)
