---
description: "Go design pattern expertise covering common patterns (Manager, Registry, State Machine, Actor, Supervision Tree, Event Sourcing) as implemented in multi-agent orchestration systems with data structure and algorithm analysis."
---

# Golang Design Patterns & Data Structures Expertise

## Scope
This prompt provides deep knowledge of Go design patterns, data structures, and algorithms as applied in distributed multi-agent systems, with focus on pattern identification, pitfall analysis, and optimization recommendations.

## Design Patterns Catalog

### 1. Manager Pattern
**Intent**: Central coordinator for a bounded domain, encapsulating state, behavior, and lifecycle.

```go
type Manager struct {
    mu   sync.RWMutex
    cfg  Config
    deps Dependencies
    done chan struct{}
}

func NewManager(cfg Config, deps Dependencies) (*Manager, error) { ... }
func (m *Manager) Start(ctx context.Context) error { ... }
func (m *Manager) Close() error { ... }
```

**Where Used**: Every subsystem — `mail.Manager`, `witness.Manager`, `refinery.Manager`, etc.

**Pitfalls**:
- God object anti-pattern if too many responsibilities accumulate
- Mutex contention under high concurrency if locking is too coarse
- Resource leaks if `Close()` is not called (use `defer` or `t.Cleanup()`)

**Recommendations**:
- Keep Manager focused: ≤ 7 public methods
- Use `sync.RWMutex` (not `sync.Mutex`) for read-heavy workloads
- Always document what the mutex protects

### 2. Handler Registry Pattern
**Intent**: Decouple message producers from consumers via type-based dispatch.

```go
type Handler func(ctx context.Context, msg Message) error

type Registry struct {
    mu       sync.RWMutex
    handlers map[string]Handler
}

func (r *Registry) Register(msgType string, h Handler) { ... }
func (r *Registry) Dispatch(ctx context.Context, msg Message) error { ... }
```

**Where Used**: `protocol/handlers.go` — merge queue message routing

**Pitfalls**:
- Missing handler for new message types (silent drops)
- Panics in handlers crash the entire dispatch loop
- No ordering guarantees between registered handlers

**Recommendations**:
- Return explicit error for unknown types (never silently drop)
- Wrap handler invocations in recover() for resilience
- Consider middleware pattern for cross-cutting concerns (logging, metrics)

### 3. State Machine Pattern
**Intent**: Model entity lifecycle with explicit states and valid transitions.

```go
type State string

const (
    StateSpawned  State = "spawned"
    StateActive   State = "active"
    StateStale    State = "stale"
    StateRecycled State = "recycled"
)

type Transition struct {
    From State
    To   State
}

var validTransitions = map[Transition]bool{
    {StateSpawned, StateActive}:   true,
    {StateActive, StateStale}:     true,
    {StateStale, StateRecycled}:   true,
    {StateActive, StateRecycled}:  true,
}

func (sm *StateMachine) Transition(to State) error {
    t := Transition{From: sm.current, To: to}
    if !validTransitions[t] {
        return fmt.Errorf("invalid transition: %s → %s", sm.current, to)
    }
    sm.current = to
    return nil
}
```

**Where Used**: Agent lifecycle, convoy transitions, protocol message states

**Pitfalls**:
- Missing transitions cause silent failures
- Concurrent state updates without locking
- No audit trail of state changes
- Impossible states representable (invalid enum values)

**Recommendations**:
- Enumerate ALL valid transitions explicitly
- Log every state transition with timestamp
- Use mutex for concurrent access
- Validate state values on deserialization

### 4. Actor Model Pattern
**Intent**: Autonomous entities with private state communicating via message passing.

```go
type Actor struct {
    inbox chan Message
    state ActorState
    done  chan struct{}
}

func (a *Actor) Run(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            return
        case msg := <-a.inbox:
            a.handle(msg)
        }
    }
}

func (a *Actor) Send(msg Message) {
    a.inbox <- msg
}
```

**Where Used**: Mayor, Deacon, Witness, Refinery as persistent autonomous daemons

**Pitfalls**:
- Unbounded inbox channel causes memory pressure
- Blocking send when inbox is full causes upstream goroutine leak
- Slow handler blocks all subsequent messages (head-of-line blocking)
- Lost messages if actor crashes between receive and processing

**Recommendations**:
- Use buffered channels with backpressure: `inbox: make(chan Message, 100)`
- Implement non-blocking send with fallback: `select { case inbox <- msg: default: drop/queue }`
- Consider processing timeout per message
- Persist messages before acknowledging receipt (at-least-once delivery)

### 5. Supervision Tree Pattern
**Intent**: Hierarchical monitoring where parent processes supervise children and handle failures.

```
Boot (every 5min) → checks Deacon health
    └── Deacon (daemon) → patrol cycles across rigs
        └── Witness (per-rig) → monitors polecats
            └── Polecat (worker) → executes tasks
```

**Where Used**: Deacon → Witness → Polecat supervision hierarchy

**Pitfalls**:
- Cascading restarts if parent and child restart simultaneously
- Thundering herd when all children restart at once
- Supervisor itself becoming unresponsive (who watches the watchmen?)
- Restart loop if underlying cause isn't resolved

**Recommendations**:
- Implement backoff on restarts (exponential with jitter)
- Limit restart frequency (e.g., max 3 restarts per 5 minutes)
- External watchdog for top-level supervisor (Boot → Deacon)
- Log restart reasons for post-mortem analysis

### 6. Event Sourcing Pattern
**Intent**: Record all state changes as an append-only log of events.

```go
type Event struct {
    ID        string    `json:"id"`
    Type      string    `json:"type"`
    Timestamp time.Time `json:"ts"`
    Actor     string    `json:"actor"`
    Payload   any       `json:"payload"`
}

// Append-only JSONL file
func (el *EventLog) Append(event Event) error { ... }
func (el *EventLog) Replay(filter Filter) ([]Event, error) { ... }
```

**Where Used**: `events/events.go` — JSONL audit log

**Pitfalls**:
- Unbounded log growth (no compaction strategy)
- Slow replay for large event histories
- Schema evolution (old events don't match new struct)
- Concurrent appends corrupting JSONL lines

**Recommendations**:
- Implement log rotation (daily or size-based) — `lumberjack` already in deps
- Add event versioning field for schema evolution
- Use file locking for concurrent write safety (`gofrs/flock` in deps)
- Build secondary indexes for common query patterns

### 7. Generic State Persistence Pattern
**Intent**: Type-safe persistent state using Go generics.

```go
type StateManager[T any] struct {
    mu   sync.RWMutex
    path string
    data T
}

func NewStateManager[T any](path string) *StateManager[T] { ... }
func (sm *StateManager[T]) Load() (T, error) { ... }
func (sm *StateManager[T]) Store(data T) error { ... }
func (sm *StateManager[T]) Update(fn func(*T)) error { ... }
```

**Where Used**: `agent/state.go`

**Pitfalls**:
- Partial writes on crash (file corruption)
- No schema migration when T changes between versions
- Performance degradation with large state objects (full serialize/deserialize)
- Race between Load and Store from different goroutines

**Recommendations**:
- Atomic write: write to temp file, then rename (crash-safe)
- Add version field to serialized format for migration
- Consider delta updates for large state objects
- The mutex already handles concurrency — ensure all access goes through StateManager

## Data Structure Analysis

### Common Data Structures in Multi-Agent Systems

| Structure | Usage | Complexity | Pitfall |
|-----------|-------|-----------|---------|
| `map[string]*Session` | Active session lookup | O(1) avg | Concurrent access, unbounded growth |
| `[]Bead` | Work item lists | O(n) search | Sorting overhead, memory for large lists |
| `chan Message` | Inter-actor communication | O(1) send/recv | Backpressure, unbounded buffering |
| `sync.Map` | Concurrent key-value | O(1) amortized | No type safety, no iteration guarantees |
| `JSONL file` | Event log | O(1) append, O(n) read | I/O bottleneck, no indexing |
| `Dolt tables` | Persistent structured data | O(log n) query | Connection pool exhaustion, query plan |

### Algorithm Considerations

| Algorithm | Where | Complexity | Risk |
|-----------|-------|-----------|------|
| **Round-robin dispatch** | Scheduler → Polecat assignment | O(1) | Unfair if tasks vary in size |
| **LRU eviction** | Session cache | O(1) with doubly-linked list | Evicting active sessions |
| **Priority queue** | Escalation routing | O(log n) insert/extract | Priority inversion |
| **Topological sort** | Dependency resolution (beads) | O(V+E) | Cycles cause infinite loop |
| **Exponential backoff** | Retry logic | O(1) per attempt | Jitter needed to avoid thundering herd |

## Pattern Detection Methodology

When analyzing code for patterns:

1. **Look for struct with mutex** → Likely Manager or shared state pattern
2. **Look for channel + goroutine** → Likely Actor or Worker Pool
3. **Look for `interface` + `map[Type]Handler`** → Handler Registry
4. **Look for state constants + transition validation** → State Machine
5. **Look for parent spawning/monitoring children** → Supervision Tree
6. **Look for append-only writes** → Event Sourcing
7. **Look for `[T any]` generics** → Generic type pattern
8. **Look for `cobra.Command`** → Command pattern
