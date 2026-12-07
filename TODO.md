# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Keep served context windows below native; raise only if a workload demands it.** Native lengths exceed the served ones (Qwen4: 1M native vs 262144 served; Qwen3.6, Qwen3.8×3, gemma: 262144 native vs 131072 served; Inkling: 1M native vs 131072 served). Do not raise to native — full native context would fill the KV cache unnecessarily. Revisit only when a workload (e.g. compaction over long sessions) actually hits the served cap. Context: [[oMLX]], model notes.

- [ ] **Confirm the client effort lists are intentional subsets.** The client declares `low, high, xhigh` (Qwen4) and `low, medium, high` (Qwen3.6, Inkling); the server offers `low, medium, high, xhigh, max` for all models. Align `opencode.json` or record the omissions as intentional. Context: [[OpenCode-Setup]], model notes.

- [ ] **Configure client output limits per model.** Qwen4 and Qwen3.8-Flash-Next allow 65536 server-side but OpenCode caps output at 32768; decide the limits deliberately (especially for xhigh runs, where the 16384 thinking budget counts toward the output) and align `opencode.json` with the model notes. Context: [[OpenCode-Setup]], model notes.

- [ ] **Evaluate Qwen3.6's server max tokens (16384).** `compaction` and `summary` summarize sessions up to 131k context on Qwen3.6; a 16384-token output cap may truncate. Raising max tokens does not affect the KV cache (unlike raising the context window), so the native-context concern does not apply. Context: [[Qwen3.6-35B-A3B-oQ4e-mtp]].

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].

- [ ] **Verify `scribe` (gemma) loads with the pinned models resident.** The three pinned models total ~95.7 GB, leaving ~21 GB of the ~108.7 GiB engine pool — under gemma-4-31B's 33.93 GB estimated size. Test a scribe run while Qwen4, Qwen3.6, and Inkling are resident; if oMLX cannot load gemma alongside the pins, decide between accepting slower scribe starts and unpinning Inkling. Context: [[oMLX]].
