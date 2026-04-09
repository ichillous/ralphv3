# Copilot repository instructions (Ralph-loop)

Primary workflow: use the Ralph-loop custom agents in `.github/agents/` for all engineering work beyond trivial one-line edits.

## Core principles

1. **Match existing conventions.** Do not introduce new frameworks, patterns, architectural layers, or formatting standards unless the repository already uses them. When in doubt, find three existing examples of the pattern you want to use.
2. **Minimal diffs only.** Every changed line must be justified by the task. No drive-by refactors, renames, comment rewrites, or formatting-only edits unless they are required to complete the task.
3. **Plan before you build.** For anything beyond a trivial edit, produce a short plan first (or route through `ralph-plan`). Plans must map acceptance criteria to verification steps.
4. **Spec before you plan.** When the task is underspecified, ambiguous, or missing acceptance criteria, produce a spec (via `ralph-spec`) before planning or implementing.
5. **Use real commands.** Always use the repository's actual commands for build/test/lint/typecheck. Discover them from repo files and record them in `.github/ralph/commands.md` so future work is faster. Never guess commands from memory.
6. **Never commit secrets.** Never paste secrets, tokens, API keys, or credentials into output. Assume all logs and outputs may be shared publicly.

## Workflow routing

| Situation | Route to |
|-----------|----------|
| Requirements unclear, acceptance criteria missing | `@ralph-spec` |
| Requirements clear, need implementation plan | `@ralph-plan` |
| Approved plan exists, ready to code | `@ralph-build` |
| Code complete, need quality gate | `@ralph-review` |
| Review passed, hygiene cleanup needed | `@ralph-tidy` |
| Unsure where to start or multi-stage work | `@ralph` (orchestrator) |

## Quality standards

- Every behavior change must have a corresponding test change.
- Every blocking review finding must be resolved before "done".
- All relevant repo checks (test/lint/typecheck/build) must pass before "done".
- Changes must be documented where the repo expects (tests, docs, changelog) without noise.

## Ralph-loop shared contract

Follow `.github/ralph/protocol.md` for: stage gates, the single handoff record format, iteration limits, escalation criteria, and stop conditions. This is the single source of truth for all agent behavior.
