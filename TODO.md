# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].
- [ ] **Add a Playground project note.** `~/Projects/Playground` is the next project to document (it holds the agent charters referenced by [[OpenCode-Agents]]). Create `Projects/Playground.md` following the [[dotfiles]] note's pattern.
- [ ] **Decide how to store the vault remote's PAT.** The remote intentionally authenticates with a fine-grained PAT (not the user's GitHub password) so agents can commit/push to this repo without the user's credentials — keep that property. Open question: the PAT currently sits in plaintext in `.git/config` (embedded in the remote URL); decide whether to keep it there or move it to a git credential helper while preserving agent access.
- [ ] **Check whether VS Code resolves `{env:...}` placeholders.** The OpenCode provider config uses `{env:OMLX_BASE_URL}` / `{env:OMLX_API_KEY}`; it is unclear whether VS Code's OpenCode integration resolves them. The oMLX IP and API key are exported from `~/.bashrc`, so the environment variables exist either way — the open question is whether VS Code picks them up or the values must be inlined. Context: [[OpenCode-Setup]].
