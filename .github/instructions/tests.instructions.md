---
applyTo: "**/__tests__/**,**/tests/**,**/*.{test,spec}.*"
---

Testing rules
- Tests must assert behavior, not implementation details, unless the repo convention is otherwise.
- Prefer small, deterministic tests. Avoid flakiness (time, randomness, network) unless the suite already supports it.
- Every bug fix should add a regression test when feasible.
- Keep fixtures minimal and local to the test file/module unless shared fixtures already exist.
