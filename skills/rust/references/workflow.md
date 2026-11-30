# Rust Workflow and Verification

Follow the user's request, applicable `AGENTS.md` files, and existing project conventions first.

## Before making changes

- Read applicable `AGENTS.md` files, relevant source and tests, `Cargo.toml`, workspace settings, features, targets, and CI commands. Check the working tree and preserve existing edits.
- Keep changes focused on the task; avoid unrelated refactors, dependency upgrades, or destructive Git operations. Remove obsolete code or compatibility layers made unnecessary by the change where safe.
- Open, validate, and release external resources at the appropriate boundary across success, failure, cancellation, and early returns. Validate external input against size, range, depth, and encoding limits, and keep secrets or unredacted private data out of logs and diffs.
- Before adding a crate, assess necessity, maintenance, license, feature impact, and build cost.

## Testing and verification

- Start with the repository's CI commands and scope checks to the affected crates, targets, and supported feature combinations:

```text
cargo fmt --check
cargo check
cargo clippy
cargo test
```

- Check mutually exclusive features separately and use `--all-features`, `--all-targets`, and `-D warnings` according to the project's policy.
- Name tests for conditions and outcomes, favoring public behavior, invariants, failure paths, and cleanup/repeated execution for resources or concurrency. Use minimal redacted fixtures and record seeds for randomized tests.
- Add relevant integration tests, examples, benchmarks, or migration checks when the change warrants them; report cross-compilation and target execution separately.
- Use project-configured checks only. Do not invent makeshift proxy scripts to approximate missing tools or install unrequested tools; report verification gaps explicitly.

## Delivery

- Inspect the diff for temporary files, debug output, credentials, stray generated files, and unrelated formatting. Preserve user edits.
- Summarize changes, crates, targets, feature combinations, checks actually run, and any verification blockers with the command needed to finish them. Claim only observed results.
