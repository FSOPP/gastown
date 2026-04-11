# 05 — Class Hierarchy

> Manager pattern, interface contracts, and type relationships across subsystems.

## Class Diagrams

- [diagrams/class-managers.puml](diagrams/class-managers.puml) — Manager types and state structures
- [diagrams/class-protocol.puml](diagrams/class-protocol.puml) — Protocol and communication types

## Manager Pattern

Every agent subsystem follows a consistent **Manager pattern** with these invariants:

```go
// Informal interface — not declared in code, but consistently implemented
type AgentManager interface {
    SessionName() string
    IsRunning() (bool, error)
    Status() (*tmux.SessionInfo, error)
    Start(...) error
    Stop() error
}
```

### Manager Implementations

| Manager | Package | Extra Capabilities |
|---------|---------|-------------------|
| `mayor.Manager` | `internal/mayor/` | CombinedStatus(), StartTMUX(), StartACP() — dual-mode |
| `deacon.Manager` | `internal/deacon/` | Standard TMux lifecycle |
| `witness.Manager` | `internal/witness/` | IsHealthy(maxInactivity) — zombie detection |
| `refinery.Manager` | `internal/refinery/` | IsHealthy(maxInactivity) + Engineer for merge processing |
| `polecat.Manager` | `internal/polecat/` | AllocateAndAdd(), Sling(), Done(), Remove() — full lifecycle |
| `crew.Manager` | `internal/crew/` | File-locked operations via gofrs/flock |

### Manager Construction

All managers follow constructor injection:
```go
// Rig-scoped managers
mayor.NewManager(townRoot string)
deacon.NewManager(townRoot string)
witness.NewManager(r *rig.Rig)
refinery.NewManager(r *rig.Rig)
polecat.NewManager(r *rig.Rig, g *git.Git, t *tmux.Tmux)
```

---

## Generic State Pattern

### StateManager[T any]

**Location:** `internal/agent/state.go`

```go
type StateManager[T any] struct {
    state          T
    mu             sync.RWMutex
    defaultFactory func() T
}

func (sm *StateManager[T]) Get() T
func (sm *StateManager[T]) Set(state T)
func (sm *StateManager[T]) Update(fn func(T) T)
```

Thread-safe generic state management with RWMutex protection. Used by LocalProvider for ACP agent state.

---

## Protocol Type Hierarchy

### Handler Registry Pattern

**Location:** `internal/protocol/`

```go
type Handler func(msg *mail.Message) error

type HandlerRegistry struct {
    handlers map[MessageType]Handler
}

func (r *HandlerRegistry) Register(msgType MessageType, handler Handler)
func (r *HandlerRegistry) Handle(msg *mail.Message) error
func (r *HandlerRegistry) CanHandle(msg *mail.Message) bool
func (r *HandlerRegistry) ProcessProtocolMessage(msg *mail.Message) (isProtocol bool, err error)
```

### Interface Contracts

```go
type WitnessHandler interface {
    HandleMerged(payload *MergedPayload) error
    HandleMergeFailed(payload *MergeFailedPayload) error
    HandleReworkRequest(payload *ReworkRequestPayload) error
}

type RefineryHandler interface {
    HandleMergeReady(payload *MergeReadyPayload) error
}
```

### Default Implementations

| Type | Package | Handlers |
|------|---------|----------|
| `DefaultWitnessHandler` | `internal/protocol/` | HandleMerged → auto-nuke polecat; HandleMergeFailed (legacy); HandleReworkRequest → rebase |
| `DefaultRefineryHandler` | `internal/protocol/` | HandleMergeReady → enqueue; SendMerged, SendFixNeeded, SendReworkRequest |

### Convenience Wrappers
```go
WrapWitnessHandlers(h WitnessHandler) *HandlerRegistry
WrapRefineryHandlers(h RefineryHandler) *HandlerRegistry
```

---

## Mail Type System

### Message Priority and Delivery

| Type | Values | Purpose |
|------|--------|---------|
| `Priority` | Low, Normal, High, Urgent | Delivery urgency |
| `MessageType` | Task, Escalation, Scavenge, Notification, Reply | Content classification |
| `Delivery` | Queue, Interrupt | Poll vs inject |
| `RecipientType` | Agent, Queue, Channel | Target resolution |

### Router → Resolver → Mailbox Chain

```
Router.Send(msg)
  → Resolver.Resolve(msg.To) → []Recipient
  → for each: Mailbox.Write(msg)
  → if Interrupt: Nudge.Queue(session, msg)
```

---

## Polecat Type System

### State Enum

| State | Meaning | Session | Worktree |
|-------|---------|---------|----------|
| `Working` | Actively executing | Alive | Present |
| `Idle` | Between assignments | Killed | Preserved |
| `Done` | Transient — pending cleanup | Alive/killed | Present |
| `Stuck` | Self-reported or heartbeat stale | Alive | Present |
| `Zombie` | Session exists but no worktree | Alive | Missing |

### CleanupStatus

| Status | Meaning | Safe to Remove |
|--------|---------|---------------|
| `CleanupClean` | No uncommitted work | Yes |
| `CleanupUncommitted` | Uncommitted changes | No — recovery needed |
| `CleanupStash` | Stashed changes | No — recovery needed |
| `CleanupUnpushed` | Unpushed commits | No — push first |

### NamePool

Identity allocation with themed names:

| Theme | Examples |
|-------|---------|
| `mad-max` (default) | furiosa, nux, immortan, max |
| `minerals` | quartz, obsidian, granite |
| `wasteland` | (wasteland-themed names) |
| Overflow (>50) | "1", "2", "3", ... |

---

## Config Type Hierarchy

### Agent Preset Registry

`config.AgentPresetInfo` is the **single source of truth** for each supported agent runtime:

| Preset | Command | ACP Support |
|--------|---------|-------------|
| `claude` | `claude` | Yes (native) |
| `gemini` | `gemini` | Yes (subcommand) |
| `codex` | `codex` | Varies |
| `cursor` | `cursor` | Yes |
| `auggie` | `auggie` | Yes |
| `amp` | `amp` | Yes |
| `opencode` | `opencode` | Yes |
| `copilot` | `copilot` | Yes |

### Config Resolution Order
```
--agent flag > rig agent > town agent > role agent > default agent > builtin preset
```

### 4-Layer Config Stacking (Rig)
```
Wisp (local transient) → Bead (identity labels) → Town (defaults) → System (compiled-in)
```
- **First-wins** semantics for most keys
- **Addition** semantics for `priority_adjustment`
