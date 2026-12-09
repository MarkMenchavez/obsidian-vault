# Obsidian Vault

Personal notes vault (Obsidian), synced to GitHub with the [Obsidian Git](https://github.com/denolehov/obsidian-git) community plugin.

## Structure

| Path | Purpose |
| --- | --- |
| `AI/` | LLM configuration references, in subfolders: `models/` — one note per model (named after its model alias); `omlx/` — `oMLX.md` (inference engine) and `oMLX-Server.md` (the machine it runs on); `opencode/` — `OpenCode-Setup.md` (provider and agent routing), `OpenCode-Agents.md` (agent personas), and `OpenCode-Harness.md` (harness reference); `hermes/` — `Hermes-Agent.md` (the Hermes agent harness and its Obsidian plugin); `vscode/` — `VSCode-Chat-Models.md` (VS Code chat language-model config) |
| `Projects/` | One note per project on this machine — what it is, where it lives, how it is wired; `dotfiles.md` covers the config repo and the symlink wiring for OpenCode and VS Code |
| `TODO.md` | Open questions and follow-ups as checkbox tasks; resolved items get checked off or folded into the relevant note |

## Conventions

- **Notes** are plain Markdown: a single `#` title, `##` sections, and `Setting | Value` tables for structured configuration.
- **Linting:** `npx markdownlint-cli2 "**/*.md"` (config in `.markdownlint.jsonc`). All notes must pass with 0 issues.
- **Attachments:** images, PDFs, audio, and video are tracked with Git LFS (see `.gitattributes`). Install `git-lfs` on every device that clones this vault, then run `git lfs pull`.
- **Vault settings:** `.obsidian/` is committed so themes, hotkeys, and plugins stay in sync across devices. Volatile state (`workspace.json`, plugin `data.json`, cache, `.trash/`) is gitignored — keep it that way.

## New device setup

1. **Vault:** clone into `~/Documents/obsidian-vault` (`git clone https://github.com/MarkMenchavez/obsidian-vault.git`). Install `git-lfs`, then run `git lfs install` and `git lfs pull` inside the clone.
2. **Obsidian:** install Obsidian, open the folder as a vault, and enable the community plugins **Obsidian Git** and **OpenCode**. Both plugins' settings (`data.json`) are per-device and gitignored — reconfigure after enabling:
    - Obsidian Git (reference values from the main machine): auto-backup after file change on a 10-minute interval, pull on boot, push enabled, commit message `vault backup: {{date}}`.
    - OpenCode: terminal font **JetBrainsMono Nerd Font** plus the locale environment variables, in the plugin's settings.
3. **Font:** `sudo pacman -S ttf-jetbrains-mono-nerd-basic` (Omarchy/Arch; provides JetBrainsMono Nerd Font).
4. **OpenCode harness:** install the OpenCode CLI (main machine: pacman package `opencode`, v2.5.0-1). Clone the dotfiles repo and symlink `~/.config/opencode/opencode.json` and `~/.config/opencode/AGENTS.md` into it — see `AI/opencode/OpenCode-Harness.md` for the config layout.
5. **Environment:** set the `OMLX_BASE_URL` and `OMLX_API_KEY` environment variables (values from the oMLX admin UI on the Mac — see `AI/omlx/oMLX-Server.md`).
6. **Font patch:** reapply the Obsidian 1.15.1 canvas font patch to `.obsidian/plugins/opencode/main.js` — four sites of `? "italic" : ""` → `? "italic" : "normal"`. See "Known local patches" in `AGENTS.md`.
7. **Wayland flags (Linux):** put `--disable-gpu` and `--enable-wayland-ime` in `~/.config/obsidian/user-flags.conf`.
