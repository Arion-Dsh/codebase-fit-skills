# Rust Coding Guide

Follow the user's request, applicable `AGENTS.md` files, architecture documents, and existing contracts first.

## Modules, types, and ownership

- Give each module a clear responsibility and separate testable domain rules from UI, persistence, GPU, rendering, and network adapters. Keep declarations private by default; expose `pub(crate)` or `pub` only for actual callers.
- Give mutable state a single owner and clear update path. Avoid `static mut`, mutable global singletons, and undocumented `OnceLock` globals.
- Use domain names and newtypes to distinguish IDs, units, coordinates, and keys. Use enums for mutually exclusive states and multi-branch lifecycles instead of coupled booleans or sentinel values. Enforce invariants at constructors, parsers, and deserialization boundaries.
- Use `Option<T>` for absence and `Result<T, E>` for recoverable failures. Borrow read-only inputs (`&T`, `&str`, `&[T]`), take `T` when assuming ownership, add explicit lifetimes when contracts require them, and review substantial `clone()` calls. Choose ordered collections or sort when output must be deterministic.
- Use traits, generics, trait objects, and macros for real substitution boundaries or clear mechanical repetition without over-complicating caller ergonomics.

## Control flow, errors, and safety

- Use early returns to keep nesting shallow and match domain states exhaustively where cases matter. Separate calculation from I/O.
- Return recoverable failures as `Result` or `Option` with operational context (matchable domain errors in core modules, aggregate errors such as `anyhow` at application boundaries). Avoid `unwrap()`, `expect()`, `panic!`, `unreachable!`, and `todo!` in application paths; reserve `expect` for tests or demonstrably guaranteed invariants. Handle overflow, bounds, indexing, and empty collections explicitly.
- Keep application code safe by default. Confine necessary `unsafe` to minimal adapters with a safe API and a `// SAFETY:` comment documenting pointer, aliasing, layout, threading, and lifetime invariants. Define ABI, ownership, data layout, threading, and cleanup at FFI boundaries.

## Concurrency, determinism, and serialization

- Establish the need before introducing threads, tasks, channels, locks, or atomics. Define cancellation, shutdown, timeouts, backpressure, task joins, and cleanup. Keep blocking I/O and long CPU work off async executors, maintain a stable lock order, release locks before callbacks or I/O, and prefer clear ownership or message passing over nested `Arc<Mutex<_>>`.
- Make deterministic rules independent of hash iteration order, unordered traversal, scheduling, and wall-clock time; inject explicit RNGs and seeds. Define versioning, defaults, and compatibility for save and wire formats, and keep runtime handles, threads, or GPU objects out of serialized data. Fix generated code at its generator.
