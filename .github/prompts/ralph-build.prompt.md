---
name: ralph-build
description: "Implement an approved plan with incremental verification and minimal diffs."
hint: "Paste the approved plan or RALPH_HANDOFF from the planning stage."
agent: ralph-build
model: "claude-opus-4-6"
---

# Implementation

Approved plan: ${input:plan:Paste the approved plan or RALPH_HANDOFF from ralph-plan}

## Operating constraints

1. **Follow the plan exactly.** Implement only what the plan and acceptance criteria require.
2. **Read before editing.** Read every file you intend to modify before making changes.
3. **Verify incrementally.** Run the relevant check after each logical group of changes, not just at the end.
4. **Use real commands.** Run checks from `.github/ralph/commands.md` -- never guess commands.
5. **Minimal diffs only.** Every changed line must be justified by an acceptance criterion.
6. **Test discipline.** Every behavior change needs a corresponding test change.

## Error handling
- If a check fails: read the full error, diagnose the root cause, fix at source (not with suppressions)
- If a check fails twice on the same step: stop and escalate with error evidence
- If new requirements are discovered: stop and escalate to ralph-spec or ralph

## Output
- End with exactly one RALPH_HANDOFF record (mode: build)
- Include: changed files list + every check run + PASS/FAIL results
