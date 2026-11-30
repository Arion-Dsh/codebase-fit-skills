---
name: change-risk-review
description: On-demand pre-merge or high-risk code review focused on change risk (CRAP: branch complexity vs. test coverage), test assertion strength, and introduced duplication. Use only when the user explicitly requests a change-risk, CRAP, test-strength, or pre-merge hardening review—not for routine coding or small fixes.
license: MIT
---

# Change-Risk Review

Use this skill only for explicit pre-merge, CRAP, test-strength, or hardening reviews. Follow the user's request, project `AGENTS.md`, and existing toolchain first.

## 1. Scope and mode

- Restrict the review to the current diff, branch changes, or files named by the user. Do not expand into unrelated legacy code.
- Report findings first unless the user explicitly asks to apply refactors or add tests.

## 2. Change risk (CRAP lens)

- Flag touched or newly added functions where high branch complexity meets missing or thin branch coverage (`CRAP = CC^2 * (1 - cov)^3 + CC`).
- Distinguish harmless boilerplate (e.g., linear error propagation, simple wiring, table-driven tests) from dense decision logic, state transitions, and boundary handling.
- When the project already configures coverage or complexity tools (such as `go test -cover`, `golangci-lint`, `cargo-llvm-cov`, `clang-tidy`, `kover`/`detekt`, `xccov`, or Roslyn analyzers), run them only on the affected scope.
- Do not invent makeshift proxy scripts to approximate missing tools or install unrequested tools; inspect branch coverage directly from the code and tests and state any tooling gaps.

## 3. Test strength

- Audit tests covering the diff for weak assertions, over-mocking that hides real behavior, and untested failure, cancellation, or boundary branches.
- Inspect assertions statically first. Run mutation testing tools (such as `cargo-mutants`, Stryker.NET, or `pitest`) only when already configured by the project or explicitly requested by the user.
- Do not perform ad-hoc edit-break-revert mutation loops on source files unless the user explicitly asks for them.

## 4. Introduced duplication

- Flag copy-pasted logic, diverging parallel branches, or unnecessary nesting newly introduced by the change. Ignore pre-existing duplication outside the diff.

## 5. Report format

- List findings by priority with file/symbol references:
  1. High-risk functions (complex branches + missing test paths)
  2. Weak or missing test assertions
  3. Newly introduced duplication or avoidable complexity
- For each finding, suggest the smallest safe fix (simplify control flow or add the specific missing test case).
- State which project checks actually ran and which findings came from manual inspection.
