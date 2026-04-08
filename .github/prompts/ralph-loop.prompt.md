---
name: ralph-loop
description: Run the full Ralph-loop with strict stage gates and a single structured handoff record per stage.
argument-hint: "Goal + constraints + definition of done."
agent: ralph
model: GPT-5.3 (copilot)
---

Task: ${input:task:Describe the task}

Operating mode
- Use `.github/ralph/protocol.md` as the contract.
- Do repo discovery first, then route to spec or plan.
- Prefer handoffs over doing multiple stages in one response.
- Keep output concise and end with exactly one RALPH_HANDOFF record.
