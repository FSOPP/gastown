# Instructions — Onboarding Guide

## Purpose
This folder contains **coordination model definitions** that govern how multiple agents work together. Each instruction defines a topology, communication protocol, and workflow phases.

## Naming Convention
```
<model>_<topology>.prompt.md
```

| Component | Options |
|-----------|---------|
| **model** | `HIVE`, `HOLONIC`, `COALITION`, `TEAM`, `SWARM` |
| **topology** | `Hierarchical`, `Mesh`, `Ring`, `Star` |

**Examples**: `HIVE_Hierarchical.prompt.md`, `SWARM_Mesh.prompt.md`

## File Structure

```markdown
---
description: "Description of the coordination model and its purpose."
mode: "agent"
tools: ["runSubagent", "search", "todos", ...]
---

# [Model] [Topology] — [Team Name/Purpose]

## Model: [Description]
[What this model is and why it's chosen]

## Topology: [Diagram]
[ASCII art showing agent relationships]

## Coordination Protocol
[Phase-by-phase workflow with handoff messages]

## Escalation Matrix
[Who escalates to whom and when]

## Quality Gates
[Phase transition criteria]
```

## Current Instructions

| Instruction | Model | Topology | Purpose |
|------------|-------|----------|---------|
| `HIVE_Hierarchical` | HIVE | Hierarchical | 4-agent software engineering team |

## Adding a New Instruction

1. Create `<model>_<topology>.prompt.md` in this folder
2. Define the agent relationships and topology diagram
3. Specify coordination protocol with phases
4. Define escalation matrix and quality gates
5. Reference agents from `../agents/`
6. Update `../copilot-instructions.md` to mention the new model
