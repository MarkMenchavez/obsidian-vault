# dotfiles

Version-controlled home for machine configuration that should survive reinstalls and stay in sync across devices — currently the OpenCode harness config and the VS Code chat model config.

## Repository

| Setting | Value |
| --- | --- |
| Location | `~/Projects/dotfiles` |
| Remote | `https://github.com/MarkMenchavez/dotfiles.git` |
| Branch | `main` |

Tracked files:

- `opencode/opencode.json` — the OpenCode client config (provider, models, agents); derived reference in [[OpenCode-Setup]]
- `opencode/AGENTS.md` — global agent instructions
- `vscode/chatLanguageModels.json` — VS Code chat language-model provider (oMLX); derived reference in [[VSCode-Chat-Models]]
- `README.md`, `LICENSE`

## Symlink wiring

These config files are not stored in `~/.config/` directly — they are symlinks into this repo:

| Config path | Symlink target |
| --- | --- |
| `~/.config/opencode/opencode.json` | `~/Projects/dotfiles/opencode/opencode.json` |
| `~/.config/opencode/AGENTS.md` | `~/Projects/dotfiles/opencode/AGENTS.md` |
| `~/.config/Code/User/chatLanguageModels.json` | `~/Projects/dotfiles/vscode/chatLanguageModels.json` |

So edits are version-controlled: edit through the symlink (or in the repo directly), then commit in dotfiles. `cli.json` and `service.json` in `~/.config/opencode/` are plain local files and stay untracked.

New-device setup: clone this repo, then symlink the files into `~/.config/opencode/` and `~/.config/Code/User/` — see [[README]] for the vault's new-device steps and [[OpenCode-Harness]] for the full config layout.

## Related

- [[VSCode-Chat-Models]] — the VS Code chat config this repo also holds
- [[OpenCode-Harness]] — how the harness uses these files, including the file-watcher gotcha for edits arriving through the symlink
