# 08 — Design Patterns

> Pattern catalog with code references, intent, structure, and trade-offs.

---

## 1. Coordinator Pattern (Manager)

**Intent:** Each subsystem has a single `Manager` type that coordinates lifecycle operations for its domain.

**Structure:**
- All managers implement: `SessionName()`, `IsRunning()`, `Status()`, `Start()`, `Stop()`
- Managers own TMux session handles and delegate to `internal/session` for lifecycle
- Constructor injection: `NewManager(townRoot)` or `NewManager(rig)`

**Code References:**
- `internal/mayor/manager.go` — MayorManager with dual-mode (TMux + ACP)
- `internal/deacon/manager.go` — DeaconManager
- `internal/witness/manager.go` — WitnessManager
- `internal/refinery/manager.go` — RefineryManager (+ Engineer for processing)
- `internal/polecat/manager.go` — PolecatManager (most complex — full lifecycle)

**Trade-offs:**
- ✅ Consistent API across all agent types
- ✅ Clean separation between lifecycle management and business logic
- ⚠️ No formal interface — pattern is implicit (not enforced by compiler)

---

## 2. Actor Model

**Intent:** Autonomous daemons run in isolated sessions, processing messages from their mailbox.

**Structure:**
- Each actor (Mayor, Deacon, Witness, Refinery) runs in its own TMux session
- Communication via Mail (persistent) and Nudge (transient) — no shared memory
- Each actor processes its inbox on patrol cycles
- Supervision: Deacon patrols → checks Witness → checks Polecat health

**Code References:**
- `internal/mayor/manager.go` — Mayor as top-level actor
- `internal/deacon/heartbeat.go` — Self-monitoring patrol cycle
- `internal/witness/handlers.go` — Message-driven handler dispatch
- `internal/refinery/engineer.go` — Queue-driven processing cycle

**Trade-offs:**
- ✅ Fault isolation — actor crash doesn't affect others
- ✅ Natural concurrency without shared mutable state
- ⚠️ Higher latency than in-process calls (mail round-trip)
- ⚠️ Complex debugging — distributed message traces

---

## 3. Supervision Tree

**Intent:** Hierarchical failure detection and recovery from Mayor down to Polecats.

**Structure:**
```
Mayor
  ├── Deacon (supervisor daemon)
  │     └── monitors all Witnesses and Polecats
  ├── Witness (per-rig)
  │     ├── Polecat (workers)
  │     └── Refinery (merge queue)
  └── Crew (human workers — self-managed)
```

**Code References:**
- `internal/deacon/stuck.go` — AgentHealthState, force-kill with cooldown
- `internal/deacon/heartbeat.go` — Deacon self-monitoring
- `internal/witness/handlers.go` — Zombie detection (Layer 0)
- `internal/witness/mountain.go` — Mountain failure tracking (3-strike rule)

**Trade-offs:**
- ✅ Automatic recovery from transient failures
- ✅ Escalation path for persistent failures
- ⚠️ Recovery may be slow (patrol cycle + cooldown delays)

---

## 4. Worker Pool + Capacity Governor

**Intent:** Polecats are a capacity-governed pool dispatched by the Scheduler.

**Structure:**
- `NamePool` allocates themed identities from a fixed pool
- `Scheduler.PlanDispatch()` is a pure function — enables dry-run planning
- `DispatchCycle` with 5 injected callbacks (capacity, query, execute, onSuccess, onFailure)
- Circuit breaker pattern tracks failed beads across dispatch cycles

**Code References:**
- `internal/polecat/namepool.go` — NamePool with themed names (mad-max, minerals, wasteland)
- `internal/scheduler/` — PlanDispatch (pure function), DispatchCycle
- `internal/polecat/manager.go` — AllocateAndAdd, Sling

**Trade-offs:**
- ✅ Pure function planning enables testing without side effects
- ✅ Themed names improve operator experience
- ✅ Circuit breaker prevents cascading dispatch failures
- ⚠️ Fixed pool size (50 by default) — overflow naming less intuitive

---

## 5. Handler Registry

**Intent:** Type-safe message dispatch without switch statements.

**Structure:**
```go
type HandlerRegistry struct {
    handlers map[MessageType]Handler
}
```
- Messages identified by subject-line parsing: `ParseMessageType(subject)`
- Handlers registered per type: `Register(MERGE_READY, handlerFn)`
- Convenience: `WrapWitnessHandlers()`, `WrapRefineryHandlers()` build registries from interfaces

**Code References:**
- `internal/protocol/handlers.go` — HandlerRegistry, Register, Handle, ProcessProtocolMessage
- `internal/protocol/types.go` — MessageType enum: MERGE_READY, MERGED, FIX_NEEDED, etc.
- `internal/protocol/witness_handlers.go` — DefaultWitnessHandler
- `internal/protocol/refinery_handlers.go` — DefaultRefineryHandler

**Trade-offs:**
- ✅ Open for extension — add new message types without modifying registry
- ✅ Type-safe payload parsing per message type
- ⚠️ Subject-line parsing is fragile — depends on exact format strings
- ⚠️ No handler chain (single handler per type)

---

## 6. State Machine Pattern

**Intent:** Explicit lifecycle states with validated transitions.

**Implementations:**
| Domain | States | Validation |
|--------|--------|-----------|
| **Polecat** | Working, Idle, Done, Stuck, Zombie | Implicit (code paths enforce) |
| **MR Phase** | Ready, Claimed, Preparing, Prepared, Merging, Merged, Rejected, Failed | `ValidatePhaseTransition()` explicit validation |
| **MR Status** | Open, InProgress, Closed | `ValidateTransition()` explicit validation |
| **Mayor Mode** | None, TMux, ACP, Both | CombinedStatus() computes from runtime state |
| **Heartbeat** | Fresh, Stale, VeryStale | Time-based computation |

**Code References:**
- `internal/polecat/types.go` — State enum, CleanupStatus
- `internal/refinery/` — MRPhase, MRStatus, ValidatePhaseTransition
- `internal/deacon/heartbeat.go` — IsFresh, IsStale, IsVeryStale

**Trade-offs:**
- ✅ Prevents invalid transitions (explode early)
- ✅ Self-documenting valid transition paths
- ⚠️ Mixed validation — some state machines explicit, others implicit

---

## 7. Mailbox Pattern

**Intent:** Persistent message stores with thread routing and delivery tracking.

**Structure:**
- Each agent identity has a Mailbox (beads-backed or legacy JSONL)
- Two-phase delivery: `pending` → `acked` with crash-safe idempotent ack
- Thread support: `ThreadID` + `ReplyTo` linking
- Queue & channel modes: claim-based and broadcast distribution

**Code References:**
- `internal/mail/mailbox.go` — Mailbox, List, Get, Close, MarkRead
- `internal/mail/router.go` — Router, Send, WaitPendingNotifications
- `internal/mail/resolver.go` — Resolver, Resolve (address patterns)
- `internal/mail/delivery.go` — AcknowledgeDeliveryBead

**Trade-offs:**
- ✅ Persistent across session restarts
- ✅ In-process store integration saves ~600ms/op
- ⚠️ Beads dependency adds git overhead for every message

---

## 8. Event Sourcing (Audit Log)

**Intent:** Append-only event log with dual-layer visibility filtering.

**Structure:**
```
Event → .events.jsonl (raw, all events)
           ↓ filter
        ~/.feed.jsonl (curated, feed-visible only)
```

**Code References:**
- `internal/events/` — 23+ event types, 20+ payload builders
- Cross-process synchronization via flock

**Trade-offs:**
- ✅ Complete audit trail — nothing lost
- ✅ Feed filtering reduces noise for operators
- ⚠️ JSONL grows unbounded — no built-in compaction
- ⚠️ flock-based sync adds latency under contention

---

## 9. Generic State (StateManager[T any])

**Intent:** Thread-safe generic state container with factory defaults.

**Code References:**
- `internal/agent/state.go` — StateManager[T any] with RWMutex
- Used by LocalProvider for ACP agent state management

**Trade-offs:**
- ✅ Type-safe — no interface{} assertions
- ✅ Thread-safe — RWMutex for concurrent access
- ⚠️ Single generic use — could be simplified to direct mutex use

---

## 10. Template Method (Formula)

**Intent:** TOML-based workflow templates with pluggable composition rules.

**Structure:**
- 4 formula types: Convoy (parallel + synthesis), Workflow (sequential), Expansion (template), Aspect (multi-analysis)
- Each formula defines legs, steps, inputs, variables, and compose rules
- Parser validates type-specific constraints

**Code References:**
- `internal/formula/` — Formula, Leg, Step, Synthesis, ComposeRules, ParseFile, Validate

**Trade-offs:**
- ✅ Declarative workflow definition
- ✅ Supports variable interpolation and defaults
- ⚠️ TOML format is less common than YAML for workflow definitions

---

## 11. Config Layering (Rig)

**Intent:** 4-layer config stacking with wisp→bead→town→system priority.

**Structure:**
```
Wisp (local transient) → Bead (identity labels) → Town (defaults) → System (compiled-in)
```
- First-wins semantics for most keys
- Addition semantics for `priority_adjustment`
- ConfigResult tracks Source for debugging

**Code References:**
- `internal/rig/config.go` — GetConfig, GetBoolConfig, GetIntConfig, ConfigSource
- `internal/rig/overlay.go` — Overlay system for .runtime/ files

**Trade-offs:**
- ✅ Per-agent overrides without code changes
- ✅ Source tracking aids debugging
- ⚠️ 4 layers can be confusing — need good documentation

---

## 12. Socket Isolation (TMux)

**Intent:** Prevent cross-town interference by isolating TMux sessions on named sockets.

**Structure:**
- All TMux commands prepend `-L <socket>` flag
- Package-level RWMutex-protected socket name
- Each town gets its own socket namespace

**Code References:**
- `internal/tmux/tmux.go` — SetDefaultSocket, GetDefaultSocket, BuildCommand
- Per-session nudge locks: channel-based semaphores, 30s timeout

**Trade-offs:**
- ✅ Complete town isolation
- ✅ Deterministic theme assignment (FNV32a hash)
- ⚠️ Requires TMux 3.0+ for socket features
