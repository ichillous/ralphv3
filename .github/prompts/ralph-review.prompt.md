---
name: ralph-review
description: Strict, read-only review with blocking vs non-blocking findings.
argument-hint: "Implementation summary/diff context -> review."
agent: ralph-review
model: GPT-5.3 (copilot)
---

Review target: ${input:context:Describe what changed (or paste the RALPH_HANDOFF from build/tidy)}

Output requirements
- Blocking findings first, then non-blocking.
- Reference exact files/symbols.
- End with exactly one RALPH_HANDOFF record.
