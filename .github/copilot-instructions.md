# Copilot Instructions — Gastown Multi-Agent Team

## Overview

This repository uses a **HIVE Hierarchical multi-agent team** for software engineering tasks. The team consists of 4 specialized agents coordinated through a top-down delegation model with feedback loops.

## Team Structure

```
Human Operator / Product Owner
        │
        ▼
┌─────────────────────────────┐
│  Senior Software Team Lead  │  ← Orchestrator: planning, BDD, FR/NFR, sprint management
└──────────┬──────────────────┘
           │
    ┌──────┼───────────────┐
    ▼      ▼               ▼
┌────────┐ ┌────────────┐ ┌─────────────┐
│ Senior │ │ Principal  │ │ Senior      │
│ SW     │ │ SW         │ │ SW          │
│ Arch.  │ │ Engineer   │ │ Developer   │
└────────┘ └────────────┘ └─────────────┘
 Analysis    Design         Build + Test
```

## Agent Selection Guide

| Task | Agent | File |
|------|-------|------|
| Extract architecture, UML diagrams, design patterns, DS&A analysis | **Senior Software Architect** | `agents/senior-Software_Architect.agent.md` |
| Feature planning, BDD scenarios, FR/NFR specs, sprint tasks | **Senior Software Team Lead** | `agents/senior-Software_Team_Lead.agent.md` |
| System & software design, interfaces, structs, ADRs | **Principal Software Engineer** | `agents/principal-Software_Engineer.agent.md` |
| Implementation (TDD), code review, testing, load testing | **Senior Software Developer** | `agents/senior-Software_Developer.agent.md` |

## Coordination Model

See `instructions/HIVE_Hierarchical.prompt.md` for the full coordination protocol with:
- 5-phase workflow (Planning → Analysis → Design → Implementation → Review)
- Quality gates between phases
- Escalation matrix
- Parallel execution tracks

## Domain Expertise Prompts

Each agent draws on shared domain expertise:

| Prompt | Domain | Used By |
|--------|--------|---------|
| `prompts/Golang-Go_Architect.prompt.md` | Go package design, concurrency patterns, PlantUML templates | Architect, Principal Engineer |
| `prompts/Golang-Go_Pattern.prompt.md` | Design patterns, data structures, algorithm analysis | Architect, Principal Engineer |
| `prompts/Golang-Go_Test.prompt.md` | Testify, testcontainers, benchmarks, fuzz tests | Developer |
| `prompts/Golang-Go_Review.prompt.md` | Code quality, gosec, Snyk, SonarQube compliance | Developer |
| `prompts/K6-Load_Testing.prompt.md` | K6 soak/peak/stress tests, Go benchmarks, NFR verification | Developer |

## Repository Context

**Gastown** is a Go 1.25 multi-agent orchestration system with:
- **CLI**: `gt` built with Cobra (spf13/cobra)
- **TUI**: Charmbracelet stack (BubbleTea, Glamour, Lipgloss)
- **Database**: Dolt (git-backed versioned DB)
- **Observability**: OpenTelemetry (OTLP HTTP)
- **Testing**: Testify + Testcontainers-go, `gotestsum` in CI
- **Linting**: golangci-lint (errcheck, gosec, misspell, unconvert, unparam)
- **Work Tracking**: Beads (git-backed structured data ledger)
- **Process Control**: TMux 3.0+ for agent session management

### Key Conventions
- Each subsystem has a `Manager` type (coordinator pattern)
- `StateManager[T any]` generic for persistent state
- Tests colocated with source (`*_test.go`)
- Integration tests guarded by `testutil.RequireTownEnv(t)`
- Error wrapping: `fmt.Errorf("context: %w", err)`
- Protocol messages use handler registry pattern
- Event audit via JSONL append-only log

## Workflow Quick Start

### For new features:
```
1. Team Lead creates FR/NFR with BDD scenarios
2. Architect analyzes affected subsystems + generates diagrams
3. Principal Engineer produces SDD + DDS design specs
4. Developer implements via TDD, reviews, and tests
5. Team Lead verifies acceptance criteria and closes task
```

### For architecture documentation:
```
1. Architect maps codebase using symbolic tools
2. Generates PlantUML diagrams (C4, sequence, ERD, class, state)
3. Documents design patterns with code references
4. Analyzes data structures and algorithms for pitfalls
5. Produces recommendations with severity and effort ratings
```

### For code review:
```
1. Developer self-reviews using Code Review Template
2. Runs golangci-lint, go test -race, coverage check
3. Runs snyk test for dependency vulnerabilities
4. Validates against SonarQube targets (coverage ≥80%, complexity ≤15)
```

## Global Standards

All agents MUST:
1. **Follow existing patterns** — Don't introduce new patterns without justification
2. **Write tests** — No code merges without unit tests; integration tests for persistence/protocol
3. **Handle errors** — Every error wrapped with context using `%w`
4. **Document concurrency** — Comment what mutexes protect
5. **Use context** — All I/O and cancellable operations take `context.Context`
6. **Reference code** — Always cite file paths and line numbers in documentation
7. **Verify quality** — `golangci-lint run`, `go test -race`, coverage ≥ 80%
