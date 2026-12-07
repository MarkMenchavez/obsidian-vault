# TODO

Open questions and follow-ups for the vault and the OpenCode setup. Check items off when resolved; remove or move resolved items into the relevant note.

- [ ] **Research the ideal step budgets for the `reviewer` and `specialist` agents.** The global config caps both at 16 steps, but their Playground charters set 50 (project files win on merge, so they run at 50 in Playground and 16 elsewhere). Research what step budget actually suits each role — review passes vs. escalation builds — and make the global config and the charters agree. Context: [[OpenCode-Agents]].

- [ ] **Evaluate raising `iogpu.wired_limit_mb` on the oMLX host.** oMLX recommends it; not done as of 2026-12-07. Raising it flips oMLX's best-match recommendation from Qwen3.8-Flash-Next oQ3.5e (90.7 GB) to oQ4e (100.3 GB) and unlocks bigger models — oMLX lists oQ6e (140.9 GB) as available, though oQ6e already runs fine without the raise. Research the right value and the trade-offs before changing it. Context: [[oMLX-Server]].
