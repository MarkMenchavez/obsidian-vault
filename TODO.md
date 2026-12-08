# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Align client effort lists with the models' real effort levels.** Findings (model cards/chat templates; oMLX's per-model `reasoning_levels` corroborate): Qwen4 = `off, low, high, xhigh` — its template rejects `medium`; Qwen3.8 ×3 = `low, medium, xhigh` — template raises on anything else, so no `high`; Qwen3.6 and gemma = binary thinking, no effort levels; Inkling = `none, minimal, low, medium, high, xhigh, max` (numeric 0.0–0.99, default high). Client deltas: Qwen4 now declares `off, low, high, xhigh` and Qwen3.8 ×3 `low, medium, xhigh` — both aligned with the real ladders (the `medium`/`high` added earlier today were removed). Still open: Qwen3.6's `low/medium/high` (oMLX abstractions over binary thinking) and Inkling's `low/medium/high` (a genuine subset of its `none→max` ladder); gemma's toggle-only list already matches its binary thinking. Context: [[OpenCode-Setup]], model notes.

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].
