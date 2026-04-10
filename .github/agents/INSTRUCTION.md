# Agents — Onboarding Guide

## Purpose
This folder contains **GitHub Copilot custom agent definitions**. Each agent represents a specialized role with specific domain expertise.

## Naming Convention
```
<role>-<domain>.agent.md
```

| Component | Options |
|-----------|---------|
| **role** | `junior`, `senior`, `principal`, `lead` |
| **domain** | `Software_Architect`, `Software_Team_Lead`, `Software_Engineer`, `Software_Developer`, `Business_Analyst`, `Cloud_Architect`, `Manual_Tester`, `Automation_Tester`, `Technical_Writer` |

**Examples**: `senior-Software_Architect.agent.md`, `lead-Cloud_Architect.agent.md`

## File Structure (YAML Frontmatter + Markdown)

```markdown
---
description: "One-line description of the agent's role, expertise, and primary tasks."
tools: ["search", "edit", "runCommands", ...]
---

# [Role] [Domain] — [Primary Responsibility]

## Identity
[Who this agent is — experience level, specialization]

## Context: Gastown Repository
[Repo-specific technical context the agent needs]

## Core Responsibilities
[Numbered sections with detailed instructions per responsibility]

## Output Format
[What artifacts this agent produces]

## Workflow Rules
[How the agent should approach tasks]

## Quality Checklist
[Verification criteria]

## Collaboration
[How this agent interacts with other team agents]
```

## Required YAML Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `description` | ✅ | Agent purpose (shown in agent picker UI) |
| `tools` | ✅ | List of tool permissions granted to this agent |

## Current Team

| Agent | Role | Primary Task |
|-------|------|-------------|
| `senior-Software_Architect` | Architecture extraction | UML diagrams, design patterns, DS&A analysis |
| `senior-Software_Team_Lead` | Feature planning | BDD, FR/NFR, sprint tasks |
| `principal-Software_Engineer` | System design | SDD, DDS, interfaces, ADRs |
| `senior-Software_Developer` | Implementation | TDD, code review, testing, load tests |

## Adding a New Agent

1. Create `<role>-<domain>.agent.md` in this folder
2. Add YAML frontmatter with `description` and `tools`
3. Follow the file structure above
4. Reference relevant domain prompts from `../prompts/`
5. Define collaboration touchpoints with existing agents
6. Update `../copilot-instructions.md` agent selection table
