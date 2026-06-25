---
name: pre-commit-check
description: Run lint, typecheck, and tests on the current diff, summarize failures, and propose fixes — before the user commits. Use when the user says /pre-commit-check, "check before I commit", or "is this ready to commit".
---

# Pre-commit Check

Fast, focused gate between "I think I'm done" and `git commit`.

## When to invoke

User says any of: `/pre-commit-check`, "check before I commit", "is this ready to commit", "lint and test this".

## Steps — run in parallel where possible

### 1. Detect the stack
Read `package.json` / `pyproject.toml` / `Cargo.toml` / `go.mod` to find:
- Lint command (`npm run lint`, `eslint`, `ruff`, `clippy`, `golangci-lint`)
- Typecheck command (`tsc --noEmit`, `mypy`, etc.)
- Test command (`npm test`, `pytest`, `cargo test`, `go test ./...`)
- Format check (`prettier --check`, `black --check`, `gofmt -l`)

If no commands exist, ask the user once; don't guess.

### 2. Scope to the diff
- `git status` and `git diff --name-only` to find changed files.
- Run lint and typecheck on changed files only when the tool supports it (e.g. `eslint <files>`, `tsc --noEmit` runs whole project — that's fine).
- Run tests on changed files first, then full suite if changes touch shared code.

### 3. Run checks in parallel
Single message, multiple Bash calls:
- Lint
- Typecheck
- Format check
- Tests

### 4. Summarize
Format:
```
Pre-commit Check

✓ Lint
✗ Typecheck (3 errors)
✓ Format
✗ Tests (1 failing)

Blockers:
- src/foo.ts:42 — Property 'bar' does not exist on type 'Baz'
- src/foo.test.ts — "handles empty input" expected [] got null

Suggested fixes:
1. <concrete fix for blocker 1>
2. <concrete fix for blocker 2>

Verdict: NOT READY — fix blockers above.
```

If all pass: `Verdict: READY TO COMMIT.`

## Rules

- Never run `git add` or `git commit` yourself — the user commits.
- Never skip hooks (`--no-verify`).
- If a check times out (>2 min), report which one and let the user decide.
- Don't propose fixes you're not confident about — say "needs investigation" instead.
