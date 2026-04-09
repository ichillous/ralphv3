---
applyTo: "**/__tests__/**,**/tests/**,**/*.{test,spec}.*,**/test_*,**/*_test.*"
---

# Testing rules

## Test design principles
- Tests must assert **behavior**, not implementation details. Test what the code does, not how it does it.
- Each test should test one thing. If the test name has "and" in it, split it into two tests.
- Tests must be deterministic. No flakiness from time, randomness, network, or filesystem ordering.
- Tests must be independent. No test should depend on another test running first or on shared mutable state.

## Test structure
- Follow the **Arrange-Act-Assert** pattern: set up state, perform the action, verify the result.
- Keep test setup minimal. Only set up what is directly relevant to the assertion.
- Prefer inline test data over shared fixtures unless the repo already has shared fixtures.
- Name tests descriptively: `should return 404 when user does not exist` not `test1`.
- Group related tests logically (by feature, by method, by scenario).

## Coverage expectations
- Every new feature must have tests for: happy path, error path, and at least one edge case.
- Every bug fix must include a regression test that would have caught the bug.
- Every new public API/endpoint must have tests for: valid input, invalid input, missing input, and authorization.
- Do not test private/internal implementation details unless the repo convention is otherwise.

## Mocking and stubs
- Mock at system boundaries (network, database, filesystem, external APIs), not internal code.
- Prefer lightweight test doubles (stubs, fakes) over complex mock frameworks when possible.
- Mock the minimum needed for the test. Over-mocking makes tests brittle.
- When the repo has existing mock utilities or factories, use them consistently.

## Assertions
- Prefer specific assertions (`toEqual`, `assert_eq`) over generic ones (`toBeTruthy`, `assert`).
- Assert on the actual output, not on mock call counts (unless testing side effects).
- Do not weaken assertions to make failing tests pass. Fix the code instead.
- Test error messages and error types, not just that an error was thrown.

## Anti-patterns to avoid
- Snapshot tests for logic (snapshots are for UI rendering, not business logic).
- Testing framework internals instead of application behavior.
- Disabling tests with `skip`/`xdescribe` without a tracking comment explaining why.
- Tests that pass when the code under test is deleted (means they test nothing).
- Sleep/delay-based assertions for async code (use proper async utilities).
- Tests that require a specific execution order.
