# skill-go-coverage-generate - Documentation
Last updated: 2026-12-13

> Back to [README](../README.md)

## Prerequisites

- Go toolchain (`go test`, `go tool cover`, `go doc`, `go build`)
- A Go project containing `go.mod`
- An AI agent runtime that loads `SKILL.md` skills (such as Claude Code or Agenvoy)

## Installation

### Clone into Skills Directory

```bash
git clone https://github.com/agenvoy/skill-go-coverage-generate ~/.claude/skills/go-coverage-generate
```

## Usage

### Basic (Full Module)

Invoke the skill from the Go module root to scan `./...` and generate tests for all files below 90% coverage:

```text
/go-coverage-generate
```

### Advanced (Scoped Packages)

Pass a package path or glob to narrow coverage analysis and test generation:

```text
# Target a package subtree
/go-coverage-generate ./internal/service/...

# Target a single package
/go-coverage-generate ./pkg/utils
```

### Validation Workflow

After generating or updating tests, the skill verifies compilation and re-measures coverage:

```bash
# Verify the entire module compiles
go build ./...

# Re-measure coverage for the target scope
go test -coverprofile=coverage_new.out -covermode=atomic ./internal/service/...
go tool cover -func=coverage_new.out
```

## CLI Reference

### Syntax

| Command | Syntax | Description |
|---------|--------|-------------|
| `/go-coverage-generate` | `/go-coverage-generate [target]` | Analyze Go package coverage and generate or update tests toward a ≥90% threshold |

### Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `target` | No | `./...` | Target package path, supporting a single package (`./pkg/utils`) or recursive glob (`./internal/service/...`) |

### Workflow Phases

| Phase | Action | Tools / Commands |
|-------|--------|------------------|
| 1. Discovery | List non-test Go source files under target directory | `find "$TARGET_DIR" -name "*.go"` |
| 2. Analysis | Generate coverage profile and filter files/functions `< 90%` | `go test -coverprofile=coverage.out -covermode=atomic`, `go tool cover -func` |
| 3. Generation | Inspect existing tests and `CHANGELOG.md`, write table-driven tests | `go doc -all`, `grep -n "^func "` |
| 4. Validation | Confirm compilation, passing tests, and coverage delta | `go build ./...`, `go test` |

### Excluded Files & Symbols

| Pattern | Reason |
|---------|--------|
| `*_test.go` | Already test files |
| `*.pb.go`, `*_generated.go` | Generated source code |
| `vendor/`, `.git/` | Vendored dependencies and VCS metadata |
| `main.go` | Integration test scope |
| `init()` functions | Not directly unit-testable |
