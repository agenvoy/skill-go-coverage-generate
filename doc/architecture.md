# skill-go-coverage-generate - Architecture
Last updated: 2026-12-13

> Back to [README](../README.md)

## Overview

```mermaid
graph TB
    Input[Target Package Argument] --> Discovery[Phase 1: Source Discovery]
    Discovery --> Analysis[Phase 2: Coverage Analysis]
    Analysis --> Filter{Coverage < 90%?}
    Filter -- Yes --> Generation[Phase 3: Table-Driven Test Generation]
    Filter -- No --> Report[Coverage Delta Report]
    Generation --> Validation[Phase 4: Build & Re-Measure]
    Validation --> Report
```

## Module: Discovery & Coverage Analysis

Resolves the optional `target` argument, filters out non-target files, and computes per-file and per-function coverage gaps via `go test` and `go tool cover`.

```mermaid
graph TB
    subgraph Discovery_Analysis[Discovery & Coverage Analysis]
        Target[Resolve target, default ./...] --> Find[find *.go source files]
        Find --> Exclude[Exclude *_test.go / *.pb.go / vendor]
        Exclude --> Profile[go test -coverprofile=coverage.out]
        Profile --> Parse[go tool cover -func=coverage.out]
        Parse --> LowCov[Collect files & functions < 90%]
    end
    GoMod[Go Module Root] --> Target
```

## Module: Test Generation & Validation

Inspects function signatures and existing tests, reconciles breaking rules from `CHANGELOG.md`, writes table-driven test cases, and verifies compilation and coverage improvement.

```mermaid
graph TB
    subgraph Generation_Validation[Test Generation & Validation]
        Inspect[go doc / grep function signatures] --> CheckTest[Inspect existing *_test.go & CHANGELOG.md]
        CheckTest --> WriteTest[Generate table-driven test cases]
        WriteTest --> Build[go build ./... compilation check]
        Build --> ReMeasure[Re-run go test & compare coverage delta]
    end
    LowCov[Low-Coverage List] --> Inspect
```

## Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Agent as Agent Runner
    participant GoTool as Go Toolchain
    participant Repo as Target Go Project
    User->>Agent: /go-coverage-generate [target]
    Agent->>Repo: Discover non-test .go source files
    Agent->>GoTool: go test -coverprofile=coverage.out
    GoTool-->>Agent: coverage.out & per-function metrics
    Agent->>Repo: Read low-coverage sources & existing *_test.go
    Agent->>Repo: Write or update table-driven tests
    Agent->>GoTool: go build ./... & re-measure coverage
    GoTool-->>Agent: Verification results & coverage delta
    Agent-->>User: Report before/after coverage & quality gates
```
