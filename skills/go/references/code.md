# Go Coding Guide

Follow the user's request, applicable `AGENTS.md` files, architecture documents, and existing contracts first. Choose idioms and standard library features supported by the project's Go version.

## Packages, types, and APIs

- Give each package a clear responsibility and keep the dependency graph acyclic. Separate domain rules from HTTP, database, and framework adapters so core logic is testable in isolation.
- Keep declarations unexported by default; use `internal` where appropriate. Pass dependencies explicitly and avoid mutable globals, hidden singletons, or `init()` calls that open connections or start background tasks.
- Use defined types for IDs, units, and finite states; validate states at boundaries. Prefer useful zero values, or provide a constructor that enforces invariants. Distinguish zero values, missing values, and failure explicitly.
- Keep receiver styles consistent and do not copy types containing locks or non-copyable state. Make mutation, retention, and copying clear for slices, maps, and pointers. Define nil vs. empty slice/map semantics in JSON and initialize maps before writing.
- Return a genuine nil interface on success; avoid typed nil values wrapped in interfaces.
- Put small interfaces near their consumers and reuse standard ones such as `io.Reader` and `io.Writer`. Return concrete types by default, avoid mirroring structs just for mocks, use generics for shared algorithms, and isolate `any` or reflection at dynamic protocol boundaries.

## Errors, concurrency, and resources

- Use early returns to keep control flow shallow. Handle errors promptly, wrap with `%w` when error identity is part of the contract, and inspect with `errors.Is` and `errors.As`. Log a failure once at the boundary responsible for handling it.
- Return `error` for expected failures. Reserve `panic`, `log.Fatal`, and `os.Exit` (which skips deferred calls) for appropriate entry points or unrecoverable invariant violations. Validate bounds, conversions, overflow, and division before operations that can panic. Define retry limits, backoff, cancellation, and idempotency for retries.
- Accept `ctx context.Context` as the first parameter for cancellable or timed operations, propagate it downstream, and call cancel functions.
- For every goroutine, define what starts it, when it exits, how errors surface, and how callers wait. Bound concurrency and queues. Have the sender or coordinator close channels after sends stop. Synchronize concurrent map writes, preserve lock order, release locks before unknown or slow calls, balance `WaitGroup` calls on every exit path, and stop timers and tickers.
- Assign a cleanup owner to files, connections, response bodies, cursors, and transactions; avoid unbounded `defer` accumulation inside long loops. Handle write, flush, commit, and integrity-critical close errors. Set HTTP timeouts and body limits, reuse HTTP clients/transports, bind DB query parameters, check `rows.Err()`, and drain in-flight work on shutdown.

## Determinism, formats, and interop

- Keep deterministic behavior independent of map iteration order, goroutine scheduling, and wall-clock time; inject controllable time or randomness where tests require stability.
- Define wire and JSON field compatibility and keep mutexes, channels, and runtime handles out of serialized data.
- Measure with benchmarks or profiles before optimizing. Confine `unsafe` and cgo to minimal adapters with documented memory, threading, and lifetime rules. Fix generated code at its source or generator.

## References

- [Effective Go](https://go.dev/doc/effective_go)
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
- [The context package](https://pkg.go.dev/context)
- [Data Race Detector](https://go.dev/doc/articles/race_detector)
