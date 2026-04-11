# 09 — Data Structures & Algorithm Analysis

> Core data structures, algorithms, complexity analysis, and potential pitfalls.

---

## 1. Core Data Structures

### 1.1 NamePool — Identity Allocation

**Location:** `internal/polecat/namepool.go`

**Structure:**
```go
type NamePool struct {
    RigName      string
    Theme        string            // "mad-max", "minerals", "wasteland"
    CustomNames  []string          // User-defined names
    InUse        map[string]bool   // Currently allocated names
    OverflowNext int               // Counter for numeric overflow names
    MaxSize      int               // DefaultPoolSize = 50
}
```

**Algorithm — Next():**
1. Scan themed names array for first non-InUse entry → O(n) where n = pool size
2. If all used, generate overflow name: `strconv.Itoa(OverflowNext++)` → O(1)
3. Mark as InUse, persist to disk

**Complexity:** O(n) scan per allocation; O(1) amortized with overflow
**Persistence:** JSON file on disk, loaded via `Load()`, saved via `Save()`
**Reconciliation:** `Reconcile(rigPath)` syncs InUse with actual filesystem worktrees

### 1.2 HandlerRegistry — Message Dispatch

**Location:** `internal/protocol/handlers.go`

**Structure:**
```go
type HandlerRegistry struct {
    handlers map[MessageType]Handler  // MessageType → handler function
}
```

**Algorithm — ProcessProtocolMessage():**
1. `ParseMessageType(subject)` — string prefix matching → O(k) where k = type count
2. Lookup handler in map → O(1) average
3. Execute handler → varies

**Complexity:** O(1) dispatch (hash map lookup)
**Note:** No handler chain — single handler per message type

### 1.3 MessageDeduplicator — Atomic Check-and-Set

**Location:** `internal/witness/dedup.go`

**Structure:**
```go
type MessageDeduplicator struct {
    processed sync.Map  // messageID → true (lock-free concurrent map)
}
```

**Algorithm — AlreadyProcessed():**
1. `LoadOrStore(messageID, true)` — atomic check-and-set → O(1)
2. Returns `loaded` (true if already existed)

**Complexity:** O(1) per operation
**Note:** Unbounded growth — no eviction policy. In-memory only (lost on restart).

### 1.4 Priority Scoring — MR Queue Ordering

**Location:** `internal/refinery/scoring.go`

**Algorithm — ScoreMR():**
```
score = baseScore
  + convoyAgeWeight × (now - convoyCreatedAt).hours
  + priorityWeight × priority
  - retryPenalty × min(retryCount, maxRetryPenalty)
  + mrAgeWeight × (now - mrCreatedAt).hours
```

**Complexity:** O(1) per MR
**Sorting:** MRs sorted by score descending → O(n log n) for n MRs
**Properties:** Convoy age and MR age increase naturally → FIFO-like behavior with priority override

### 1.5 Batch-then-Bisect — Merge Queue

**Location:** `internal/refinery/engineer.go`

**Algorithm:**
```
1. AssembleBatch(readyMRs, MaxBatchSize) → select top-scored MRs
2. BuildRebaseStack(batch, target) → sequential rebase
3. ProcessBatch(batch) → attempt combined merge
4. If failure: binary search for culprit
   - Merge first half → success? → culprit in second half
   - Repeat until single culprit isolated
5. Merge non-culprits, send FIX_NEEDED to culprits
```

**Complexity:**
- Batch assembly: O(n log n) sort + O(k) selection where k = MaxBatchSize
- BuildRebaseStack: O(k) sequential rebases
- Bisect on failure: O(k × log k) merges in worst case
- Total: O(n log n + k log k) — practical k is small (5-10)

### 1.6 Heartbeat Age Computation

**Location:** `internal/deacon/heartbeat.go`

**Algorithm:**
```go
func (h *Heartbeat) Age() time.Duration { return time.Since(h.Timestamp) }
func (h *Heartbeat) IsFresh() bool      { return h.Age() < 5*time.Minute }
func (h *Heartbeat) IsStale() bool      { return h.Age() >= 5*time.Minute && h.Age() < 20*time.Minute }
func (h *Heartbeat) IsVeryStale() bool  { return h.Age() >= 20*time.Minute }
```

**Complexity:** O(1) — pure time arithmetic

### 1.7 Address Resolution

**Location:** `internal/mail/resolver.go`

**Algorithm:**
1. Parse address format (rig/role, queue:name, channel:name, group:name)
2. For patterns (@town, @crew): expand to all matching agents → O(n) agents
3. For groups/lists: look up config → O(m) members
4. Validate each recipient exists → O(1) per recipient

**Complexity:** O(n + m) for pattern expansion; O(1) for direct addresses

### 1.8 Convoy Cross-Rig Resolution

**Location:** `internal/convoy/store_resolver.go`

**Algorithm — ResolveIssues():**
1. Group issue IDs by prefix → route to correct beads store per rig
2. For each store: batch query issues → O(n) per store
3. Combine results

**Complexity:** O(n) where n = total issues across rigs
**Note:** Cross-database joins not supported — manual stitch in Go

### 1.9 Config 4-Layer Stacking

**Location:** `internal/rig/config.go`

**Algorithm — GetConfig():**
```
1. Check Wisp (local transient) → O(1) map lookup
2. Check Bead (identity labels) → O(m) label scan
3. Check Town (defaults) → O(1) map lookup
4. Check System (compiled-in) → O(1) map lookup
5. Return first non-nil → first-wins semantics
```

**Complexity:** O(m) where m = number of bead labels; O(1) for other layers
**Exception:** `priority_adjustment` uses addition across all layers

---

## 2. Algorithm Summary

| Algorithm | Location | Time | Space | Notes |
|-----------|----------|------|-------|-------|
| Name allocation | namepool.go | O(n) scan | O(n) pool | Overflow is O(1) |
| Message dispatch | handlers.go | O(1) | O(k) handlers | Hash map |
| Dedup check | dedup.go | O(1) | O(msg count) | No eviction! |
| Priority scoring | scoring.go | O(1) per MR | O(1) | Pure computation |
| Batch-bisect | engineer.go | O(k log k) | O(k) | k = batch size |
| Address resolution | resolver.go | O(n + m) | O(n + m) | Pattern expansion |
| Cross-rig resolve | store_resolver.go | O(n) | O(n) | Multi-store stitch |
| Config lookup | config.go | O(m) labels | O(1) | 4-layer stack |
| Heartbeat check | heartbeat.go | O(1) | O(1) | Time comparison |
| Stuck detection | stuck.go | O(a) agents | O(a) state | Per-patrol scan |
| FNV32a theming | tmux.go | O(name len) | O(1) | Deterministic hash |

---

## 3. Concurrency Primitives

| Primitive | Location | Purpose |
|-----------|----------|---------|
| `sync.Map` | `witness/dedup.go` | Lock-free message deduplication |
| `sync.RWMutex` | `agent/state.go` | StateManager generic state protection |
| `sync.RWMutex` | `tmux/tmux.go` | Default socket name access |
| `chan struct{}` | `tmux/tmux.go` | Per-session nudge semaphore (capacity 1) |
| `sync.WaitGroup` | `mail/router.go` | Wait for async notification delivery |
| `gofrs/flock` | `crew/manager.go` | File-based locks for crew operations |
| `flock` | `events/` | Cross-process event log synchronization |
| `atomic` | `acp/proxy.go` | Propelled flag (lock-free boolean) |

---

## 4. In-Memory vs On-Disk Trade-offs

| Structure | Location | Volatile | Growth | Risk |
|-----------|----------|----------|--------|------|
| MessageDeduplicator | witness | In-memory only | Unbounded | Lost on restart |
| NamePool.InUse | polecat | Disk-backed | Bounded (MaxSize) | Stale on crash |
| HandlerRegistry | protocol | In-memory | Fixed (6 types) | None |
| HealthCheckState | deacon | Disk-backed | Bounded (agent count) | Stale on crash |
| RedispatchState | deacon | Disk-backed | Grows with failures | Manual prune |
| NudgeQueue | nudge | Disk-backed (files) | Max 50/session | TTL expiry |
| Events log | events | Disk (append) | Unbounded | flock contention |
