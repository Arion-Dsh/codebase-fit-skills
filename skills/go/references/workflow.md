# Go Workflow and Verification

Follow the user's request, applicable `AGENTS.md` files, and existing project conventions first.

## Before making changes

- Read applicable `AGENTS.md` files, related source and tests, `go.mod`, `go.work` where present, and CI commands. Identify the Go and toolchain versions, module boundaries, build tags, cgo usage, and target platforms. Check the working tree and preserve existing edits.
- Keep changes focused on the task; avoid unrelated refactors, dependency upgrades, or destructive Git operations. Remove obsolete code or compatibility layers made unnecessary by the change where safe.
- Before adding a dependency, check the standard library and existing dependencies for licensing, maintenance, transitive impact, and build cost. Keep existing `go`, `toolchain`, `replace`, vendor, and `go.work` settings unless required. Run `go mod tidy` (or `go mod tidy -diff` on Go 1.23+) when imports change and inspect the diff.
- Inspect `go generate` directives before running generators; use the project's configured generator versions and keep inputs and outputs consistent.

## Testing and verification

- Start with the project's CI commands. Format touched handwritten Go files (`gofmt -l <changed files>` prints nothing when clean) and use the project's configuration for `goimports`, Staticcheck, or `golangci-lint`.
- For a single module, run the relevant checks (and cover every affected module in multi-module repos):

```text
gofmt -l <changed Go files>
go build ./...
go vet ./...
go test ./...
```

- Name tests for conditions and outcomes; use table-driven tests and subtests where cases share structure. Isolate resources with temporary directories, cleanup helpers, and local test servers without public internet or fixed sleeps. Check shared state before using `t.Parallel()`, and call `Fatal` or `FailNow` only on the test goroutine.
- Run `go test -race ./...` (or a focused package equivalent) for concurrency, shared state, or lifecycle changes where supported, and claim race verification only when enabled. Use `-count=1` when fresh execution matters. Give fuzz and benchmark runs explicit targets and budgets. Follow project policy for `govulncheck` when dependencies or security-sensitive code change.
- Use project-configured checks only. Do not invent makeshift proxy scripts to approximate missing tools or install unrequested tools; report verification gaps explicitly.

## Delivery

- Inspect the final diff for unrelated formatting, temporary files, debug output, credentials, and dependency drift. Preserve user edits.
- Summarize changes, checks actually run, race/platform scope, and any unverified gaps with the command that would complete verification. Claim only observed results.

## References

- [Go command documentation](https://pkg.go.dev/cmd/go)
- [Data Race Detector](https://go.dev/doc/articles/race_detector)
