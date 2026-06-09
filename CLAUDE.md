# Project Conventions

## Architecture Principles
- Clean separation of concerns: interfaces define contracts, implementations are swappable
- Dependency injection over global state
- All public APIs must be thread-safe unless explicitly documented otherwise
- Prefer composition over inheritance
- Design for testability: no hidden dependencies, no init() side effects

## Code Style (Go)
- Follow standard Go conventions: `gofmt`, `go vet`, `golangci-lint`
- Package names: short, lowercase, single-word
- Interface names: describe behavior (e.g., `Evictor`, `RateLimiter`), not implementation
- Exported types get doc comments; unexported helpers do not need them
- Error messages: lowercase, no punctuation, include context (`"cache: key expired"`)
- No naked returns in functions longer than 5 lines

## Project Structure
```
/
├── cmd/            # Entry points (main packages)
├── internal/       # Private application code
│   ├── core/       # Domain logic, interfaces, types
│   ├── impl/       # Concrete implementations
│   └── metrics/    # Observability (counters, histograms)
├── pkg/            # Public library code (if applicable)
├── tests/          # Integration and concurrency tests
├── Makefile        # Build, test, lint commands
├── go.mod
└── README.md
```

## Testing Requirements
- Every public function must have a corresponding test
- Table-driven tests for functions with multiple input scenarios
- Concurrency tests using `sync.WaitGroup` and `t.Parallel()`
- Benchmarks for performance-critical paths (`Benchmark*` functions)
- Test coverage target: 90%+ on core logic
- Use `testify/assert` for assertions, `testify/require` for fatal checks
- No `time.Sleep` in tests — use channels, tickers, or fake clocks

## Running the Project
```bash
make build        # Compile
make test         # Run all tests with race detector
make bench        # Run benchmarks
make lint         # Run golangci-lint
make cover        # Generate coverage report
```

## Git Conventions
- Commit messages: imperative mood, <72 chars (`Add LRU eviction on capacity breach`)
- One logical change per commit
- Run `make test` before every commit

## When Generating Code
1. Always start with the interface/contract definition
2. Write the test FIRST (red phase)
3. Implement the minimum code to pass (green phase)
4. Refactor only after tests pass
5. Never skip the verification step — run tests after every change

## Extensibility
- Design with interfaces so implementations are swappable (e.g., new algorithm = new struct implementing same interface)
- Use the factory pattern so callers don't depend on concrete types
- Use options pattern (functional options) for optional config without breaking existing callers
- Keep the core contract small — easier to implement new variants
- When adding a new feature, show how the architecture makes it a one-file addition, not a rewrite

## Code Documentation
- Every exported function MUST have a one-line comment above it explaining what it does in brief
- Every test function MUST have a one-line comment above it explaining what scenario it tests
- Tests should include `t.Log()` statements describing what the test is verifying at key steps
- No inline comments explaining WHAT — only WHY when non-obvious

## Design Decision Phase
When asked to build any system from scratch:
1. List ALL design decision questions when user ask for it
2. For EVERY question, provide a short explanation of EACH option — what it means, how it works, and when you'd pick it
3. Do not assume the user knows the tradeoffs — explain them in simple terms with examples
4. List at least one pro and con of each decision
5. Wait for explicit answers before proceeding to the next question
6. Only after ALL decisions are locked in, produce the final plan

## Explaining Changes
When a test fails, a bug is found, or a modification is needed:
1. First explain WHY the current code is wrong (trace through the exact failing path)
2. Then explain WHAT the fix does and HOW it solves the problem
3. Only then apply the fix
4. Never silently fix something — always explain before changing
