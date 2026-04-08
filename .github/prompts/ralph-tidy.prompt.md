---
name: ralph-tidy
description: Non-destructive cleanup after implementation (lint/format/unused imports) without scope expansion.
argument-hint: "Implementation done -> tidy."
agent: ralph-tidy
model: GPT-5.3 (copilot)
---

Tidy target: ${input:context:Describe what changed (or paste the RALPH_HANDOFF from build)}

Constraints
- Fix only hygiene issues related to touched areas.
- Avoid broad reformatting and refactors.
- End with exactly one RALPH_HANDOFF record.
