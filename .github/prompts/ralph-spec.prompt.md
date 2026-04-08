---
name: ralph-spec
description: Produce a concise spec: acceptance criteria, assumptions ledger, and non-goals.
argument-hint: "Underspecified task -> spec."
agent: ralph-spec
model: GPT-5.3 (copilot)
---

Task: ${input:task:Describe the problem and constraints}

Output requirements
- Objective, acceptance criteria, in-scope/out-of-scope, assumptions, edge cases.
- No implementation plan and no code edits.
- End with exactly one RALPH_HANDOFF record.
