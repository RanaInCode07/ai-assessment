# Agent Workflow Instructions

## Before Writing Any Code
1. **Restate the requirement** in your own words — confirm understanding
2. **Identify components** — list the types, interfaces, and packages needed
3. **Define the public API** — function signatures, return types, error cases
4. **Outline the test plan** — what scenarios prove correctness?
5. **Only then** begin implementation

## Implementation Workflow (TDD)
Follow red-green-refactor strictly:

### RED Phase
- Write a failing test that defines the expected behavior
- The test must compile but fail with a clear assertion error
- Commit: `Add failing test for <behavior>`

### GREEN Phase
- Write the minimum code to make the test pass
- No optimization, no extra features, no clever abstractions
- Commit: `Implement <behavior> to pass test`

### REFACTOR Phase
- Improve structure without changing behavior
- Extract helpers, rename for clarity, reduce duplication
- All tests must still pass after refactoring
- Commit: `Refactor: <what improved>`

## Code Review Checklist (Apply After Every Generation)
- [ ] Does the code compile? (`go build ./...`)
- [ ] Do all tests pass? (`go test -race ./...`)
- [ ] Is there a test for every public function?
- [ ] Are concurrent access paths protected (mutex/atomic/channel)?
- [ ] Are error cases handled and tested?
- [ ] Is the code free of data races? (verified by `-race` flag)
- [ ] Are metrics/observability hooks in place?

## Error Recovery Protocol
When a test fails or code doesn't compile:
1. **Read the error message completely** — don't guess
2. **Identify the root cause** — is it logic, types, concurrency, or test setup?
3. **Fix the specific issue** — don't rewrite unrelated code
4. **Re-run the full test suite** — ensure no regressions

## What NOT To Do
- Never generate code without a test that validates it
- Never use `time.Sleep` for synchronization in tests
- Never ignore race detector warnings
- Never add features not requested in the current step
- Never skip running tests before moving to the next task
- Never generate large blocks without pausing to verify

## Concurrency Testing Guidelines
- Use `-race` flag on every test run
- Test with `GOMAXPROCS > 1` to surface race conditions
- Use `sync.WaitGroup` to coordinate goroutines in tests
- For timing-dependent behavior, use fake/mock clocks, not real sleeps
- Verify that concurrent operations maintain invariants (e.g., cache size never exceeds capacity)

## Metrics & Observability
- Expose counters for: hits, misses, evictions, errors
- Use atomic operations for metric increments (no mutex overhead)
- Provide a `Stats()` method returning a snapshot struct
- Test that metrics increment correctly under concurrent load
