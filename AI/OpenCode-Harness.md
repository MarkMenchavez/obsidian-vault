# OpenCode Harness

Reference for the OpenCode agent harness on this machine: what it is, where its configuration lives, how it is launched, and local quirks. For provider, model, and agent wiring see [[OpenCode-Setup]].

## What it is

OpenCode is the agent harness that runs the model loop (prompt, tools, responses) against the locally served oMLX models. It is installed as a CLI at `/usr/bin/opencode` (v2.4.5 at time of writing) and also runs embedded in Obsidian via the OpenCode community plugin.

## Configuration layout

| Layer | Location | Contents |
| --- | --- | --- |
| Harness config | `~/Projects/dotfiles/opencode/opencode.json` (symlinked machine-wide) | Providers, models, agents, compaction — maintained for the main project, currently active as the global config |
| Project overrides | e.g. `~/Projects/Playground/.opencode/opencode.jsonc` | Per-project commands and settings layered on top of the harness config |
| Global instructions | `~/Projects/dotfiles/opencode/AGENTS.md` | Tool-usage rules for every session |
| Vault instructions | `AGENTS.md` (vault root) | Vault conventions; loaded when working here |
| CLI preferences | `~/.config/opencode/cli.json` | Theme (local only) |
| Server auth | `~/.config/opencode/service.json` | Local server password — redacted, never commit |

The active files in `~/.config/opencode/` are symlinks into the dotfiles repo (`opencode.json` and `AGENTS.md`); `cli.json` and `service.json` exist only there. Edit the dotfiles copies. Broken symlinks that used to live in `~/Projects/.config/opencode/` (pointing at old `dotfiles/opencode-config/` and `dotfiles/opencode-agents/` paths) were removed on 2026-12-07, along with the empty `~/Projects/.config/` tree.

## Environment

| Variable | Purpose | Set in |
| --- | --- | --- |
| `OMLX_BASE_URL` | oMLX server endpoint | `~/.bashrc` |
| `OMLX_API_KEY` | oMLX server key | `~/.bashrc` |

## How it runs

- **CLI:** `opencode` in a terminal; `opencode run` for non-interactive use.
- **Obsidian:** the OpenCode plugin (v2.4.1) with the terminal pane docked below the note. The embedded terminal needs a local font patch while Obsidian ships the buggy Electron canvas — see "Known local patches" in `AGENTS.md`.

## Session behavior

- Auto-compaction kicks in at a 15% buffer (harness config; details in `OpenCode-Setup.md`).
- Edits to this vault are continuously backed up by the Obsidian Git auto commit-and-sync, so harness changes to notes are not lost.

## Related notes

- [[OpenCode-Setup]] — provider, global settings, and the agent routing table
- Model notes (`Qwen4-35B-A3B-oQ8e-mtp.md` and siblings) — server-side settings per model; linked from [[OpenCode-Setup]]
