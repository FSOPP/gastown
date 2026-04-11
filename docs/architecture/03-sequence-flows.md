# 03 — Sequence Flows

> Critical system flows documented as sequence diagrams with PlantUML sources.

## 1. Polecat Lifecycle (Spawn → Work → Merge → Idle/Nuke)

**Diagram:** [diagrams/seq-polecat-lifecycle.puml](diagrams/seq-polecat-lifecycle.puml)

### Flow Summary

| Phase | Actors | Key Operations |
|-------|--------|---------------|
| **1. Allocation** | CLI → Scheduler → NamePool → PoleManager → Git → Beads | PlanDispatch → Next() name → AddWorktree → CreateAgentBead |
| **2. Session Spawn** | CLI → PoleManager → SessionManager → TMux | Sling(issueID) → CreateSession → WaitForAgentReady |
| **3. Completion** | TMux → Witness (POLECAT_DONE via mail) | Parse payload → Check pending MR → Route to merge or idle |
| **4a. Merge Queue** | Witness → Refinery (MERGE_READY) → Git → Witness (MERGED) | ClaimMR → ProcessBatch → Merge → Notify outcome |
| **4b. Fix Needed** | Refinery → Polecat (FIX_NEEDED) | Direct injection — polecat fixes in-place |
| **5. Recycling** | CLI → PoleManager | Sling(newIssueID) reuses same polecat + sandbox |

### Key Invariants
- **Name persists** across idle/working cycles (identity + CV chain + mailbox)
- **Sandbox (worktree) persists** — only removed on explicit `Remove()` (nuke)
- **Session is transient** — killed on Idle, re-spawned on assignment

### Referenced Code
- `internal/polecat/manager.go` — AllocateAndAdd, Sling, Done, Remove
- `internal/polecat/session_manager.go` — Start, Stop, Inject
- `internal/polecat/namepool.go` — Next, Reconcile
- `internal/witness/handlers.go` — HandlePolecatDone
- `internal/refinery/engineer.go` — ProcessMRInfo, ProcessBatch

---

## 2. Mail Flow (Send → Route → Deliver → Read)

**Diagram:** [diagrams/seq-mail-flow.puml](diagrams/seq-mail-flow.puml)

### Flow Summary

| Phase | Key Operations |
|-------|---------------|
| **1. Construction** | NewMessage(from, to, subject, body) with type and delivery mode |
| **2. Resolution** | Resolver.Resolve(address) → pattern matching, config expansion → []Recipient |
| **3. Delivery** | Write bead with `delivery:pending` label; Interrupt → nudge queue inject |
| **4. Reading** | Agent polls with List() → MarkRead(id) |
| **5. Acknowledgment** | Two-phase: `delivery:pending` → `delivery:acked` + `delivery-acked-by:<name>` |

### Address Formats
| Format | Example | Resolution |
|--------|---------|-----------|
| `rig/role` | `gastown/witness` | Direct to agent |
| `rig/crew/name` | `gastown/crew/dom` | Named crew member |
| `rig/polecats/name` | `gastown/polecats/furiosa` | Specific polecat |
| `queue:name` | `queue:review` | Claim-based distribution |
| `channel:name` | `channel:status` | Broadcast to all subscribers |
| `group:name` | `group:leads` | Config-based expansion |

### Referenced Code
- `internal/mail/router.go` — Send, WaitPendingNotifications
- `internal/mail/resolver.go` — Resolve
- `internal/mail/mailbox.go` — List, Get, Close, MarkRead
- `internal/mail/delivery.go` — AcknowledgeDeliveryBead

---

## 3. Convoy Flow (Create → Feed → Close)

**Diagram:** [diagrams/seq-convoy-flow.puml](diagrams/seq-convoy-flow.puml)

### Flow Summary

| Phase | Key Operations |
|-------|---------------|
| **1. Creation** | `bd create --type=convoy` + `bd dep add <convoy> <issue>` |
| **2. Dispatch** | PlanDispatch selects ready issues (open + no assignee + not blocked + slingable) |
| **3. Merge Trigger** | Refinery sends CONVOY_NEEDS_FEEDING after merge |
| **4. Reactive Feeding** | CheckConvoysForIssue → feedNextReadyIssue (cross-rig resolution) |
| **5. Completion** | All tracked issues closed → auto-close convoy |

### Mountain Failure Tracking
After MountainMaxFailures (3) consecutive polecat failures on the same issue:
- **Mountain convoy** → auto-skip issue, feed next
- **Regular convoy** → log warning, surface data for human judgment

### Referenced Code
- `internal/convoy/store_resolver.go` — StoreResolver, CheckConvoysForIssue
- `internal/protocol/messages.go` — NewConvoyNeedsFeedingMessage

---

## 4. Escalation Flow (Severity Routing)

**Diagram:** [diagrams/seq-escalation.puml](diagrams/seq-escalation.puml)

### Severity Routing Matrix

| Severity | Category | Target | Delivery |
|----------|----------|--------|----------|
| **Critical (P0)** | emergency, lifecycle | Mayor + Human Overseer | Interrupt |
| **High (P1)** | blocked, failed | Mayor (+ Deacon redispatch) | High priority mail |
| **Medium (P2)** | decision, help | SuggestTo target (peer/crew) | Normal mail |

### Redispatch Escalation Path
1. Bead fails on Rig A → Record attempt
2. Check cooldown → Retry on Rig B
3. After max attempts (configurable) → Escalate to Mayor
4. Record escalation time for audit

### Referenced Code
- `internal/witness/protocol.go` — HelpPayload, HelpAssessment, HelpCategory, HelpSeverity
- `internal/deacon/redispatch.go` — Redispatch, BeadRedispatchState

---

## 5. Deacon Patrol Cycle

**Diagram:** [diagrams/seq-deacon-patrol.puml](diagrams/seq-deacon-patrol.puml)

### Patrol Steps

| Step | Operation | State File |
|------|-----------|-----------|
| **0. Wake** | Touch heartbeat with "patrol-start" | heartbeat.json |
| **1. Pause Check** | IsPaused() — skip if paused | pause.json |
| **2. Health Check** | Per-agent ping → failure tracking → force-kill after threshold | health_check.json |
| **3. Stale Hooks** | Scan for inactive worktrees | (filesystem) |
| **4. Feed Stranded** | Check convoys with unfed ready issues | feed_stranded.json |
| **5. Redispatch** | Retry failed beads on different rigs | redispatch.json |
| **6. Complete** | Touch heartbeat with "patrol-complete" | heartbeat.json |

### Heartbeat Staleness
| Freshness | Age | Action |
|-----------|-----|--------|
| **Fresh** | < 5 min | Healthy — no action |
| **Stale** | 5-20 min | Warn — may need attention |
| **VeryStale** | > 20 min | Critical — restart needed |

### Referenced Code
- `internal/deacon/heartbeat.go` — Heartbeat, Touch, IsFresh/IsStale/IsVeryStale
- `internal/deacon/stuck.go` — StuckConfig, AgentHealthState, HealthCheckState
- `internal/deacon/redispatch.go` — RedispatchState, Redispatch
- `internal/deacon/feed_stranded.go` — FeedStrandedState
- `internal/deacon/pause.go` — PauseState, IsPaused, Pause, Resume
