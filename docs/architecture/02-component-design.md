# 02 — Component Design

> Package dependency map and internal component architecture for the `gt` CLI binary.

## C4 Component Diagram

See [diagrams/c4-component.puml](diagrams/c4-component.puml)

## Package Layers

### Layer 1: Command Layer
| Package | Files | Purpose |
|---------|-------|---------|
| `cmd/gt/main.go` | 1 | Entry point — calls `cmd.Execute()` |
| `internal/cmd/` | 289 | Cobra command hierarchy — 7 groups |

**Command Groups:**
1. **GroupWork** — convoy, molecule, hook, sling, formula
2. **GroupAgents** — polecat, witness, refinery, crew, deacon
3. **GroupComm** — mail, nudge, feed, signal
4. **GroupServices** — mayor, dolt, proxy, web
5. **GroupWorkspace** — rig, config, install, doctor
6. **GroupConfig** — role, config, upgrade
7. **GroupDiag** — doctor, status, health, metrics, costs

### Layer 2: Core Agent Subsystems

| Package | Key Types | Dependencies |
|---------|-----------|-------------|
| `mayor/` | Manager, MayorStatus, Mode, CleanupVetoChecker | acp, config, session, tmux, templates, workspace |
| `deacon/` | Manager, Heartbeat, AgentHealthState, RedispatchState, PauseState | config, runtime, session, tmux, constants |
| `witness/` | Manager, HandlerResult, MessageDeduplicator, ProtocolType | beads, mail, polecat, tmux, rig, session, nudge |
| `refinery/` | Manager, Engineer, MRInfo, MergeQueueConfig, BatchConfig | beads, config, git, nudge, rig, session, tmux, mail, util |
| `polecat/` | Manager, SessionManager, NamePool, Polecat, State | git, beads, config, tmux, rig, session, doltserver |
| `crew/` | Manager, CrewWorker | tmux, config, rig |

### Layer 3: Communication

| Package | Key Types | Dependencies |
|---------|-----------|-------------|
| `mail/` | Router, Mailbox, Resolver, Message, Recipient | beads, config, nudge, session, tmux, workspace, telemetry |
| `protocol/` | HandlerRegistry, MessageType, *Payload types, WitnessHandler, RefineryHandler | mail, witness |
| `nudge/` | QueuedNudge, Poller, Watcher | (stdlib only + OS-specific) |
| `mq/` | Queue | (minimal) |

### Layer 4: Work Tracking

| Package | Key Types | Dependencies |
|---------|-----------|-------------|
| `convoy/` | StoreResolver | beads, util |
| `beads/` | Beads | external: beads SDK |
| `hooks/` | HooksConfig, SettingsJSON, Installer | hookutil |
| `formula/` | Formula, Leg, Step, Synthesis | BurntSushi/toml |

### Layer 5: Infrastructure

| Package | Key Types | Dependencies |
|---------|-----------|-------------|
| `session/` | SessionConfig, PrefixRegistry, AgentIdentity, BeaconConfig | config, tmux, constants |
| `config/` | TownConfig, AgentPresetInfo, RoleDefinition, OperationalConfig | scheduler/capacity, BurntSushi/toml |
| `rig/` | Rig, RigConfig, Manager, ConfigResult | config, beads, git, hooks, wisp, util |
| `tmux/` | Tmux, Theme, SessionMode | config, constants, telemetry |
| `acp/` | Proxy, Propeller, JSONRPCMessage | nudge, style, townlog |
| `agent/` | StateManager[T any], LocalProvider | (minimal) |
| `scheduler/` | PlanDispatch, DispatchCycle | (stdlib only) |
| `events/` | Logger, Event (23+ types) | flock sync |
| `state/` | MachineState | XDG paths |
| `git/` | Git | (external: git CLI) |
| `telemetry/` | Provider | OpenTelemetry SDK |

## Dependency Flow

```
cmd/ ──────────────────────────────────────────────┐
  │                                                │
  ├──→ mayor/ ──→ acp/ ──→ nudge/                 │
  │      ├──→ session/ ──→ config/                 │
  │      └──→ tmux/ ──→ config/                    │
  │                                                │
  ├──→ deacon/ ──→ session/ ──→ config/            │
  │                                                │
  ├──→ witness/ ──→ polecat/ ──→ git/              │
  │      ├──→ protocol/ ──→ mail/ ──→ beads/       │
  │      └──→ mail/ ──→ nudge/                     │
  │                                                │
  ├──→ refinery/ ──→ protocol/ ──→ mail/           │
  │      ├──→ git/                                 │
  │      └──→ beads/                               │
  │                                                │
  ├──→ polecat/ ──→ git/, beads/, session/, tmux/  │
  │                                                │
  ├──→ convoy/ ──→ beads/                          │
  │                                                │
  └──→ rig/ ──→ config/, beads/, git/, hooks/      │
```

## Key Dependency Rules

1. **config/** has zero internal/ imports — it's the foundational package imported by all others
2. **nudge/** is stdlib-only — designed for minimal coupling
3. **protocol/** depends only on mail/ — thin message layer
4. **scheduler/** is stdlib-only — pure function dispatch planning
5. Communication flows downward: `cmd → agents → communication → tracking → infrastructure`
6. No circular dependencies between agent packages

## Beads-Exempt Commands

Commands that work without beads/git initialized:
```
version, help, completion, crew, polecat, witness, refinery, status,
mail, hook, prime, nudge, seance, doctor, dolt, handoff, costs, feed,
rig, config, install, tap, dnd, estop, thaw, signal, metrics, krc,
run-migration, health, upgrade, heartbeat
```
