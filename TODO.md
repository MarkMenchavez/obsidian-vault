# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Research the ideal step budgets for the `reviewer` and `specialist` agents.** The global config caps both at 16 steps, but their Playground charters set 50 (project files win on merge, so they run at 50 in Playground and 16 elsewhere). Research what step budget actually suits each role — review passes vs. escalation builds — and make the global config and the charters agree. Context: [[OpenCode-Agents]].

- [ ] **Evaluate raising `iogpu.wired_limit_mb` on the oMLX host.** oMLX recommends it; not done as of 2026-12-07. Raising it flips oMLX's best-match recommendation from Qwen3.8-Flash-Next oQ3.5e (90.7 GB) to oQ4e (100.3 GB) and unlocks bigger models — oMLX lists oQ6e (140.9 GB) as available, though oQ6e already runs fine without the raise. Research the right value and the trade-offs before changing it. Context: [[oMLX-Server]].
  - Research findings (2026-12-07): macOS caps GPU-wired memory at roughly 66–75% of unified memory by default. oMLX warns at startup when the limit is unset, and unset limits have been reported to cause first-token stalls after idle (jundot/omlx issues #5516 and #4040).
  - Changing it: `sudo sysctl iogpu.wired_limit_mb=<MiB>` on the Mac — **not persistent across reboots**; a LaunchDaemon is needed to make it stick. oMLX's admin UI enforces a 95% safety threshold; on a 128 GiB machine the highest realizable value under it is 124518 MiB (jundot/omlx issue #2800).
  - Open questions: what value oMLX itself proposes in its UI; whether the reported engine-pool ceiling (~108.7 GiB) is actually wired at runtime or capped lower by the default limit; whether the stall symptom (#4040) is visible on this setup.

- [ ] **Set the oMLX server default model to Qwen4-35B-A3B-oQ8e-mtp.** oMLX currently reports Qwen3.6-35B-A3B-oQ4e-mtp as its server default, but the harness config specifies Qwen4-35B-A3B-oQ8e-mtp as the default via the top-level `model` key — the two should agree. Research how to change the oMLX server default (admin API or app settings) and align them. Context: [[oMLX]], [[OpenCode-Setup]].
