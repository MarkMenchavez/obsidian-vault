# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].
- [ ] **Add a Playground project note.** `~/Projects/Playground` is the next project to document (it holds the agent charters referenced by [[OpenCode-Agents]]). Create `Projects/Playground.md` following the [[dotfiles]] note's pattern.
- [x] **Document the VS Code AI chat → oMLX integration.** VS Code's AI chat is configured to use oMLX-hosted models — a second client besides OpenCode. Record how it is wired (endpoint, model selection) and where its config lives; consider a dedicated client note (cf. [[OpenCode-Harness]]) if more non-OpenCode clients appear. Context: [[oMLX]]. Resolved — config lives in the dotfiles `vscode/` folder (symlinked into VS Code); see [[VSCode-Chat-Models]].
