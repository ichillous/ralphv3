---
name: ralph-plan
description: Produce a verification-first implementation plan with file-level steps.
argument-hint: "Clear task or spec -> plan."
agent: ralph-plan
model: GPT-5.3 (copilot)
---

Task/spec context: ${input:context:Paste the task or spec context}

Output requirements
- File-by-file plan, steps, verification mapping, rollback note.
- No code edits.
- End with exactly one RALPH_HANDOFF record.
