# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Align client effort lists with the models' real effort levels.** Findings (model cards/chat templates; oMLX's per-model `reasoning_levels` corroborate): Qwen4 = `off, low, high, xhigh` — its template rejects `medium`; Qwen3.8 ×3 = `low, medium, xhigh` — template raises on anything else, so no `high`; Qwen3.6 and gemma = binary thinking, no effort levels; Inkling = `none, minimal, low, medium, high, xhigh, max` (numeric 0.0–0.99, default high). Client deltas: Qwen4 declares `medium` and Qwen3.8 ×3 declare `high` — added today; before that the lists mirrored the real ladders exactly. oMLX accepts the extra values (maps them internally), but the models lack those levels; Qwen3.6's `low/medium/high` are oMLX abstractions over binary thinking; Inkling's `low/medium/high` is a genuine subset. Decide: revert to the real ladders or keep the oMLX budget steps. Context: [[OpenCode-Setup]], model notes.

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].
