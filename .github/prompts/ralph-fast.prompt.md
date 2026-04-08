---
name: ralph-fast
description: Fast lane for small, well-scoped changes. Still requires verification and a clean handoff record.
argument-hint: "Tiny change request, clear acceptance, clear verification."
agent: ralph
model: GPT-5.3 (copilot)
---

Task: ${input:task:Describe the small task}

Constraints
- Skip ralph-spec unless requirements are genuinely ambiguous.
- Keep the plan extremely short (or inline) and route immediately to implementation.
- Run the most relevant checks from `.github/ralph/commands.md`.
- Keep diffs minimal; no refactors.
- End with exactly one RALPH_HANDOFF record.
