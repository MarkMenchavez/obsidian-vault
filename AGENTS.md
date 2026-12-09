# AGENTS.md — guidance for AI agents working in this vault

This is an Obsidian notes vault synced to GitHub. Keep changes small, verifiable, and committed with clear messages. See `README.md` for vault conventions.

## Layout

- `Home.md` — vault index (the graph hub); keep its links current when notes are added, renamed, or removed.
- `AI/models/` — one note per LLM model. The filename matches the model alias; the alias is the source of truth for both the filename and the `#` title.
- `AI/opencode/OpenCode-Setup.md` — provider and agent-routing reference derived from the project's `opencode.json`; keep it in sync when models or agents change.
- `AI/opencode/OpenCode-Agents.md` — agent persona reference (roles, guardrails, definition locations); the personas' charters live in `~/Projects/Playground/.opencode/agents/` — keep it in sync when those change.
- `AI/opencode/OpenCode-Harness.md` — harness reference (config locations, env vars, run modes); update it if install paths, config locations, or run modes change. Its Versions table records OpenCode, oMLX, Obsidian, and plugin versions — update after upgrades.
- `AI/omlx/oMLX.md` — the inference engine serving the models (API surface, engine pool, served models); keep its version and engine-pool details current.
- `AI/omlx/oMLX-Server.md` — the machine oMLX runs on (MacBook Pro M5 Max, 40-core GPU, 128 GB) and how its specs justify the model selection and quantization; update it if the hardware or deployment change. Do not record private LAN addresses, hostnames, or network topology in vault notes — specs only.
- `AI/hermes/Hermes-Agent.md` — the Hermes agent harness (config layout, provider wiring, Obsidian plugin); update it if the install, config locations, provider, or plugin change. Its Versions table records Hermes and plugin versions — update after upgrades.
- `Projects/` — one note per project on this machine. `Projects/dotfiles.md` documents the config repo and the `~/.config/opencode/` symlink wiring; add a note per new project (Playground pending — see `TODO.md`).
- `TODO.md` — open questions and follow-ups as `- [ ]` checkbox tasks. Add items here when research or decisions are pending; check them off (or move the resolution into the relevant note) when done.

## Note format

- Start with a single `#` heading equal to the model's alias, followed by `##` sections.
- Model notes open with a one-line italic description of the model's role (e.g. which agents use it) right under the heading.
- Present settings as `Setting | Value` tables. Keep values verbatim from the source app unless explicitly asked to change them.
- Do not document frequently-changing values (runtime stats, cumulative counters, current state) or the dates they were captured; point at the live source (API endpoint, admin UI) instead.

## Domain knowledge

- `Qwen3.6-35B-A3B-oQ4e-mtp` intentionally uses a smaller Thinking Budget and Limit Tool Result Tokens than the other models — it is meant for fast AI work only. Do not "fix" this inconsistency.
- `Qwen3.8-Flash-Next-oQ3.5e-mtp` and `Qwen3.8-Flash-Next-oQ4e-mtp` are intentionally unrouted: each was downloaded because oMLX recommends it as the best match at a different `iogpu.wired_limit_mb` setting (see `AI/omlx/oMLX-Server.md`). Do not remove them as unused.

## Known local patches

- `.obsidian/plugins/opencode/main.js` carries a local patch (commit `99ac6b7`) for the Obsidian 1.15.1 / Electron canvas leading-space font bug that garbles the embedded OpenCode terminal. Do not revert it as vendored-code drift. If a plugin update overwrites it and the terminal garbles again, reapply the same change: four sites of `? "italic" : ""` → `? "italic" : "normal"`.

## Before committing

- Lint must pass with 0 issues: `npx markdownlint-cli2 "**/*.md"`.
- Never commit `.obsidian/workspace.json` or plugin `data.json` files (they are gitignored for a reason).
- Binary attachments (images, PDFs, audio, video) are Git LFS-tracked via `.gitattributes`; make sure `git-lfs` is installed before staging them.
- Do not rewrite git history or force-push unless explicitly asked.
- Before saying work is done, run the verification command and check its real output — a command you did not see output for did not execute. Never claim something is removed, fixed, or verified without the actual tool output in hand; if a tool call was not actually run, say so instead of summarising it as complete.
