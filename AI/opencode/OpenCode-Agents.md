# OpenCode Agents

Reference for the agent personas used with the harness: who they are, what each does, and where their definitions live. In OpenCode terms these are *agents* — named profiles combining a system prompt, model, and permissions. Which model each agent runs see [[OpenCode-Setup]]; the inference engine is [[oMLX]]; the harness itself is [[OpenCode-Harness]].

## Roster

| Agent | Role | Mode | Model (global config) | Steps |
| --- | --- | --- | --- | --- |
| general | Research and multi-step work | subagent | Qwen4-35B-A3B (low) | 12 |
| explore | Search and read code or web sources, no edits | subagent | Qwen4-35B-A3B (low) | 12 |
| title | Session titles | hidden | Qwen4-35B-A3B (off) | 2 |
| summary | Summarization | hidden | Qwen4-35B-A3B (off) | 4 |
| compaction | Context compaction | hidden | Qwen4-35B-A3B (low) | 4 |
| plan | Technical planner — analysis and incremental plans | primary | Qwen4-35B-A3B (high) | — |
| build | Implementation engineer — writes, builds, tests | primary | Qwen4-35B-A3B (low) | — |
| debugger | Defect isolation and root-cause analysis | primary | Qwen4-35B-A3B (high) | — |
| reviewer | Independent code review and QA | primary | Inkling-2-Mini (low) | — |
| architect | Principal architect — structure, boundaries, decisions | primary | Qwen4-35B-A3B (high) | — |
| specialist | Escalation builder for complex requirements | primary | Qwen3.8-Flash-Next-oQ6e (xhigh) | — |
| scribe | Technical writer — docs, ADRs, agent context | primary | gemma-4-31B-it | — |

## Persona details

The seven primary personas carry full charters (system prompt, description, permissions) in the Playground project; the global config only pins their model.

### plan

Senior .NET 10 technical planner. Analyzes requirements, investigates the repository, and produces practical, incremental plans. Read-only except `TODO.md`; may launch `explore` and `general`.

### build

Senior .NET 10 implementation engineer. Writes, builds, and tests code within approved scope, following the repository's actual architecture. Git commits and history-rewriting commands ask for approval; pushes are denied.

### debugger

Senior .NET 10 debugging and root-cause analysis engineer. Isolates defects, reproduces failures, and applies minimal, verified fixes with scientific rigor.

### reviewer

Independent code reviewer and QA specialist. Assesses completed implementations only — the output of `build`, `specialist`, or `debugger` — for correctness, security, performance, tests, and convention compliance. Read-only except `TODO.md`; git inspection and `dotnet build`/`test` allowed, other shell commands ask. 50 steps in Playground; the global config no longer pins a step budget.

### architect

Principal .NET 10 architect. Reviews repository structure, layering, boundaries, data access, APIs, and technical decisions; advises while the user decides. Read-only except `docs/` and `TODO.md`, with `dotnet build`/`test` verification.

### specialist

Escalation builder — the more powerful but slower builder, invoked for complex requirements that exceed `build`. Defect isolation belongs to `debugger` (it stops and reports defects instead of fixing them); `reviewer` audits its output. 50 steps in Playground; the global config no longer pins a step budget. It is invoked only when Qwen4 cannot do the job — a fallback, not a daily driver; that rationale is why it stays on Qwen3.8-Flash-Next-oQ6e despite the slower serving path (MoE expert + SSD offload).

### scribe

Technical writer and documentation specialist. Simplifies, reviews, and maintains the repository's Markdown — docs, ADRs, and agent context including the `.opencode/` charters and skills. Edit permissions limited to documentation paths. 50 steps (Playground charter).

### Built-ins and maintenance agents

- `general` and `explore` are OpenCode's built-in subagents, re-routed to Qwen4 at `low` effort with a 12-step cap. `general` handles research and multi-step work (it cannot launch further subagents); `explore` searches and reads without editing.
- `title` and `summary` are hidden maintenance agents on Qwen4 with reasoning off (`#off`); `compaction` runs Qwen4 at `low` effort — none are selectable directly. `compaction` drives the 15% auto-compaction buffer.
- No agent routes to Qwen3.6-35B-A3B-oQ4e-mtp anymore: it stays defined in the provider's model list for manual or project-level use — see [[Qwen3.6-35B-A3B-oQ4e-mtp]].
- Playground also overrides the built-in `build` and `plan` with .NET charters (above); outside Playground they run OpenCode's default prompts with the globally assigned models.

## Where definitions live

| Element | Location |
| --- | --- |
| Model, effort, and steps per agent | `~/.config/opencode/opencode.json` (global) |
| Persona prompts, descriptions, permissions | `~/Projects/Playground/.opencode/agents/*.md` |
| Built-in agent behavior | OpenCode itself |

Project agent files merge over the global config and win on conflicts — the 50-step Playground charters for `reviewer` and `specialist` now stand alone, since the global config's competing 16-step pins were removed. Outside Playground the five custom personas have no charter: they exist as model presets with OpenCode's default agent behavior and its default step limit.
