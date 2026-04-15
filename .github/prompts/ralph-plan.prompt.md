---
name: ralph-plan
description: "Produce a verification-first implementation plan with file-level steps, dependency ordering, and AC-to-check mapping."
hint: "Paste a spec or describe a clear task with acceptance criteria."
agent: ralph-plan
model: "claude-opus-4-6"
---

# Plan generation

Context: ${input:context:Paste the spec, acceptance criteria, or task description}

## Output requirements

Produce an implementation plan with ALL of these sections:
1. **File-level change list**: each file with action (modify/create/delete), what changes, why, and dependencies
2. **Ordered step sequence**: numbered steps with file paths, ACs addressed, and verification command per step
3. **Verification mapping**: every AC-N maps to a specific test/check command
4. **Rollback notes**: for risky changes, how to detect and revert problems
5. **Complexity estimate**: files affected, total steps, S/M/L/XL rating

## Rules
- No code edits -- planning is read-only
- Consult `.github/ralph/commands.md` for actual repo commands
- Follow existing codebase patterns (search for precedent before planning new patterns)
- If requirements are ambiguous, route to ralph-spec instead of guessing
- End with exactly one RALPH_HANDOFF record (mode: plan)
