# 06 — Communication Model

> Inter-agent messaging architecture including mail, protocol, nudge, and event systems.

## Communication Diagram

See [diagrams/comm-agent-routing.puml](diagrams/comm-agent-routing.puml)

## Communication Channels

Gas Town uses **four distinct communication channels**, each optimized for different reliability and latency requirements:

| Channel | Persistence | Latency | Use Case |
|---------|-------------|---------|----------|
| **Mail** | Persistent (beads-backed) | Seconds | Structured messages, protocol, tasks |
| **Nudge** | Transient (file-based) | Immediate | Session injection, turn-boundary delivery |
| **Events** | Persistent (JSONL) | Async | Audit trail, feed, observability |
| **Protocol** | Via Mail | Seconds | Witness↔Refinery structured payloads |

---

## 1. Mail System

### Architecture

```
Sender → Router → Resolver → Mailbox(es) → Recipient
                      ↓              ↓
                 (address          (beads or
                  patterns)         JSONL store)
```

### Dual Storage Modes

| Mode | Backend | Performance | Migration |
|------|---------|-------------|-----------|
| **Beads** (current) | Git-backed beads SDK | In-process store (~600ms/op saved) | Primary |
| **Legacy JSONL** | Append-only JSON lines | Fast writes | Deprecated |

### Address Resolution Engine

The `Resolver` maps abstract addresses to concrete recipients:

```
Input: "gastown/witness"
  → Check if rig "gastown" exists
  → Check if role "witness" has session
  → Output: Recipient{Address: "gastown/witness", Type: Agent}

Input: "channel:status"
  → Look up channel config
  → Expand to all subscribers
  → Output: []Recipient (one per subscriber)

Input: "group:leads"
  → Look up group config
  → Expand to all members
  → Output: []Recipient (one per member)
```

### Two-Phase Delivery Tracking

Crash-safe delivery with idempotent acknowledgment:

```
Phase 1 (Send):     label: delivery:pending
Phase 2 (Ack):      labels: delivery:acked
                             delivery-acked-by:<recipient>
                             delivery-acked-at:<timestamp>
```

### Message Lifecycle
1. **Construct** — `NewMessage()` with type, priority, delivery mode
2. **Route** — `Router.Send()` resolves address, writes to mailbox
3. **Deliver** — Queue (poll) or Interrupt (inject into session)
4. **Read** — Agent calls `List()` → `MarkRead(id)`
5. **Acknowledge** — `AcknowledgeDeliveryBead()` for delivery tracking
6. **Close** — `Close(id)` marks message as handled

---

## 2. Protocol Messages (Witness ↔ Refinery)

### Message Type Registry

| Message Type | Direction | Purpose |
|-------------|-----------|---------|
| `MERGE_READY` | Witness → Refinery | Work ready for merge queue |
| `MERGED` | Refinery → Witness | Merge succeeded |
| `MERGE_FAILED` | Refinery → Witness | Merge failed (legacy) |
| `FIX_NEEDED` | Refinery → Polecat | In-place fix required |
| `REWORK_REQUEST` | Refinery → Witness | Rebase/conflict resolution needed |
| `CONVOY_NEEDS_FEEDING` | Refinery → Deacon | Feed convoy next issue |

### Protocol Handler Pattern

```go
// Type-safe dispatch via subject-line parsing
registry := NewHandlerRegistry()
registry.Register(MERGE_READY, func(msg *mail.Message) error {
    payload, _ := ParseMergeReadyPayload(msg.Body)
    return handler.HandleMergeReady(payload)
})

// Processing: parse type → lookup handler → execute
isProtocol, err := registry.ProcessProtocolMessage(msg)
```

### Witness Protocol Types (Internal)

Beyond the inter-agent protocol, Witness handles internal protocol types:

| Type | Source | Handling |
|------|--------|----------|
| `POLECAT_DONE` | Polecat → Witness | HandlePolecatDone — cleanup + merge/idle |
| `LIFECYCLE:Shutdown` | System | Graceful witness shutdown |
| `HELP` | Polecat → Witness | Escalation with severity assessment |
| `DISPATCH_ATTEMPT/OK/FAIL` | Scheduler → Witness | Dispatch tracking |
| `IDLE_PASSIVATED` | Polecat → Witness | Idle state notification |

---

## 3. Nudge System

### Architecture

```
Sender → Queue (filesystem) → Poller/Watcher → TMux Inject
```

**Queue path:** `.runtime/nudge_queue/<session>/<uuid>.json`

### Nudge Properties

| Property | Default | Description |
|----------|---------|-------------|
| Priority | normal | normal (30min TTL) or urgent (2hr TTL) |
| Max Depth | 50 | Per-session queue limit |
| DeliverAfter | now | Delayed delivery support |
| ExpiresAt | +30min/+2hr | TTL based on priority |

### Delivery Modes

| Mode | Mechanism | Use Case |
|------|-----------|----------|
| **Polling** | Periodically scan queue directory | Standard nudge delivery |
| **Watching** | File system watcher (fsnotify) | ACP Propeller event-driven delivery |

### TMux Nudge Lock

Per-session semaphore prevents concurrent nudges to the same session:
```go
sessionNudgeLocks map[string]chan struct{}  // 1-capacity channel per session
nudgeLockTimeout = 30 * time.Second
```

---

## 4. Event System

### Dual-Layer Architecture

```
Event → Raw Log (.events.jsonl)
           ↓ filter by visibility
        Curated Feed (~/.feed.jsonl)
```

### Event Types (23+)

| Category | Event Types |
|----------|------------|
| Commands | cmd_start, cmd_complete, cmd_error |
| Sessions | session_start, session_stop, session_crash |
| Witness | witness_patrol, witness_spawn, witness_zombie, witness_escalation |
| Merge Queue | merge_queue_ready, merge_queue_merged, merge_queue_failed, merge_queue_batch |
| Scheduler | scheduler_dispatch, scheduler_skip, scheduler_capacity |
| Deacon | deacon_patrol, deacon_force_kill, deacon_redispatch |
| Polecat | polecat_done, polecat_sling, polecat_nuke |

### Concurrency Safety

Cross-process flock synchronization ensures concurrent writes don't corrupt the JSONL log.

---

## 5. Inter-Agent Routing Matrix

| From \ To | Mayor | Deacon | Witness | Refinery | Polecat | Crew | Human |
|-----------|-------|--------|---------|----------|---------|------|-------|
| **Mayor** | — | spawn | spawn | — | — | — | status |
| **Deacon** | escalate | self-patrol | health check | — | force-kill | — | — |
| **Witness** | escalate | — | — | MERGE_READY | spawn/monitor | — | — |
| **Refinery** | — | CONVOY_NEEDS_FEEDING | MERGED/REWORK | — | FIX_NEEDED | — | — |
| **Polecat** | — | — | POLECAT_DONE/HELP | — | — | — | — |
| **Crew** | mail | — | status | — | — | — | direct |
| **Human** | start/stop | — | — | — | — | attach | — |
