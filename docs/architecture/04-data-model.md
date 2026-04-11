# 04 — Data Model

> Entity-relationship diagram and schema documentation for all persistent state.

## ERD Diagram

See [diagrams/erd-dolt-schema.puml](diagrams/erd-dolt-schema.puml)

## Storage Layers

Gas Town uses a **multi-layer persistence model** with git-backed and filesystem-backed storage:

| Layer | Technology | Location | Purpose |
|-------|-----------|----------|---------|
| **Beads Store** | Git-backed structured data | `.beads/` per rig | Issues, mail, MRs, agent state |
| **State Files** | JSON files | `.runtime/` | Heartbeat, health, pause, redispatch |
| **Events Log** | Append-only JSONL | `.events.jsonl` | Audit trail + curated feed |
| **Nudge Queue** | JSON files per session | `.runtime/nudge_queue/` | Transient notification delivery |
| **Config Files** | JSON/TOML | Various | Town, rig, role, overseer config |
| **Dolt Database** | Dolt/MySQL | Dolt server | Structured queries on beads data |

---

## 1. Beads Store Schema (`.beads/`)

### Issue

Primary work unit — tasks, bugs, features, epics, convoys, etc.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Unique issue identifier |
| `title` | string | Issue title |
| `type` | enum | task, bug, feature, epic, chore, decision, message, event, convoy, question, docs |
| `status` | enum | open, in_progress, closed, staged_* |
| `priority` | int | P0 (critical) through P4 (backlog) |
| `assignee` | string | Assigned agent/crew member |
| `labels` | []string | Searchable metadata tags |
| `created_at` | time.Time | Creation timestamp |
| `updated_at` | time.Time | Last modification |
| `closed_at` | time.Time | Completion timestamp |

### Dependency

Edges between issues representing blocking relationships.

| Field | Type | Description |
|-------|------|-------------|
| `from_id` | string (FK→Issue) | Dependent issue |
| `to_id` | string (FK→Issue) | Dependency target |
| `type` | enum | blocks, conditional-blocks, waits-for, merge-blocks, parent-child |

**Blocking semantics:**
- `blocks` — Hard blocker; must close before dependent can proceed
- `conditional-blocks` — Conditional; may be waived
- `waits-for` — Async dependency
- `merge-blocks` — Requires code to be merged (not just issue closed)
- `parent-child` — **Non-blocking** — leaf tasks proceed even if parent epic is open

### Agent Bead

Per-polecat work tracking entry.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Bead identifier |
| `agent_name` | string | Polecat name |
| `rig` | string | Rig assignment |
| `issue_id` | string (FK→Issue) | Assigned work item |
| `state` | enum | working, idle, done, stuck, zombie |
| `branch` | string | Git branch name |
| `exit` | string | COMPLETED, ESCALATED, DEFERRED |
| `agent_fields` | struct | Extended agent metadata |

### Mail Bead

Persistent messages stored as beads with label-based state tracking.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | Message identifier |
| `from` | string | Sender address |
| `to` | string | Recipient address |
| `subject` | string | Message subject |
| `body` | string | Message content |
| `timestamp` | time.Time | Send time |
| `labels` | []string | State tracking (see below) |

**Label-based delivery tracking:**
- `delivery:pending` — Phase 1: message sent
- `delivery:acked` — Phase 2: recipient acknowledged
- `delivery-acked-by:<name>` — Who acknowledged
- `delivery-acked-at:<timestamp>` — When acknowledged
- `read` — Recipient marked as read

### Merge Request

Merge queue entries with phase tracking.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string (PK) | MR identifier |
| `branch` | string | Source branch |
| `target` | string | Target branch (usually main) |
| `source_issue` | string (FK→Issue) | Associated issue |
| `worker` | string | Assigned worker |
| `rig` | string | Rig name |
| `priority` | int | MR priority |
| `retry_count` | int | Failure retry count |
| `convoy_id` | string (FK→Issue) | Parent convoy if any |
| `phase` | MRPhase | Ready→Claimed→Preparing→Prepared→Merging→Merged|Rejected|Failed |
| `pre_verified` | bool | Skip gates if polecat pre-verified |
| `blocked_by` | []string | Blocking MR IDs |

---

## 2. State Files (`.runtime/`)

### Heartbeat (`heartbeat.json`)
Written by Deacon on each patrol cycle.

```json
{
  "timestamp": "2026-04-10T10:30:00Z",
  "cycle": 142,
  "last_action": "patrol-complete",
  "healthy_agents": 5,
  "unhealthy_agents": 1
}
```

### Health Check State (`health_check.json`)
Per-agent health tracking for stuck detection.

```json
{
  "agents": {
    "furiosa": {
      "agent_id": "furiosa",
      "consecutive_failures": 3,
      "force_kill_count": 1,
      "last_ping_time": "2026-04-10T10:29:00Z",
      "last_force_kill_time": "2026-04-10T09:00:00Z"
    }
  },
  "last_updated": "2026-04-10T10:30:00Z"
}
```

### Pause State (`pause.json`)
Deacon patrol pause/resume control.

```json
{
  "paused": true,
  "reason": "Maintenance window",
  "paused_at": "2026-04-10T08:00:00Z",
  "paused_by": "overseer"
}
```

### Redispatch State (`redispatch.json`)
Tracks failed bead retry attempts across rigs.

```json
{
  "convoys": {
    "bead-123": {
      "bead_id": "bead-123",
      "source_rig": "gastown",
      "attempts": ["gastown", "beads-rig"],
      "last_attempt_time": "2026-04-10T10:00:00Z"
    }
  }
}
```

### Session Heartbeat (`<session>.heartbeat.json`)
Per-session v2 heartbeat with state tracking.

```json
{
  "timestamp": "2026-04-10T10:30:00Z",
  "state": "working",
  "context": "processing issue #42",
  "bead": "bead-456"
}
```

### Name Pool (`namepool.json`)
Polecat identity allocation state.

```json
{
  "rig_name": "gastown",
  "theme": "mad-max",
  "in_use": {"furiosa": true, "nux": true},
  "overflow_next": 0,
  "max_size": 50
}
```

---

## 3. Events Log (`.events.jsonl`)

Dual-layer event system with 23+ event types.

### Event Structure
```json
{
  "type": "merge_queue_merged",
  "timestamp": "2026-04-10T10:30:00Z",
  "payload": {"branch": "fix-123", "merge_commit": "abc123"},
  "visibility": "feed-visible"
}
```

### Event Types
| Category | Types |
|----------|-------|
| **Commands** | cmd_start, cmd_complete, cmd_error |
| **Sessions** | session_start, session_stop, session_crash |
| **Witness** | witness_patrol, witness_spawn, witness_zombie |
| **Merge Queue** | merge_queue_ready, merge_queue_merged, merge_queue_failed |
| **Scheduler** | scheduler_dispatch, scheduler_skip |
| **Deacon** | deacon_patrol, deacon_force_kill, deacon_redispatch |

### Curated Feed (`~/.feed.jsonl`)
Filtered subset with `visibility=feed-visible` events only.
Synchronized via cross-process flock for concurrent safety.

---

## 4. Configuration Files

### Town Config (`town.json`)
```json
{
  "type": "town",
  "version": 1,
  "name": "gastown",
  "owner": "gastownhall",
  "agents": {},
  "role_agents": {},
  "cost_tier": "standard"
}
```

### Rig Config (`rig.json`)
```json
{
  "type": "rig",
  "version": 1,
  "name": "gastown",
  "git_url": "git@github.com:gastownhall/gastown.git",
  "default_branch": "main",
  "polecat_pool_size": 5
}
```

### Role Definition (`roles/<name>.toml`)
```toml
role = "witness"
scope = "rig"

[session]
auto_respawn = true
wait_for_agent = true

[env]
GT_ROLE = "witness"

[health]
max_inactivity = "10m"
```
