# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].
- [ ] **Add a Playground project note.** `~/Projects/Playground` is the next project to document (it holds the agent charters referenced by [[OpenCode-Agents]]). Create `Projects/Playground.md` following the [[dotfiles]] note's pattern.
- [ ] **Watch for Inkling-2 requests from an unidentified client.** Context: [[oMLX]].
  - **What was seen (Dec 9):** ~12 requests hit [[Inkling-2-Mini-oQ4e-mtp]] — prompts 87k–128k tokens with constant `max_tokens=19661` (= 15% of its 131072 context), plus one 512-token probe at 02:59.
  - **Not from this VM's opencode:** no DB/log traces; last local use Dec 8 13:03. The VS Code terminal theory did not hold up (no opencode activity on this VM beyond the main session; VS Code chat uses 16384 for Inkling).
  - **When it stopped:** ~14:35, right after VS Code was closed — likely coincidental (client exhausting retries). The Dec 9 VM + Mac reboot also clears the orphaned Obsidian-plugin opencode TUI (24 h uptime, idle) — the last local suspect.
  - **Watcher:** `omlx-inkling-watch.service` (systemd user, linger enabled) appends every event to `~/.local/state/omlx-inkling-watch/events.log` with a desktop notification.
  - **If events recur while nothing of yours is running:** check the Mac (`lsof -i :8000`, oMLX console access logs, a Mac-side opencode DB), then rotate the oMLX API key.
  - **Caveat — Try Omarchy proxies VM traffic:** the Try Omarchy app (QEMU host, `/Applications/Try Omarchy.app/.../bin/Try`) proxies all guest→oMLX traffic via SLIRP, so Mac-side `lsof` shows VM traffic as its own localhost connection — it is a proxy, not a client.
  - **When the watcher fires:** run `lsof -i :8000` on the Mac immediately — a connection from the Try Omarchy runtime means the client is inside the VM; any other process is the client. Also check the oMLX GUI's chat page and bench feature on the Mac.
- [ ] **Decide how to store the vault remote's PAT.** The remote intentionally authenticates with a fine-grained PAT (not the user's GitHub password) so agents can commit/push to this repo without the user's credentials — keep that property. Open question: the PAT currently sits in plaintext in `.git/config` (embedded in the remote URL); decide whether to keep it there or move it to a git credential helper while preserving agent access.
- [ ] **Check whether VS Code resolves `{env:...}` placeholders.** The OpenCode provider config uses `{env:OMLX_BASE_URL}` / `{env:OMLX_API_KEY}`; it is unclear whether VS Code's OpenCode integration resolves them. The oMLX IP and API key are exported from `~/.bashrc`, so the environment variables exist either way — the open question is whether VS Code picks them up or the values must be inlined. Context: [[OpenCode-Setup]].
