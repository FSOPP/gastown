# Gas Town — Project Overview

## What It Is
Gas Town is a **multi-agent orchestration system** for AI coding agents (Claude Code, GitHub Copilot, Codex, Gemini, etc.) with persistent work tracking. It solves context loss on agent restart by persisting work state in git-backed hooks.

## Module / Language
- **Go module**: `github.com/steveyegge/gastown`
- **Go version**: 1.25.8
- **Primary binary**: `gt` (CLI)
- **Secondary binaries**: `gt-proxy-server`, `gt-proxy-client`
- **Entry points**: `cmd/gt/`, `cmd/gt-proxy-client/`, `cmd/gt-proxy-server/`

## Key Design Principles

### Zero Framework Cognition (ZFC)
Go code handles **transport** only (tmux sessions, message delivery, hooks, file transport, observability). All **reasoning/cognition** lives in AI agents via molecule formulas and role templates. **Never encode heuristics or thresholds in Go.**

### GUPP (Gas Town Universal Propulsion Principle)
"If there is work on your Hook, YOU MUST RUN IT." — self-driving autonomy principle.

### MEOW (Molecular Expression of Work)
Break large goals into detailed trackable units (Beads, Epics, Formulas, Molecules).

### NDI (Nondeterministic Idempotence)
Orchestration of potentially unreliable processes toward eventual completion.

## Role Taxonomy

### Infrastructure Roles
| Role | Description |
|------|-------------|
| Mayor | Global AI coordinator at `mayor/`, singleton persistent |
| Deacon | Background daemon supervisor, singleton persistent |
| Witness | Per-rig polecat lifecycle manager |
| Refinery | Per-rig merge queue processor |

### Worker Roles
| Role | Description |
|------|-------------|
| Polecat | Worker with persistent identity, ephemeral sessions |
| Crew | Persistent worker with own git clone |
| Dog | Deacon helper for infrastructure tasks |
| Boot | Dog that health-checks the Deacon every 5 min |

## Core Data Concepts
- **Bead**: Git-backed atomic work unit stored in Dolt. IDs: `prefix-xxxxx` (e.g., `gt-abc12`)
- **Hook**: Pinned bead per agent — their primary work queue
- **Convoy**: Work-order grouping related beads (`gt convoy create`)
- **Formula**: TOML-based workflow template
- **Molecule**: Durable chained bead workflow with checkpoint recovery
- **Wisp**: Ephemeral bead for transient operations
- **Plug**: Plugin definition (markdown frontmatter + optional `run.sh`)

## Workspace Structure
```
~/gt/          <- Town root (mayor/town.json marks it)
  mayor/       <- Mayor config & global state
  <rig-name>/  <- Per-project rig directories
    mayor/     <- Rig-level mayor config
    crew/      <- Crew member workspaces
    polecats/  <- Polecat agent directories
```
