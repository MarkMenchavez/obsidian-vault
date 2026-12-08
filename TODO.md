# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].
- [ ] **Decide whether Qwen3.8 ×3 should get a `#off` variant.** `reasoning_effort: off` works at the oMLX level for all three quants (verified), but the client declares no `#off` (effort list `low, medium, xhigh`; `toggle: true` builds nothing on its own). Adding `off` to each effort list would build a working variant (the Qwen4 pattern). No agent needs it today. Context: [[OpenCode-Setup]].
