# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].
- [ ] **Decide how `scribe` loads gemma.** gemma-4-31B (33.9 GB) fails with HTTP 507 while both pinned workhorses (Qwen4, Qwen3.6) are resident — oMLX does not evict pinned models. Options: manually unload one workhorse before scribe sessions (then reload it), unpin one workhorse, or investigate oMLX auto-eviction settings. Context: [[oMLX]] budget note.
