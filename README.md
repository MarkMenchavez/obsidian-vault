# Obsidian Vault

Personal notes vault (Obsidian), synced to GitHub with the [Obsidian Git](https://github.com/denolehov/obsidian-git) community plugin.

## Structure

| Path | Purpose |
| --- | --- |
| `AI/` | LLM configuration references — one note per model (named after its model alias), plus `oMLX.md` (inference engine), `oMLX-Server.md` (the machine it runs on), `OpenCode-Setup.md` (provider and agent routing), `OpenCode-Agents.md` (agent personas), and `OpenCode-Harness.md` (harness reference) |
| `TODO.md` | Open questions and follow-ups as checkbox tasks; resolved items get checked off or folded into the relevant note |

## Conventions

- **Notes** are plain Markdown: a single `#` title, `##` sections, and `Setting | Value` tables for structured configuration.
- **Linting:** `npx markdownlint-cli2 "**/*.md"` (config in `.markdownlint.jsonc`). All notes must pass with 0 issues.
- **Attachments:** images, PDFs, audio, and video are tracked with Git LFS (see `.gitattributes`). Install `git-lfs` on every device that clones this vault, then run `git lfs pull`.
- **Vault settings:** `.obsidian/` is committed so themes, hotkeys, and plugins stay in sync across devices. Volatile state (`workspace.json`, plugin `data.json`, cache, `.trash/`) is gitignored — keep it that way.

## New device setup

1. Clone the vault: `git clone https://github.com/MarkMenchavez/obsidian-vault.git`
2. Install `git-lfs`, then run `git lfs install` and `git lfs pull` inside the clone
3. Open the folder as a vault in Obsidian and enable the Git community plugin
