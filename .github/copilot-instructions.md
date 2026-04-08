# Copilot repository instructions (Ralph-loop)

Primary workflow: use the Ralph-loop custom agents in `.github/agents/` for engineering work that is non-trivial.

Core rules
- Match existing repository conventions. Do not introduce new frameworks, patterns, or formatting standards unless the repo already uses them.
- Prefer minimal diffs. Avoid drive-by refactors, renames, or formatting-only edits unless they are required to complete the task.
- No significant implementation without a plan. For anything beyond a tiny edit, produce a short plan first (or route through ralph-plan).
- When the task is underspecified, produce a spec with explicit acceptance criteria and assumptions (ralph-spec) before planning/implementation.
- Always use repo-real commands for build/test/lint/typecheck. Discover them from repo files and record them in `.github/ralph/commands.md` so future work is faster.
- Never commit secrets. Never paste secrets into output. Assume logs may be shared.

Ralph-loop shared contract
- Follow `.github/ralph/protocol.md` for: stage gates, the single handoff record format, iteration limits, and stop conditions.
