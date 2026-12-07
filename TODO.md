# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Confirm the client effort lists are intentional subsets.** Verified against oMLX: any of `low, medium, high, xhigh, max` is accepted on every model (probed Qwen3.6 `medium` and Qwen4 `max`), so the client lists are pure client-side curation. Differences per model: Qwen3.8: routed oQ6e now declares `low, medium, high, xhigh` (`high` added client-side, beyond its oMLX-configured `low/medium/xhigh`); the two spare quants still declare `low, medium, xhigh`, mirroring their server config; gemma declares no efforts, matching its binary `off/on` levels; Qwen3.6 and Inkling declare `low, medium, high`, omitting `xhigh`/`max` — consistent with their fast-work and reviewer roles; Qwen4 declares `low, medium, high, xhigh` (`medium` added deliberately), omitting only `max`. Decide: record the remaining omissions (`max` on Qwen4; `xhigh`/`max` on Qwen3.6 and Inkling) as intentional, or align `opencode.json` further. Context: [[OpenCode-Setup]], model notes.

- [ ] **Configure client output limits per model.** Qwen4 resolved: server max tokens lowered 65536 → 32768 to match OpenCode's client cap. Remaining mismatch: Qwen3.8-Flash-Next allows 65536 server-side but OpenCode caps output at 32768 — decide deliberately; thinking budgets count toward the output cap (oQ6e's is now 24576, so an xhigh run leaves ~8k tokens for the answer). gemma (32768), Qwen3.6 and Inkling (16384) already match client and server. Context: [[OpenCode-Setup]], model notes.

- [ ] **Evaluate Qwen3.6's server max tokens (16384).** `compaction` and `summary` summarize sessions up to 131k context on Qwen3.6; a 16384-token output cap may truncate. Raising max tokens does not affect the KV cache (unlike raising the context window), so the native-context concern does not apply. Context: [[Qwen3.6-35B-A3B-oQ4e-mtp]].

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].
