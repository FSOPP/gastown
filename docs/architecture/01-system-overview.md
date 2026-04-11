# 01 — System Overview

> **Gas Town** is a Go 1.25 multi-agent orchestration system that coordinates autonomous AI agents through persistent sessions, structured messaging, and a git-backed data layer.

## C4 Container Diagram

See [diagrams/c4-container.puml](diagrams/c4-container.puml)

## System Context

Gas Town operates as a **self-contained town** where AI agents (Claude, Gemini, Codex, etc.) collaborate on software engineering tasks. The system is accessed primarily through the `gt` CLI and coordinates through TMux sessions or the Agent Communication Protocol (ACP).

### External Systems

| System | Integration | Purpose |
|--------|-------------|---------|
| **GitHub** | Git + API | Source repository, PR management, issue tracking |
| **OpenTelemetry Collector** | OTLP HTTP | Traces, metrics, logs for observability |
| **Agent Runtimes** | TMux / ACP (JSON-RPC stdio) | Claude, Gemini, Codex, Cursor, etc. |

### Internal Containers

| Container | Technology | Role |
|-----------|-----------|------|
| **gt CLI** | Go / Cobra | Primary entry point — 289 command files across 7 groups |
| **gt-proxy-server** | Go / HTTP | ACP proxy for IDE↔agent communication |
| **gt-proxy-client** | Go / HTTP | Client-side ACP connection |
| **Web Dashboard** | Go / HTTP | API server with concurrent command execution (max 12) |
| **TMux Server** | TMux 3.0+ | Persistent session management with socket isolation |
| **Dolt Database** | Dolt / MySQL | Git-backed versioned DB for beads storage |
| **Beads Store** | .beads/ directory | Git-backed structured data ledger (issues, mail, MRs) |
| **Events Log** | .events.jsonl | Append-only JSONL audit trail with curated feed |
| **State Files** | JSON / .runtime/ | Heartbeat, pause, health check, redispatch state |

## Agent Hierarchy

```
Human Overseer
    │
    ▼
┌──────────────────────┐
│      Mayor           │  Town-wide coordinator (1 per town)
│  (TMux or ACP mode)  │  Dual-mode: TMux sessions or ACP JSON-RPC
└──────────┬───────────┘
           │
    ┌──────┼──────────────────┐
    │      │                  │
    ▼      ▼                  ▼
┌────────┐ ┌──────────────┐ ┌──────────────┐
│Deacon  │ │ Witness (×N) │ │ Crew (×N)    │
│(1/town)│ │ (1/rig)      │ │ (human devs) │
└────────┘ └──────┬───────┘ └──────────────┘
                  │
           ┌──────┼──────────┐
           │      │          │
           ▼      ▼          ▼
         ┌──────────────┐ ┌──────────────┐
         │Polecat (×N)  │ │ Refinery     │
         │(workers/rig) │ │ (1/rig)      │
         └──────────────┘ └──────────────┘
```

### Agent Roles

| Agent | Scope | Count | Primary Responsibility |
|-------|-------|-------|----------------------|
| **Mayor** | Town | 1 | Global coordinator — session lifecycle, ACP/TMux dual-mode |
| **Deacon** | Town | 1 | Daemon supervisor — patrol cycles, stuck detection, redispatch |
| **Witness** | Rig | 1 per rig | Per-rig lifecycle manager — polecat health, protocol dispatch |
| **Refinery** | Rig | 1 per rig | Merge queue manager — batch-then-bisect, quality gates |
| **Polecat** | Rig | N per rig | Worker agent — persistent identity, ephemeral sessions, git worktrees |
| **Crew** | Rig | N per rig | Long-lived human-controlled developer sessions |

## Dual-Mode Architecture

Mayor supports two operational modes:

| Mode | Transport | Session | Use Case |
|------|-----------|---------|----------|
| **TMux** | TMux CLI | Interactive terminal | Traditional agent sessions |
| **ACP** | JSON-RPC over stdio | IDE-integrated | Agent Communication Protocol for IDEs |
| **Both** | TMux + ACP | Concurrent | Transition period or dual access |

Mode detection follows: `both > acp > tmux > none` priority hierarchy.

## Key Architectural Decisions

1. **Git-backed persistence** — All state (beads, events, config) is git-tracked, enabling versioned history and conflict resolution
2. **Message-based coordination** — Agents communicate via mail (persistent) and nudge (transient), not shared memory
3. **Persistent identity, ephemeral sessions** — Polecats survive session restarts; worktrees and bead chains persist
4. **Socket isolation** — TMux uses dedicated `-L` socket flag to prevent cross-town interference
5. **Event-driven feeding** — Convoy dispatch is reactive (triggered by merge completion), not polling-based
6. **Dual storage modes** — Mail supports beads-backed (git) and legacy JSONL for migration flexibility
