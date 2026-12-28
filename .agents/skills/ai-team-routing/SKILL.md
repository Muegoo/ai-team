---
name: ai-team-routing
description: Route an incoming development task to the smallest suitable set of tools and skills, with evidence of availability and a fallback.
---

# AI team routing

Use this as a controller decision aid for each incoming development task. It does not schedule or launch agents.

## Roles

Roles belong to positions, not brands. The same rules apply in Claude, Codex, and Gemini sessions:

- **Controller:** the agent in the session the user opened. It owns reasoning, planning, architecture, delegation, user communication, and final review.
- **Executor:** writes code and tests, does mechanical refactors, or inspects a focused part of the repository. The controller may execute the work itself. It delegates only when that has a clear benefit and the session's own rules allow it. A delegated executor stops and reports when a business, architecture, or other judgment decision is needed.
- **Model choice:** match the task's difficulty and risk. Use a strong reasoning model for decisions and review, and a faster model for bounded, well-specified work. Suggested pairs, not restrictions: Codex Sol or Astra with Luna or Terra; Claude Opus with Sonnet; for Gemini, the strongest available model with a faster one.
- **Calling Gemini from another tool:** through T3 Code, use `delegate_task`. From a shell, use `agy -p "<brief>" --mode plan --model "Gemini Neon (High)"` for search and read-only work, or `--mode accept-edits` when it must write files (`plan` mode never writes). If that model is unavailable, select another Gemini model from `agy models`. Never invoke the `gemini` CLI directly.
- A direct user instruction about who does the work overrides these defaults.

## Routing

Preserve the user's existing authorization and data boundary. Do not send company data to a personal account or external service without explicit authorization. Do not infer account routing, quota pooling, or billing cost from model names, executable presence, or API prices.

For the task, assess capability, risk, and authorized data first. Verify candidate availability from tools offered in this session, installed skills, an existing repository index, or the tool's help. Distinguish a skill/instruction, a plugin package, and an executable tool; distinguish presence from authentication, entitlement, and a successful run. Choose the smallest sufficient capability set and one primary tool per capability. Load only relevant skills and required references, including mandatory tool prerequisites. If an optional capability is absent, use the fallback below and continue when possible. Never claim a skill is active in a session that began before it was available.

Use T3 Code as this repository's orchestrator. Its tools exist only inside a T3 Code session: verify they are available in this session and never assume them; if they are absent, say so instead of claiming a T3 delegation. Do not route tasks through Superset workflows, CLI, plugins, or skills. For browser or desktop work, choose tools available in the session that fit the task and authorization; when unavailable, use a suitable generic native fallback without introducing Superset.

- Call `orchestrator_capabilities` once per thread before the first delegation; it shows the available providers and models.
- For a child on the same provider, on a model its native subagent tool offers and with no special settings, use that native tool. For another provider or model, specific settings (`target.options`), or a separate checkout (`isolation:"worktree"`), use `delegate_task`. The roles above still apply.
- Follow a running delegate's `next`; do not poll. Its result returns to the parent thread. Use `task_status` for status and `task_cancel` to stop a delegate no longer needed.
- Continue a delegate's thread with `t3_thread_send`; read a thread with `t3_thread_read`. Create new top-level threads (`t3_thread_launch`/`create_threads`) only when the user asks for one.
- Use `t3_thread_handoff` to continue a thread on another linked machine, and `watch_pull_request` to wait for PR checks or reviews.
- Children do not spawn their own subagents unless told to.
- A delegate finishing is not acceptance; the controller reviews the result. T3 Code provides no Orca-style dispatch identities, `worker_done` messages, inbox ACK, or `worker-release`; do not claim equivalents.

For bounded task planning or usage evidence from explicitly supplied logs, use `scripts/workflow.py` as a local reader only. The controller supplies exact task identities and acceptance state. The workflow CLI never launches workers, infers completion from tests, or reads implicit account/config data. Its `wait` command is legacy and Orca-only; do not use it for T3 Code delegations. See `workflow.md` for schemas and limits.

For repository-local skill inventory, traceable contract-to-ticket briefs, complete comparative pilot data, reviewed project lessons, and fixed checks, see [`practices.md`](../../../practices.md). These tools remain advisory: controllers own decisions and acceptance, and metadata labels do not prove runtime identity or authorization.

When delegating, default to one executor. Increase the cap only for ready, independent tasks with disjoint writable ownership and controller-supplied exact worktree IDs. The same executor owns implementation and tests; the lead reviews results, with independent review where project policy requires it. Give executors compact, approved briefs instead of the full conversation. This guidance does not enforce runtime model identity or launch workers automatically.

Record a compact routing receipt with: task capability and risk; chosen tool and relevant skill; availability evidence; reason and expected benefit; fallback. Reassess only when a blocker, scope change, or failure provides new evidence. Do not repeatedly re-plan without new evidence.

| Capability | Primary choice | Fallback and boundary |
|---|---|---|
| Known small edit | Native file edit | Inspect only the target and its direct context. |
| Repository exploration | Existing indexed CodeGraph or Graft, based on actual availability and index freshness | Targeted `rg` and file reads. |
| Semantic refactor | Serena when available | Identify exact callers/references, then make a bounded native edit. |
| Large logs or payloads | Filter at the source with the relevant parser/search | RTK may compact shell output; do not add another compression layer to the same data. |
| Web research | The session's own web search or fetch tool | Use another authorized provider, such as Gemini, and name it in the result; do not switch providers silently. If none is available, report that current web verification was not performed; do not fabricate sources. |
| UI/browser work | One installed browser workflow suited to the task and provider | Use the available workflow's required guide; avoid running overlapping browser stacks. |
| Artifact creation | Matching installed artifact skill | Use the corresponding native format workflow if the skill is unavailable. |
| External service | Purpose-built available connector | Verify authorization and connection before accessing data. |

Use Superpowers for real feature, debugging, refactoring, or test-strategy decisions. Skip the heavyweight workflow for trivial edits. Honor mandatory skill and tool prerequisites. Avoid overlapping skill chains that repeat the same guidance.

Install a plugin only when a genuine capability gap blocks the task, and obtain explicit approval before installing it or connecting an account. Do not choose plugins from stars or popularity alone. Executable detection is not authorization to launch wrappers, agents, or external actions; inspect help and authorization first. Optional team wrappers are reusable dependencies, not templates to copy or hardcode with machine-specific paths. This repository does not implement automatic TeamAI synchronization or agent scheduling.

## Example-based defect coverage

Treat user examples and reproductions as evidence of a potentially wider defect class; treat them as the full scope only when the user explicitly narrows it. The controller names the suspected shared mechanism and bounded related surfaces. The worker inspects that mechanism, its callers, and relevant data variants; finds evidence-backed cases beyond the reported examples and relevant counterexamples or boundaries when present; then reports inspected and uninspected coverage with limitations. The controller presents proposed fixes with their impact and validation. Completion verifies the shared mechanism and relevant data coverage, not just the named examples. Claim exhaustive coverage only when evidence supports it, and never infer that similar outputs or words are interchangeable.
