---
name: ralph-fast
description: "Fast lane for small, well-scoped changes (1-3 files). Inline plan, immediate build, quick verification."
hint: "Describe a small, clear change with obvious acceptance criteria."
agent: ralph
model: "claude-opus-4-6"
---

# Ralph-loop fast lane

Task: ${input:task:Describe the small task with clear acceptance criteria}

## Operating mode

This is the **fast lane** for trivial-to-small changes. Follow `.github/ralph/protocol.md` as the contract.

### Fast lane criteria (all must be true)
- Change affects 1-3 files
- Acceptance criteria are obvious from the request
- Verification is a single command or small set of checks
- No architectural decisions needed
- No ambiguity in requirements

If ANY criterion is not met, switch to the full ralph-loop instead.

### Execution sequence
1. **Quick discovery**: check `.github/ralph/commands.md` for verification commands
2. **Inline plan**: state what files change, what the ACs are, and how to verify (3-5 lines max)
3. **Route to ralph-build**: with the inline plan as context
4. **Verification**: run relevant checks from the commands ledger
5. **Done**: produce RALPH_HANDOFF with `to: none` if all checks pass

### Rules
- Skip ralph-spec unless requirements are genuinely ambiguous
- Keep the plan inline (not a separate stage) and route immediately to implementation
- Still run real verification commands -- fast does not mean unverified
- Keep diffs minimal; no refactors, no drive-by improvements
- End with exactly one RALPH_HANDOFF record
