# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Align client effort lists with the models' real effort levels.** Per model cards/chat templates: Qwen4 = `low, high, xhigh` + off (no `medium` — its template rejects it); Qwen3.8 ×3 = `low, medium, xhigh` (no `high` — template rejects it); Qwen3.6 and gemma = binary thinking, no effort levels; Inkling = `none, minimal, low, medium, high, xhigh, max` (default high). Client deltas: Qwen4 declares `medium` and Qwen3.8 ×3 declare `high` — added today, not real model levels (oMLX accepts and maps them, but the models lack them); Qwen3.6's `low/medium/high` are oMLX abstractions over binary thinking; Inkling's `low/medium/high` is a genuine subset. Decide: revert to the real ladders or keep the oMLX budget steps. Context: [[OpenCode-Setup]], model notes.

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].
