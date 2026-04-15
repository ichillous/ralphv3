---
name: ralph-tidy
description: "Non-destructive cleanup: lint fixes, formatting, unused imports in build-modified files only. No behavioral changes."
hint: "Paste the build handoff or list the files that were modified."
agent: ralph-tidy
model: "claude-opus-4-6"
---

# Tidy cleanup

Tidy target: ${input:context:Paste the RALPH_HANDOFF from build, or list the modified files}

## Scope rules

- **ONLY touch files listed in the build stage's change list**
- **ONLY make non-behavioral changes**: lint fixes, formatting, unused imports/variables, typo fixes in new comments
- **NEVER change behavior**: if a test would fail after your change, don't make it
- **NEVER touch files outside the build scope**, even if they have pre-existing issues

## Priority order
1. Lint errors (auto-fixable) in touched files
2. Format drift in touched files
3. Unused imports/variables added by the build
4. Typos in new comments
5. Minor naming improvements in new code (only if significantly clearer)

## Verification
- Run lint and format checks after each group of changes
- Run the fastest test suite to confirm no regressions
- If any check fails after a tidy change, immediately revert that change

## Output
- End with exactly one RALPH_HANDOFF record (mode: tidy)
- Include: tidy changes made + all verification results
- If no cleanup needed: produce handoff with `to: none` (done)
