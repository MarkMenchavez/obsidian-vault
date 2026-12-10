# OpenCode Harness

Reference for the OpenCode agent harness on this machine: what it is, where its configuration lives, how it is launched, and local quirks. For provider, model, and agent wiring see [[OpenCode-Setup]].

## What it is

OpenCode is the agent harness that runs the model loop (prompt, tools, responses) against the models served by [[oMLX]]. It is installed as a CLI at `/usr/bin/opencode` and also runs embedded in Obsidian via the OpenCode community plugin.

## Versions

| Component | Version |
| --- | --- |
| OpenCode (harness CLI) | 2.5.0 |
| oMLX (inference engine) | 0.8.6rc1 |
| Obsidian | 1.15.1 |
| OpenCode plugin (Obsidian) | 2.4.1 |

OpenCode reports its version via `opencode --version`; oMLX via `/openapi.json`; the plugin via its `manifest.json`. Update this table after any upgrade.

## Configuration layout

| Layer | Location | Contents |
| --- | --- | --- |
| Harness config | `~/.config/opencode/opencode.json` | Providers, models, agents, compaction — maintained for the main project, active as the global config |
| Project overrides | e.g. `~/Projects/Playground/.opencode/opencode.jsonc` | Per-project commands and settings layered on top of the harness config |
| Global instructions | `~/.config/opencode/AGENTS.md` | Tool-usage rules for every session |
| Vault instructions | `AGENTS.md` (vault root) | Vault conventions; loaded when working here |
| CLI preferences | `~/.config/opencode/cli.json` | Theme (local only) |
| Server auth | `~/.config/opencode/service.json` | Local server password — redacted, never commit |

Edit the files at `~/.config/opencode/` — that is where the harness reads them. `opencode.json` and `AGENTS.md` are symlinks into a dotfiles repo (so edits are version-controlled — wiring documented in [[dotfiles]]), while `cli.json` and `service.json` are plain local files.

Gotcha: the running service's config file watcher has repeatedly failed to notice edits arriving through the dotfiles symlink (observed twice during a config audit). After editing `opencode.json` via the symlink, run `opencode service restart` to be sure the change takes effect.

## Environment

| Variable | Purpose |
| --- | --- |
| `OMLX_BASE_URL` | oMLX server endpoint |
| `OMLX_API_KEY` | oMLX server key |

## How it runs

- **CLI:** `opencode` in a terminal; `opencode run` for non-interactive use.
- **Obsidian:** the OpenCode plugin with the terminal pane docked below the note. The embedded terminal needs a local font patch while Obsidian ships the buggy Electron canvas — see "Known local patches" in `AGENTS.md`.

## Session behavior

- Auto-compaction kicks in at a 15% buffer (harness config; details in [[OpenCode-Setup]]).
- Edits to this vault are continuously backed up by the Obsidian Git auto commit-and-sync, so harness changes to notes are not lost.

## Related notes

- [[OpenCode-Setup]] — provider, global settings, and the agent routing table
- [[OpenCode-Agents]] — the agent personas: roles, guardrails, and where their charters live
- [[oMLX]] — the inference engine serving the models, its API, and engine-pool stats
- Model notes (`Qwen4-35B-A3B-oQ8e-mtp.md` and siblings) — server-side settings per model; linked from [[OpenCode-Setup]]
