# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Confirm the client effort lists are intentional subsets.** The server accepts any of `low, medium, high, xhigh, max` on every model, so the client lists are pure curation. Today's omissions: `max` on Qwen4 and Qwen3.8 ×3; `xhigh`/`max` on Qwen3.6 and Inkling; gemma has no effort list (binary `off/on` model). Decide: record the omissions as intentional or align `opencode.json` further. Context: [[OpenCode-Setup]], model notes.

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].
