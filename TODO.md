# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Research the ideal step budgets for the `reviewer` and `specialist` agents.** The global config caps both at 16 steps, but their Playground charters set 50 (project files win on merge, so they run at 50 in Playground and 16 elsewhere). Research what step budget actually suits each role — review passes vs. escalation builds — and make the global config and the charters agree. Context: [[OpenCode-Agents]].

- [ ] **Evaluate raising `iogpu.wired_limit_mb` on the oMLX host.** oMLX recommends it; not done yet. Raising it flips oMLX's best-match recommendation from Qwen3.8-Flash-Next oQ3.5e (90.7 GB) to oQ4e (100.3 GB) and unlocks bigger models — oMLX lists oQ6e (140.9 GB) as available, though oQ6e already runs fine without the raise. Research the right value and the trade-offs before changing it. Context: [[oMLX-Server]].
  - Research findings: macOS caps GPU-wired memory at roughly 66–75% of unified memory by default. oMLX warns at startup when the limit is unset, and unset limits have been reported to cause first-token stalls after idle (jundot/omlx issues #5516 and #4040).
  - Changing it: `sudo sysctl iogpu.wired_limit_mb=<MiB>` on the Mac — **not persistent across reboots**; a LaunchDaemon is needed to make it stick. oMLX's admin UI enforces a 95% safety threshold; on a 128 GiB machine the highest realizable value under it is 124518 MiB (jundot/omlx issue #2800).
  - Deployment caveat: the Mac is an interactive workstation, not headless — macOS and desktop apps share the 128 GB. oMLX's 95% proposal assumes it can use all the memory; the right wired limit must leave headroom for macOS and other host workloads. Context: [[oMLX-Server]].
  - The oMLX API alone cannot verify the sysctl: `/admin/api/global-settings` reports a nonzero effective wired limit (~107.5 GiB) and `omlx_wired_limit_request_bytes` = 124518 MiB — the 95%-cap value above — even though `sysctl iogpu.wired_limit_mb` is unset (0, verified on the host). The reported values are oMLX's effective limit and request, not the sysctl value; check `sysctl iogpu.wired_limit_mb` on the Mac directly. This also answers the first open question: oMLX proposes the 95% cap.
  - Open questions: whether the reported engine-pool ceiling (~108.7 GiB) is actually wired at runtime or capped lower by the default limit; whether the stall symptom (#4040) is visible on this setup.

- [ ] **Verify the reasoning parser for Inkling-2-Mini.** Configured as `qwen_3`, but the model's config type is `inkling2_loop` (not a Qwen architecture) — confirm the parser matches the model, or find oMLX's dedicated parser for it. Context: [[Inkling-2-Mini-oQ4e-mtp]], [[oMLX]].

- [ ] **Keep served context windows below native; raise only if a workload demands it.** Native lengths are twice the served ones (Qwen4 and Inkling: 1M native vs 262144/131072 served; Qwen3.6, Qwen3.8×3, gemma: 262144 native vs 131072 served). Do not raise to native — full native context would fill the KV cache unnecessarily. Revisit only when a workload (e.g. compaction over long sessions) actually hits the served cap. Context: [[oMLX]], model notes.

- [ ] **Update `opencode.json` client capabilities where they mismatch the live server.** Inkling-2-Mini is a reasoning model, but the client declares its reasoning as supported without toggle or effort levels — verify what the server exposes for it and align the capabilities (and the note's OpenCode section). Also confirm the Qwen4 (`low, high, xhigh`) and Qwen3.6 (`low, medium, high`) effort lists are intentional subsets of the server's options (`low, medium, high, xhigh, max`), or align them. Context: [[OpenCode-Setup]], [[Inkling-2-Mini-oQ4e-mtp]].

- [ ] **Raise TTLs for the working-set models.** gemma (300 s) and Inkling-2-Mini (300 s) — and possibly Qwen3.8-Flash-Next (600 s) — reload from disk after every build/review gap; consider 14400 s like Qwen4/Qwen3.6. Check engine-pool headroom first (two models loaded ≈ 83.6 GB of the ~116.8 GB ceiling); interacts with the `iogpu.wired_limit_mb` item above. Context: model notes, [[oMLX]].

- [ ] **Reassign the `debugger` agent to Qwen4-35B-A3B at high effort.** Root-cause analysis on Inkling-2-Mini (smallest model, 16-step cap, 16384 output limit) may be underpowered; Qwen4 oQ8e is fully resident (57.8 GB). Evaluate and update the routing in `opencode.json`. Context: [[OpenCode-Setup]], [[OpenCode-Agents]].

- [ ] **Configure client output limits per model.** Qwen4 and Qwen3.8-Flash-Next allow 65536 server-side but OpenCode caps output at 32768; decide the limits deliberately (especially for xhigh runs, where the 16384 thinking budget counts toward the output) and align `opencode.json` with the model notes. Context: [[OpenCode-Setup]], model notes.

- [ ] **Evaluate Qwen3.6's server max tokens (16384).** `compaction` and `summary` summarize sessions up to 131k context on Qwen3.6; a 16384-token output cap may truncate. Raising max tokens does not affect the KV cache (unlike raising the context window), so the native-context concern does not apply. Context: [[Qwen3.6-35B-A3B-oQ4e-mtp]].

- [ ] **Evaluate enabling chunked prefill on oMLX.** `scheduler.chunked_prefill` is currently `false`; enabling it may speed up long prefills (relevant at Qwen4's 262k window). Test before/after. Context: [[oMLX]].

- [ ] **Align oMLX's configured default model with the harness default (Qwen4-35B-A3B-oQ8e-mtp).** oMLX reports Qwen3.6-35B-A3B-oQ4e-mtp as its configured default (`/health`), but with `model_fallback` off it is never routed to — OpenCode names its model explicitly, so the mismatch has no effect on API inference. Decide whether to align oMLX's default anyway (e.g. for the oMLX app UI); the admin API exposes no field for it (see findings below). Context: [[oMLX]], [[OpenCode-Setup]].
  - Research findings: no admin API field exposes or sets the server default model — it is absent from `/admin/api/global-settings` and `/admin/api/server-info`; only `/health` reports it. Changing it likely requires the oMLX app UI.
