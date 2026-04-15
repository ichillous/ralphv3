---
name: ralph-spec
description: "Produce a precise spec with testable acceptance criteria, risk-rated assumptions, and explicit non-goals."
hint: "Describe an underspecified problem that needs clarification before planning."
agent: ralph-spec
model: "claude-opus-4-6"
---

# Spec generation

Task: ${input:task:Describe the problem, known constraints, and what you're unsure about}

## Output requirements

Produce a complete spec with ALL of these sections:
1. **Objective**: what will be different when this task is done (1 paragraph)
2. **Acceptance criteria**: numbered (AC-1, AC-2, ...), each testable and specific
3. **In-scope**: bullet list of specific deliverables
4. **Out-of-scope**: bullet list of related work explicitly excluded
5. **Constraints**: hard limits (performance, compatibility, security, dependencies)
6. **Assumptions ledger**: each assumption with `[risk: low|medium|high]` and `[confirmed|needs confirmation]`
7. **Edge cases**: null, empty, boundary, concurrent, failure scenarios

## Rules
- No implementation planning and no code edits
- Make assumptions instead of asking long question lists; flag high-risk ones for confirmation
- Read the relevant codebase to understand existing patterns before specifying
- End with exactly one RALPH_HANDOFF record (mode: spec)
