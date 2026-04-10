# Prompts — Onboarding Guide

## Purpose
This folder contains **domain expertise prompts** that provide specialized knowledge used by agents. Each prompt covers a specific technology domain and expertise area.

## Naming Convention
```
<domain>-<expertise>.prompt.md
```

| Component | Options |
|-----------|---------|
| **domain** | `Golang`, `Java`, `Javascript`, `Typescript`, `Rust`, `K6`, `Jmeter`, `Locust`, `BABOK`, `Agile`, `PMI` |
| **expertise** | `Go_Core`, `Go_Architect`, `Go_Pattern`, `Go_Test`, `Go_Review`, `Go_Lib`, `Go_Extra`, `Load_Testing`, etc. |

**Examples**: `Golang-Go_Architect.prompt.md`, `K6-Load_Testing.prompt.md`

## File Structure

```markdown
---
description: "One-line description of the expertise domain and scope."
---

# [Domain] [Expertise] Expertise

## Scope
[What this prompt covers and when to use it]

## [Topic Sections]
[Patterns, templates, code examples, checklists organized by topic]
```

## Current Prompts

| Prompt | Domain | Expertise | Used By |
|--------|--------|-----------|---------|
| `Golang-Go_Architect` | Go | Architecture design | Architect, Principal Engineer |
| `Golang-Go_Pattern` | Go | Design patterns & DS&A | Architect, Principal Engineer |
| `Golang-Go_Test` | Go | Testing (testify, testcontainers) | Developer |
| `Golang-Go_Review` | Go | Code quality review | Developer |
| `K6-Load_Testing` | K6 | Load/performance testing | Developer |

## Adding a New Prompt

1. Create `<domain>-<expertise>.prompt.md` in this folder
2. Add YAML frontmatter with `description`
3. Organize content by topics with code examples
4. Include patterns, anti-patterns, and checklists
5. Reference from relevant agent files in `../agents/`
6. Update `../copilot-instructions.md` prompt reference table

## Prompt Design Guidelines

- **Be specific**: Include code patterns, not abstract advice
- **Be actionable**: Checklists, templates, commands — not theory
- **Be contextual**: Reference gastown's actual tech stack and conventions
- **Be complete**: Cover happy path, error cases, and edge cases
- **Be concise**: Developers scan, not read — use tables and code blocks
