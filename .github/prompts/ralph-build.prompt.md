---
name: ralph-build
description: Implement an approved plan and run repo checks.
argument-hint: "Approved plan -> implementation."
agent: ralph-build
model: GPT-5.3 (copilot)
---

Approved plan context: ${input:plan:Paste the approved plan or the RALPH_HANDOFF plan}

Operating constraints
- Implement only what the plan and acceptance criteria require.
- Use `.github/ralph/commands.md` for checks.
- End with exactly one RALPH_HANDOFF record.
