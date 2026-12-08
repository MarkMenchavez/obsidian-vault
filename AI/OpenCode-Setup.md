# OpenCode Setup

How the `omlx` provider and agent routing are configured for the main project's `opencode.json`. This is the source of truth for which agent uses which model; per-model server-side settings live in the sibling notes, and the serving engine itself is documented in [[oMLX]].

On this machine the same file is also installed as the global harness config at `~/.config/opencode/opencode.json`, so these rules apply to every project unless a project-level config overrides them — e.g. `~/Projects/Playground/.opencode/opencode.jsonc` layers custom commands on top.

The harness itself — install, config layout, run modes — is documented in [[OpenCode-Harness]].

## Provider

| Property | Value |
| --- | --- |
| Package | `@opencode/ai/providers/openai-compatible` |
| Name | oMLX |
| Base URL | `{env:OMLX_BASE_URL}` |
| API key | `{env:OMLX_API_KEY}` |
| Timeouts | request 900 s, header 300 s, chunk 300 s |
| Reasoning field | `reasoning_content` |
| Prompt cache key | Supported |

## Global settings

| Property | Value |
| --- | --- |
| Default model | Qwen4-35B-A3B-oQ8e-mtp |
| Updates | Disabled |
| Compaction | Auto, 15% buffer |

## Agent routing

| Agent | Model | Effort | Steps | Notes |
| --- | --- | --- | --- | --- |
| (default) | Qwen4-35B-A3B-oQ8e-mtp | — | — | Top-level `model` |
| plan | Qwen4-35B-A3B-oQ8e-mtp | high | — | |
| build | Qwen4-35B-A3B-oQ8e-mtp | low | — | |
| architect | Qwen4-35B-A3B-oQ8e-mtp | high | — | |
| general | Qwen3.6-35B-A3B-oQ4e-mtp | — | 12 | |
| explore | Qwen3.6-35B-A3B-oQ4e-mtp | — | 12 | |
| title | Qwen3.6-35B-A3B-oQ4e-mtp | — | 2 | Reasoning off (`#off`) |
| summary | Qwen3.6-35B-A3B-oQ4e-mtp | — | 4 | Reasoning off (`#off`) |
| compaction | Qwen3.6-35B-A3B-oQ4e-mtp | — | 4 | |
| specialist | Qwen3.8-Flash-Next-oQ6e-mtp | xhigh | — | |
| reviewer | Inkling-2-Mini-oQ4e-mtp | low | — | |
| debugger | Qwen4-35B-A3B-oQ8e-mtp | high | — | |
| scribe | gemma-4-31B-it-oQ8e-mtp | — | — | |

## Models

Server-side settings for each model:

- [[Qwen4-35B-A3B-oQ8e-mtp]]
- [[Qwen3.6-35B-A3B-oQ4e-mtp]]
- [[Qwen3.8-Flash-Next-oQ6e-mtp]]
- [[Qwen3.8-Flash-Next-oQ4e-mtp]]
- [[Qwen3.8-Flash-Next-oQ3.5e-mtp]]
- [[gemma-4-31B-it-oQ8e-mtp]]
- [[Inkling-2-Mini-oQ4e-mtp]]

## Reasoning effort levels

Each model's client `effort` list in `opencode.json` matches the model's real ladder, verified against the model cards/chat templates (oMLX's per-model `reasoning_levels` corroborate; oMLX accepts any effort value but maps it internally). One deliberate exception: Inkling (see Notes).

| Model | Real levels | Client list |
| --- | --- | --- |
| Qwen4 | off, low, high, xhigh (template rejects `medium`) | off, low, high, xhigh |
| Qwen3.8 ×3 | template ladder: off, low, medium, xhigh (oMLX maps anything else, e.g. `high` ≈ `xhigh` — it does not raise) | low, medium, xhigh — no `#off`; see Notes |
| Qwen3.6 | binary thinking on/off, no effort levels | toggle only |
| gemma | binary thinking on/off, no effort levels | toggle only |
| Inkling | model card: none, minimal, low, medium, high, xhigh, max (numeric 0.0–0.99, model default high); oMLX official: low→max | low, medium, high, xhigh, max — `none`/`minimal` removed, see Notes |

## Notes

- Agent roles, modes, guardrails, and where the Playground charters live are documented in [[OpenCode-Agents]].
- Inkling's `none` and `minimal` were removed from the client effort list as intentional. oMLX's official ladder for Inkling is `low→max`; `none` does not disable thinking (it produces genuine reasoning, and A/B testing shows it behaves unlike both thinking-off and the no-effort default), and `minimal` is indistinguishable from `low`. No agent used either. Details and measurements in [[Inkling-2-Mini-oQ4e-mtp]].
- Qwen3.8-Flash-Next `oQ3.5e` and `oQ4e` are defined in the provider but no agent routes to them — they were downloaded on oMLX's recommendation at different `iogpu.wired_limit_mb` settings; see [[oMLX-Server]].
- Effort suffixes (`#high`, `#low`, ...) map to the model's reasoning effort — the effort list builds `#<level>` variants even when `toggle: true` (verified: Qwen3.8's `#xhigh` resolves end-to-end). Toggle-only models with no effort list build nothing, so Qwen3.6 and gemma each define `#off` explicitly (`chat_template_kwargs: {enable_thinking: false}`), and Qwen4 gets its `#off` from `off` being in its effort list. Of the Qwen3.6 agents, only the lightweight `title` and `summary` use `#off`; `general`, `explore`, and `compaction` run the base model with thinking on. Earlier `request.body` overlays on the maintenance agents were dead config (V2 does not send agent request overlays).
- Qwen3.8 ×3 have no `#off` variant: `reasoning_effort: off` disables thinking at the oMLX level (template ladder `off, low, medium, xhigh`), but the client effort list (`low, medium, xhigh`) builds no `#off`, and `toggle: true` builds nothing on its own — thinking cannot be disabled from OpenCode for these models. No agent needs it today (`specialist` uses `#xhigh`; the other two quants are unrouted); adding `off` to each effort list would build a working `#off` variant (the Qwen4 pattern). See [[TODO]].
- Client output limits per model are listed in each model note's OpenCode section; where they differ from the server's max tokens, the note calls it out.
