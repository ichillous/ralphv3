---
applyTo: "**/*.{ts,tsx,js,jsx,mjs,cjs,py,go,rs,java,kt,cs,cpp,c,h,hpp,rb,php,swift,scala}"
---

# Code change rules

## Convention matching
- Match existing conventions in the nearest module/package. Do not introduce new architectural layers, design patterns, or framework idioms unless the repo already uses them.
- Before writing new code, search for existing implementations of similar features and follow the same patterns.
- Use the same naming conventions (camelCase, snake_case, PascalCase) as the surrounding code.
- Use the same import style (named vs default, relative vs absolute paths) as the file.
- Use the same error handling pattern as the module (exceptions, Result types, error codes, callbacks).

## Minimal diffs
- Every changed line must be justified by the task's acceptance criteria.
- Do not reformat code you did not functionally change.
- Do not rename variables or functions in code you are not otherwise modifying.
- Do not add comments to existing code unless the task requires documentation.
- Do not add type annotations to existing code unless fixing a type error.
- Do not reorganize imports in files where you only changed one function.

## Error handling
- Handle errors explicitly at system boundaries: I/O, network calls, parsing, user input, external tool invocations.
- Use the same error handling pattern as the rest of the codebase.
- Error messages must be actionable: what failed, why, and what the user/caller can do.
- Do not add defensive error handling for impossible internal states.
- Do not catch-and-ignore exceptions unless the existing code follows this pattern.
- Do not use bare `catch` without at least logging the error.

## API stability
- Keep public APIs stable unless the task explicitly requires breaking changes.
- Document any intentional breaking change with: what changed, why, and migration path.
- Prefer additive changes (new parameters with defaults, new optional fields) over breaking changes.
- When changing interfaces/types, update all callers in the same change.

## Testing
- Every behavior change must have a corresponding test change.
- New features need new tests. Bug fixes need regression tests.
- Do not weaken existing assertions to make tests pass -- fix the code instead.
- Follow the existing test patterns in the repo (file structure, naming, utilities, assertions).

## Security
- Never hardcode secrets, tokens, API keys, or credentials.
- Parameterize all user input before use in queries, commands, or templates.
- Validate and sanitize user input at system boundaries.
- Use the least-privilege principle: request only the permissions needed.
- Do not log sensitive data (passwords, tokens, PII).

## Performance
- Do not introduce O(n^2) algorithms where O(n) is straightforward.
- Avoid unnecessary allocations in loops or hot paths.
- Prefer streaming over loading entire datasets into memory when the size is unbounded.
- Only optimize when there is a measurable performance problem -- do not pre-optimize.
