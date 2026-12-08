# dotfiles

Version-controlled home for machine configuration that should survive reinstalls and stay in sync across devices — currently the OpenCode harness config.

## Repository

| Setting | Value |
| --- | --- |
| Location | `~/Projects/dotfiles` |
| Remote | `https://github.com/MarkMenchavez/dotfiles.git` |
| Branch | `main` |

Tracked files:

- `opencode/opencode.json` — the OpenCode client config (provider, models, agents); derived reference in [[OpenCode-Setup]]
- `opencode/AGENTS.md` — global agent instructions
- `README.md`, `LICENSE`

## Symlink wiring

The harness reads its config from `~/.config/opencode/`, but the two files that matter are not stored there — they are symlinks into this repo:

| Config path | Symlink target |
| --- | --- |
| `~/.config/opencode/opencode.json` | `~/Projects/dotfiles/opencode/opencode.json` |
| `~/.config/opencode/AGENTS.md` | `~/Projects/dotfiles/opencode/AGENTS.md` |

So edits to the harness config are version-controlled: edit through the symlink (or in the repo directly), then commit in dotfiles. `cli.json` and `service.json` in `~/.config/opencode/` are plain local files and stay untracked.

New-device setup: clone this repo, then symlink both files into `~/.config/opencode/` — see [[README]] for the vault's new-device steps and [[OpenCode-Harness]] for the full config layout.

## Related

- [[OpenCode-Harness]] — how the harness uses these files, including the file-watcher gotcha for edits arriving through the symlink
