# VS Code Chat Models

*The VS Code chat language-model config — a custom oMLX endpoint that exposes the local models to VS Code's chat.*

VS Code talks to oMLX directly through a custom OpenAI-compatible chat endpoint. The configuration lives in `chatLanguageModels.json`, version-controlled in the dotfiles repo and symlinked into VS Code's user config — see [[dotfiles]] for the wiring.

## File and wiring

| Setting | Value |
| --- | --- |
| VS Code path | `~/.config/Code/User/chatLanguageModels.json` |
| Symlink target | `~/Projects/dotfiles/vscode/chatLanguageModels.json` |
| Format | JSON array of provider objects |

The file is a symlink into the dotfiles repo, so edits are version-controlled. See [[dotfiles]] for the symlink convention and new-device setup.

## Provider

| Setting | Value |
| --- | --- |
| Name | oMLX |
| Vendor | `customendpoint` |
| API type | `chat-completions` |
| Base URL | `http://10.0.2.2:8000` — set per model |
| API key | VS Code secret, referenced as `${input:chat.lm.secret.-45871a3a}`; the key itself is not stored in the file |

## Models

All seven oMLX-served models are exposed. Context and output limits mirror oMLX's live per-model config (served context window and `max_tokens`); the dotfiles file is the source of truth and live values come from [[oMLX]].

| Model | Display name | maxInputTokens | maxOutputTokens | Tools | Vision |
| --- | --- | --- | --- | --- | --- |
| Qwen4-35B-A3B-oQ8e-mtp | Qwen4-35B-A3B (oQ8e-mtp) | 262144 | 32768 | Yes | Yes |
| Qwen3.6-35B-A3B-oQ4e-mtp | Qwen3.6-35B-A3B (oQ4e-mtp) | 131072 | 16384 | Yes | Yes |
| Qwen3.8-Flash-Next-oQ6e-mtp | Qwen3.8-Flash-Next (oQ6e-mtp) | 131072 | 32768 | Yes | Yes |
| Qwen3.8-Flash-Next-oQ4e-mtp | Qwen3.8-Flash-Next (oQ4e-mtp) | 131072 | 32768 | Yes | Yes |
| Qwen3.8-Flash-Next-oQ3.5e-mtp | Qwen3.8-Flash-Next (oQ3.5e-mtp) | 131072 | 32768 | Yes | Yes |
| gemma-4-31B-it-oQ8e-mtp | Gemma4-31B-it (oQ8e-mtp) | 262144 | 32768 | Yes | Yes |
| Inkling-2-Mini-oQ4e-mtp | Inkling-2-Mini (oQ4e-mtp) | 131072 | 16384 | Yes | Yes |

Every model is a vision-language (`vlm`) endpoint with tool calling enabled. Per-model server-side settings live in the sibling notes under `AI/models/`.

## Related

- [[oMLX]] — the inference engine these models are served by
- [[dotfiles]] — the config repo holding this file and the symlink wiring
- [[OpenCode-Setup]] — the parallel OpenCode provider config for the same oMLX models
