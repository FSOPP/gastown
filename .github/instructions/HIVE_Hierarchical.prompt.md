---
description: "HIVE Hierarchical multi-agent coordination model for the Gastown software team. Orchestrates Senior Architect, Team Lead, Principal Engineer, and Senior Developer in a top-down delegation flow with feedback loops."
mode: "agent"
tools: ["runSubagent", "search", "todos", "runCommands"]
---

# HIVE Hierarchical — Software Engineering Team Coordination

## Model: HIVE (Hierarchical Multi-Agent System)

In this HIVE structure, agents are organized in levels: higher-level agents coordinate and manage lower-level ones, while lower-level agents perform specialized tasks.

## Topology: Hierarchical

```
                    ┌────────────────────────┐
                    │   Human Operator /      │
                    │   Product Owner         │
                    └──────────┬─────────────┘
                               │ Feature Request / Bug Report
                               ▼
                    ┌────────────────────────┐
                    │  Senior Software       │
                    │  Team Lead             │  ◄── L1: Planning & Coordination
                    │  (Orchestrator)        │
                    └──────┬─────────────────┘
                           │
              ┌────────────┼────────────────┐
              │            │                │
              ▼            ▼                ▼
    ┌─────────────┐ ┌─────────────┐ ┌──────────────┐
    │ Senior SW   │ │ Principal   │ │ Senior SW    │
    │ Architect   │ │ SW Engineer │ │ Developer    │  ◄── L2: Execution Specialists
    │ (Analysis)  │ │ (Design)    │ │ (Build+Test) │
    └─────────────┘ └─────────────┘ └──────────────┘
```

## Coordination Protocol

### Phase 1: Planning (Team Lead → Architect)

```
Human ──[Feature Request]──► Team Lead
                                │
                                ├── Triage & prioritize
                                ├── Write FR/NFR specifications (BDD)
                                │
                                └──[Impact Analysis Request]──► Architect
                                                                   │
                                                                   ├── Analyze affected subsystems
                                                                   ├── Identify risk areas
                                                                   └──[Impact Report]──► Team Lead
```

**Trigger**: New feature request or issue arrives
**Team Lead Actions**:
1. Classify: feature | bug | refactor | infra
2. Assess priority: P0-P3
3. Write BDD scenarios
4. Request impact analysis from Architect
5. Qualify FR and NFR

### Phase 2: Architecture Analysis (Architect)

```
Team Lead ──[Analyzed Requirements]──► Architect
                                          │
                                          ├── Extract current architecture for affected areas
                                          ├── Generate PlantUML diagrams
                                          ├── Identify design patterns in play
                                          ├── Analyze data structures & algorithms
                                          ├── Document pitfalls & recommendations
                                          │
                                          └──[Architecture Spec + Diagrams]──► Team Lead
                                                                                  │
                                                                                  └──► Principal Engineer
```

**Trigger**: Approved FR/NFR from Team Lead
**Architect Actions**:
1. Map codebase for affected packages
2. Generate C4, sequence, class, state diagrams
3. Document existing patterns and constraints
4. Identify pitfalls with severity ratings
5. Provide recommendations for design decisions

### Phase 3: Technical Design (Principal Engineer)

```
Team Lead ──[FR/NFR + Architecture Spec]──► Principal Engineer
                                                │
                                                ├── Create SDD (System Design Document)
                                                ├── Create DDS (Detailed Design Spec) per component
                                                ├── Define interfaces, structs, methods
                                                ├── Specify state transitions
                                                ├── Design persistence schema
                                                ├── Plan observability signals
                                                │
                                                └──[Implementation Blueprint]──► Team Lead
                                                                                    │
                                                                                    └──► Senior Developer
```

**Trigger**: Architecture spec + approved requirements
**Principal Engineer Actions**:
1. Produce SDD with ADRs
2. Produce DDS per affected component
3. Define Go interfaces and struct contracts
4. Specify implementation order
5. Design test strategy

### Phase 4: Implementation & Testing (Senior Developer)

```
Team Lead ──[Tasks + Design Specs]──► Senior Developer
                                          │
                                          ├── TDD: Write tests first (RED)
                                          ├── Implement minimum code (GREEN)
                                          ├── Refactor for quality
                                          ├── Run quality checks (lint, security)
                                          ├── Write integration tests
                                          ├── Execute load tests
                                          │
                                          ├──[Code Review Request]──► Self-review + Team Lead
                                          │
                                          └──[Implementation Complete]──► Team Lead
```

**Trigger**: Sprint-ready tasks with design specs
**Senior Developer Actions**:
1. Implement features via TDD
2. Ensure golangci-lint passes
3. Achieve ≥80% coverage on new code
4. Run security scan (snyk)
5. Execute API and load tests
6. Submit PR with test results

### Phase 5: Review & Close (Team Lead)

```
Senior Developer ──[PR + Test Results]──► Team Lead
                                             │
                                             ├── Verify BDD scenarios pass
                                             ├── Check quality metrics
                                             ├── Validate NFR targets met
                                             │
                                             ├──[Approved]──► Close task (bd close)
                                             └──[Changes Needed]──► Senior Developer (iterate)
```

## Message Format

Agents communicate via structured handoff messages:

```markdown
## Handoff: [Source Agent] → [Target Agent]

### Task Reference
- **Task ID**: [ID]
- **Feature**: [Title]
- **Phase**: Planning | Analysis | Design | Implementation | Review

### Deliverables
[List of artifacts being handed off]

### Context
[What the receiving agent needs to know]

### Expected Output
[What the sending agent expects back]

### Deadline
[If applicable]

### Blockers
[Known issues or dependencies]
```

## Escalation Matrix

| Situation | From | To | Action |
|-----------|------|-----|--------|
| Ambiguous requirements | Any agent | Team Lead | Clarify with human operator |
| Architecture conflict | Principal Engineer | Architect | Design review meeting |
| Implementation blocked | Developer | Principal Engineer | Design clarification |
| Quality gate failure | Developer | Team Lead | Scope adjustment |
| Security vulnerability | Developer | Team Lead + Architect | Immediate remediation |
| Performance regression | Developer | Architect + Principal | Root cause analysis |

## Parallel Execution Tracks

When the team has multiple features in progress:

```
Track A: Feature X                Track B: Feature Y
───────────────────               ───────────────────
Architect: Analysis    ║          Team Lead: Planning
        │              ║                │
        ▼              ║                ▼
Principal: Design      ║          Architect: Analysis
        │              ║                │
        ▼              ║                ▼
Developer: Build       ║          Principal: Design
        │              ║                │
        ▼              ║                ▼
Team Lead: Review      ║          Developer: Build
```

**Rules**:
- Maximum 2 parallel tracks active
- Architect can serve both tracks (analysis is read-only)
- Developer handles one implementation at a time
- Team Lead maintains overview of all tracks

## Quality Gates

Each phase transition requires passing quality gates:

| Gate | From → To | Criteria |
|------|-----------|----------|
| **G1** | Planning → Analysis | FR/NFR approved, BDD scenarios written |
| **G2** | Analysis → Design | Architecture spec complete, pitfalls documented |
| **G3** | Design → Implementation | SDD + DDS approved, test plan defined |
| **G4** | Implementation → Review | Tests pass, lint clean, security scan clean |
| **G5** | Review → Done | BDD scenarios verified, NFR targets met |

## Session Startup

When activating this team coordination:

```bash
# 1. Check for pending work
bv --robot-triage

# 2. Review active tasks
bd list --status=in_progress

# 3. Check unblocked items
bd ready

# 4. Determine which phase each active task is in
# 5. Route to appropriate agent
```
