# 07 — State Machines

> All state machine diagrams for agent lifecycle, convoy transitions, and protocol states.

## State Machine Diagrams

- [diagrams/state-agent-lifecycle.puml](diagrams/state-agent-lifecycle.puml) — Full polecat lifecycle
- [diagrams/state-convoy.puml](diagrams/state-convoy.puml) — Convoy work batch lifecycle
- [diagrams/state-protocol.puml](diagrams/state-protocol.puml) — MR phase state machine

---

## 1. Polecat Agent Lifecycle

### States

| State | Session | Worktree | Transitions To |
|-------|---------|----------|---------------|
| **Unallocated** | — | — | Creating (AllocateAndAdd) |
| **Creating** | — | Being created | Working (session started) |
| **Working** | Active | Present | Done (POLECAT_DONE), Stuck (heartbeat), Zombie (crash) |
| **Done** | Active/killed | Present | Idle (no MR), MergeQueue (MERGE_READY) |
| **MergeQueue** | Varies | Present | Idle (MERGED), Working (FIX_NEEDED/REWORK) |
| **Idle** | Killed | Preserved | Working (Sling + Start) |
| **Stuck** | Active | Present | Working (assisted), Idle (force reset) |
| **Zombie** | Active | Missing | Working (RepairWorktree), Nuked |
| **Nuked** | Killed | Removed | Unallocated (name returned to pool) |

### Persistent Polecat Model (gt-4ac)

Key invariants:
- **Name persists** — identity, CV chain, and mailbox survive across idle/working cycles
- **Sandbox (worktree) persists** — only removed on explicit nuke
- **Session is transient** — killed on idle, re-spawned on assignment
- **Heartbeat tracks state** — working, idle, exiting, stuck (v2 heartbeats)

### Session Lifecycle (14-step)

```
1. Validate config
2. Resolve agent preset
3. Create TMux session
4. Set environment (GT_TOWN_ROOT, GT_ROLE, etc.)
5. Apply theme colors
6. Install Claude Code hooks/settings
7. Set session variables
8. Send startup beacon
9. Wait for GT_AGENT_READY env var
10. Set agent ready flag
11. Start heartbeat
12. Configure auto-respawn (if enabled)
13. Emit session_start event
14. Return StartResult
```

---

## 2. Convoy State Machine

### States

| State | Meaning | Terminal |
|-------|---------|---------|
| **Staged** | Dependencies being configured | No |
| **Open** | Active — dispatching and tracking issues | No |
| **Closed** | Complete or manually closed | Yes |

### Issue States (within Open convoy)

| State | Meaning | Transitions |
|-------|---------|-------------|
| **Ready** | Open + no assignee + not blocked + slingable | → Assigned (Sling) |
| **Assigned** | Polecat allocated | → In Progress (working) |
| **In Progress** | Agent working on issue | → Completed, Failed |
| **Completed** | POLECAT_DONE (success) | Terminal |
| **Failed** | POLECAT_DONE (failure) | → Ready (Redispatch), Skipped |
| **Skipped** | Mountain max failures exceeded | Terminal |

### Slingable Types
Types eligible for dispatch: `task`, `bug`, `feature`, `chore`, empty (default task)
Not slingable: `epic`, `decision`, `message`, `event`

### Reactive Feeding
Convoy feeding is **event-driven**, not polling-based:
1. Refinery merges successfully → emits CONVOY_NEEDS_FEEDING
2. Witness receives → calls CheckConvoysForIssue
3. StoreResolver resolves cross-rig dependencies
4. If ready issues exist → feedNextReadyIssue dispatches
5. If all closed → auto-close convoy

---

## 3. MR Phase State Machine (Merge Queue)

### Phases

| Phase | Meaning | Transitions |
|-------|---------|-------------|
| **Ready** | Queued with priority score | → Claimed |
| **Claimed** | Worker assigned | → Preparing, Ready (timeout/release) |
| **Preparing** | Running quality gates | → Prepared, Failed |
| **Prepared** | All gates passed | → Merging |
| **Merging** | Merge in progress | → Merged, Rejected, Failed |
| **Merged** | Successfully merged | Terminal |
| **Rejected** | Conflict or review rejection | Terminal |
| **Failed** | Gate/merge error | → Ready (retry via new MERGE_READY) |

### Validated Transitions
```go
func ValidatePhaseTransition(from, to MRPhase) error
```
Only defined transitions are allowed — prevents invalid state jumps.

### Priority Scoring
```
score = baseScore
  + convoyAgeWeight × convoyAge
  + priorityWeight × priority
  - retryPenalty × retryCount
  + mrAgeWeight × mrAge
```
Higher score → processed first. Convoy age gives naturally increasing priority.

### Batch-then-Bisect Strategy
1. **Assemble batch** — up to MaxBatchSize MRs
2. **Build rebase stack** — sequential rebase of all batch branches
3. **Run gates** — parallel or sequential quality gates
4. **Merge** — single commit for batch
5. **On failure** — binary search to isolate culprit
6. **Retry** — merge non-culprits, send FIX_NEEDED to culprits

### Anomaly Detection
| Anomaly | Detection | Action |
|---------|-----------|--------|
| `stale-claim` | Claimed > StaleClaimTimeout | Warning → Critical escalation |
| `orphaned-branch` | Branch exists, no MR record | Report for cleanup |

---

## 4. Mayor Mode State Machine

### States

| Mode | TMux | ACP | Transition |
|------|------|-----|-----------|
| **None** | — | — | → TMux (StartTMUX), → ACP (StartACP) |
| **TMux** | Active | — | → Both (StartACP), → None (Stop) |
| **ACP** | — | Active | → Both (rare), → None (Stop) |
| **Both** | Active | Active | → ACP (TMux stopped), → TMux (ACP exit) |

**Single-instance ACP enforcement:** Only one ACP process per town (PID file lock).

### ACP Handshake State Machine
```
handshakeInit → waitForInit (expect "initialize")
  → waitForSessionNew (expect "session/new")
  → handshakeComplete
```

---

## 5. Deacon Patrol State Machine

### Heartbeat States

| State | Age | Interpretation |
|-------|-----|---------------|
| **Fresh** | < 5 min | Healthy — patrol completed recently |
| **Stale** | 5-20 min | Warning — patrol may be stuck |
| **VeryStale** | > 20 min | Critical — deacon needs restart |

### Agent Health States

```
Responsive → Failure(1) → Failure(2) → ... → Failure(N) → Force-Kill
                                                              ↓
                                                          Cooldown
                                                              ↓
                                                      New ping cycle
```

### Stuck Detection Config
```go
type StuckConfig struct {
    PingTimeout         time.Duration  // How long to wait for ping response
    ConsecutiveFailures int            // Failures before force-kill
    Cooldown            time.Duration  // Wait after force-kill before re-check
}
```
