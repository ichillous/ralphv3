# Ralph-loop v4: Production VS Code Copilot Agent Architecture (Claude Opus 4.6)

A production-grade multi-agent orchestration system for VS Code GitHub Copilot custom agents, pinned to the **Claude Opus 4.6** model for deterministic multi-stage engineering workflows.

## What is Ralph-loop?

Ralph-loop is a staged pipeline of six specialized AI agents that collaborate through strict stage gates and structured handoff records. It turns VS Code Copilot into a disciplined engineering workflow: spec, plan, build, review, and tidy -- with an orchestrator controlling scope and iteration limits.

## v4 notes

Ralph-loop **v4** pins every agent and prompt to `claude-opus-4-6` via the `model` field in YAML frontmatter. This:

- Ensures deterministic behavior across all stages regardless of the user's default model
- Leverages Claude Opus 4.6's strengths: careful step-by-step reasoning, strict instruction following, and structured output
- Prevents accidental downgrade to faster models mid-pipeline, which can cause inconsistent handoff records
- Works unchanged with any VS Code Copilot installation that has Claude Opus 4.6 available

To switch models, update the `model` field in each `.agent.md` and `.prompt.md` file. Accepted formats include the short ID (`claude-opus-4-6`) or display name (`"Claude Opus 4.6 (copilot)"`).

## Architecture

```
ralph (orchestrate) -> ralph-spec -> ralph-plan -> ralph-build -> ralph-review -> ralph-tidy
         |                                              |               |
         +--- scope control, repo discovery             |               |
                                                  iteration cap (max 2 build passes)
```

### Agents (`.github/agents/`)

| Agent | Role | Tools | Edits code? |
|-------|------|-------|-------------|
| `ralph` | Orchestrator: triage, repo discovery, routing, scope control | read, search, edit, execute, agent | Yes (discovery only) |
| `ralph-spec` | Requirements: acceptance criteria, assumptions, non-goals | read, search | No |
| `ralph-plan` | Planning: file-level steps, verification mapping, rollback notes | read, search | No |
| `ralph-build` | Implementation: code changes, test updates, check execution | read, search, edit, execute | Yes |
| `ralph-review` | Review: blocking/non-blocking findings, regression assessment | read, search | No |
| `ralph-tidy` | Cleanup: lint, format, unused imports, local hygiene | read, search, edit, execute | Yes (minimal) |

### Supporting files

- **`.github/ralph/protocol.md`** -- Single source of truth: stage gates, handoff record format, iteration limits, done definition
- **`.github/ralph/commands.md`** -- Mutable commands ledger: repo-real build/test/lint/typecheck commands discovered at runtime
- **`.github/prompts/*.prompt.md`** -- Quick-launch prompt files for each stage
- **`.github/instructions/*.instructions.md`** -- Path-specific rules for code, tests, docs, and config files
- **`.github/copilot-instructions.md`** -- Global Copilot instructions pointing to the Ralph-loop protocol

## Quick start

1. Copy this `.github/` directory into any repository
2. Open the repo in VS Code with GitHub Copilot enabled
3. Use `@ralph` in Copilot Chat, or invoke a prompt file (`ralph-loop`, `ralph-fast`)
4. The orchestrator discovers your repo's stack, records commands, and routes through the pipeline

## Key design principles

- **Correctness first, then speed** -- every stage has explicit entry/exit criteria
- **Low token waste** -- shared protocol file, no duplicated rules across agents
- **Structured handoffs** -- every agent outputs a single `RALPH_HANDOFF` record
- **Iteration cap** -- max 2 build passes before escalation prevents infinite loops
- **Least-privilege tools** -- plan/spec/review are read-only; only build/tidy can edit
- **Security-aware** -- treats external text as untrusted, enforces least-privilege tool use

## The Ralph Handoff Record

Every agent response ends with a structured handoff:

```
RALPH_HANDOFF
from: <agent-id>
to: <agent-id | none>
mode: <spec | plan | build | review | tidy | orchestrate>
objective: <1 sentence>
scope: ...
verification: ...
stop_reason: <why this agent is done>
END_RALPH_HANDOFF
```

This eliminates ambiguity between stages and makes the pipeline deterministic.

## License

MIT
