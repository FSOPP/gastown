# 10 — Pitfalls & Recommendations

> Architecture-level pitfalls discovered through systematic codebase analysis.
> Each finding includes precise file/line references, root cause, and actionable fix.

---

## Table of Contents

- [Critical Severity](#critical-severity)
- [High Severity](#high-severity)
- [Medium Severity](#medium-severity)
- [Low Severity](#low-severity)
- [Summary Matrix](#summary-matrix)
- [Risk Assessment](#risk-assessment)
- [Recommended Fix Order](#recommended-fix-order)

---

## Critical Severity

### P01 — Town Log Unbounded Growth

**Severity:** Critical
**Location:** `internal/townlog/logger.go:90`
**Description:** `town.log` is opened with `O_APPEND|O_CREATE|O_WRONLY` and receives all event types (metrics, errors, warnings, info) with **no rotation mechanism**.
**Impact:** Direct disk exhaustion vector on long-running daemon instances. Unlike daemon logs which have rotation (`internal/daemon/log_rotation.go:18-21` — 100MB max, 3 backups), town.log has none.
**Root Cause:** `LogEvent()` appends unconditionally; no `lumberjack` or size-check wrapper.
**Recommendation:** Wrap `town.log` with `lumberjack.v2` (already a project dependency) with `MaxSize: 50MB`, `MaxBackups: 3`. Alternatively, the existing `logRotationMaxSize`/`logRotationMaxBackups` constants from `internal/daemon/log_rotation.go` could be reused.
**Effort:** S

---

### P02 — Events JSONL Unbounded Growth

**Severity:** Critical
**Location:** `internal/events/events.go:134`
**Description:** `.events.jsonl` is opened `O_APPEND|O_CREATE|O_WRONLY` with no built-in rotation or compaction. KRC pruning exists but is manual, not automatic.
**Impact:** Grows to GB+ over months of operation. Every agent action, state transition, and protocol message generates an event. Feed curator (`internal/feed/curator.go:206`) has a 10MB cap with truncation, but the source events file does not.
**Root Cause:** Append-only design with no compaction policy.
**Recommendation:** Implement log rotation via `lumberjack.v2`. Set `MaxSize: 50MB`, `MaxBackups: 5`. Alternatively, add a `gt events compact` command that archives old events and truncates the active log.
**Effort:** M

---

## High Severity

### P03 — sync.Map Unbounded Growth (4 locations)

**Severity:** High
**Location:** Multiple files (see sub-items)
**Description:** Four `sync.Map` instances grow unbounded with no eviction:

| Map | File:Line | Key Type | Entry Size |
|-----|-----------|----------|------------|
| `sessionNudgeLocks` | `internal/tmux/tmux.go:30` | session name → `chan struct{}` | ~120B |
| `metadataMu` | `internal/doltserver/doltserver.go:185` | file path → `*sync.Mutex` | ~64B |
| `rateLimiters` | `internal/proxy/server.go:78` | cert CN → `*rate.Limiter` | ~96B |
| `processedCloses` | `internal/daemon/convoy_manager.go:109` | issue ID → `bool` | ~40B |

- **sessionNudgeLocks**: `LoadOrStore` at line 1242 adds semaphores per session. **Never calls Delete**. Grows with session churn.
- **metadataMu**: Per-path mutexes via `getMetadataMu()` (line 189). **Never deleted**.
- **rateLimiters**: Per-client-cert limiters via `LoadOrStore` (exec.go:198-202). Code comment acknowledges: *"entries are never evicted; each unique CN accumulates ~200 bytes"*.
- **processedCloses**: Entry deleted only on issue reopen (line 358). Closed issues that never reopen leak permanently.

**Impact:** Memory grows monotonically with unique keys. In deployments with high session churn or many polecats, this accumulates tens of MBs over months.
**Root Cause:** `sync.Map` has no built-in TTL or capacity limit.
**Recommendation:** Implement a TTL-sweep goroutine (e.g., every 5 minutes, delete entries older than 30 minutes). For `sessionNudgeLocks`, add `Delete` in the session cleanup path. For `rateLimiters`, add periodic sweep as the code comment suggests.
**Effort:** M

---

### P04 — Web Dashboard Goroutine Leaks

**Severity:** High
**Location:** `internal/web/handler.go:212-335`
**Description:** Dashboard handler spawns 14 parallel fetch goroutines but provides **no per-goroutine context cancellation**. The done-channel pattern at lines 326-335 waits for all goroutines even after `ctx.Done()`:

```go
select {
case <-done:     // happy path
case <-ctx.Done():
    <-done        // blocks waiting for ALL goroutines regardless
}
```

Each goroutine writes to shared result variables (`convoys`, `workers`, etc.) without synchronization after the timeout fires.
**Impact:** If any `Fetch*()` call blocks (e.g., Dolt connection timeout), the goroutine leaks. Code comment acknowledges: *"Goroutines may still be writing to shared result variables."*
**Root Cause:** Fetcher functions don't accept `context.Context`; no cancellation propagation.
**Recommendation:** Pass `ctx` to each `Fetch*()` method. Use `context.WithTimeout()` per fetch with a shorter deadline than the HTTP handler. Return partial results on timeout instead of blocking.
**Effort:** M

---

### P05 — Batch Merge Failure Cascade Loses MRs

**Severity:** High
**Location:** `internal/refinery/batch.go:100-169`
**Description:** When a merge fails during stack reconstruction, `ProcessBatch` attempts to rebuild the stack from scratch. If **any** rebuild step fails, the function returns an error and all previously-stacked MRs are silently discarded:

```go
for _, prev := range stacked {
    if rebuildErr := e.git.MergeSquash(prev.Branch, prevMsg); rebuildErr != nil {
        return nil, nil, fmt.Errorf("rebuild stack for %s: %w", prev.ID, rebuildErr)
        // ^^^ All prior stacked MRs lost — not re-queued
    }
}
```

**Impact:** Merge requests that were successfully stacked can be permanently lost from the queue if a subsequent MR's rebuild fails.
**Root Cause:** No recovery path for partial-rebuild failure. Error propagation discards the successful portion.
**Recommendation:** On rebuild failure, re-queue all successfully-stacked MRs (write them back to the merge queue mailbox). Add a `result.PartialSuccess` field to track which MRs were processed vs. lost.
**Effort:** M

---

### P06 — Protocol Message Ordering Not Enforced

**Severity:** High
**Location:** `internal/protocol/handlers.go:30-60`
**Description:** `HandlerRegistry.Dispatch()` processes messages in mailbox order (newest-first by timestamp), not logical/causal order. No sequence numbers or vector clocks.
**Impact:** If `POLECAT_DONE` arrives before `MERGE_READY` due to timing or clock skew, the witness state machine sees an unexpected transition. Handlers assume causal ordering (done → merge-ready → merged) but none is enforced at dispatch level.
**Root Cause:** Mailbox is timestamp-ordered, not causally-ordered. No happens-before tracking.
**Recommendation:** Add a sequence number to protocol messages (monotonic per sender). In `Dispatch()`, buffer out-of-order messages and process in sequence. Alternatively, make all handlers fully order-independent by checking preconditions before acting (some already do this).
**Effort:** L

---

### P07 — Redispatch State Unbounded Growth

**Severity:** High
**Location:** `internal/deacon/redispatch.go:297-321`
**Description:** `RedispatchState.Beads` map grows with every failed bead. `PruneRedispatchState()` exists (line 297) with the comment *"Call periodically to prevent unbounded state growth"* — but **no caller invokes it automatically**. Grep of the codebase found no integration into the patrol cycle.
**Impact:** Over months, state file grows with every dispatch failure. Deacon loads increasingly large JSON on each patrol cycle, slowing down health checks.
**Root Cause:** Pruning function implemented but not wired into any lifecycle hook.
**Recommendation:** Call `PruneRedispatchState()` in the Deacon patrol cycle every N iterations (e.g., N=10). This is a one-line integration.
**Effort:** S

---

### P08 — Dolt Server Log File Descriptor Leak

**Severity:** High
**Location:** `internal/daemon/dolt.go:847-875`
**Description:** Log file opened for dolt server stdout/stderr, but closure is deferred to a goroutine that calls `cmd.Wait()`:

```go
logFile, err := os.OpenFile(m.config.LogFile, ...)
go func() {
    _ = cmd.Wait()
    if closeErr := logFile.Close(); closeErr != nil { ... }
}()
```

The process is started with `setSysProcAttr` (detached). If the goroutine panics or `cmd.Wait()` never returns (detached process outlives parent), `logFile` is never closed.
**Impact:** File descriptor leak per dolt server restart. Under repeated restart/crash cycles, FD exhaustion.
**Root Cause:** File lifetime tied to goroutine completion, not to a structured cleanup path.
**Recommendation:** Use `defer logFile.Close()` with a secondary goroutine for wait, or register the file handle in a cleanup list that the daemon supervisor closes on shutdown.
**Effort:** S

---

## Medium Severity

### P09 — Non-Atomic State File Writes (3 locations)

**Severity:** Medium
**Location:** Multiple files
**Description:** Several state files are written with `os.WriteFile()` directly instead of the temp-file-then-rename atomic pattern:

| File | Line | State File | Risk |
|------|------|------------|------|
| `internal/witness/spawn_count.go` | 63 | spawn respawn state | Polecat spawn limits lost; spawn storm (clown show #22) |
| `internal/krc/autoprune.go` | 56 | autoprune.json | Compaction/pruning state corrupted |
| `internal/config/loader.go` | 76, 120 | settings.json, daemon.json | Config corruption on crash |

**Impact:** Partial write on crash leaves corrupted JSON. On next read, the subsystem either panics or resets to defaults silently.
**Root Cause:** `os.WriteFile()` is not atomic on ext4/btrfs — a crash mid-write leaves partial content.
**Recommendation:** Use the atomic write pattern already used elsewhere in the codebase: write to `<file>.tmp`, then `os.Rename()`. Consider extracting a shared `util.AtomicWriteFile()` helper.
**Effort:** S

---

### P10 — ACP Proxy Mutex Proliferation

**Severity:** Medium
**Location:** `internal/acp/proxy.go:45-75`
**Description:** A single `Proxy` struct uses **7 separate mutexes**:

| Mutex | Line | Protects |
|-------|------|----------|
| `sessionMux` (RW) | 50 | Session ID |
| `handshakeMux` | 57 | Handshake state |
| `promptMux` | 58 | Active prompt ID |
| `stdinMux` | 60 | Stdin pipe writes |
| `stdoutMux` | 61 | Stdout pipe reads |
| `startupPromptMux` (RW) | 65 | Startup prompt state |
| `modeMux` (RW) | 73 | Agent mode |

**Impact:** 7 mutexes with no documented lock ordering creates deadlock risk via hold-and-wait. Reasoning about concurrent access becomes very difficult. `stdinMux` and `stdoutMux` are hot-path locks.
**Root Cause:** Incremental addition of synchronization without architectural review.
**Recommendation:** Document lock ordering explicitly (e.g., `sessionMux → handshakeMux → stdinMux`). Consider consolidating related mutexes (handshake + startup prompt, stdin + stdout into a single I/O lock). At minimum, add a comment block at the struct definition listing the lock hierarchy.
**Effort:** M

---

### P11 — Mail Delivery Two-Phase Without Rollback

**Severity:** Medium
**Location:** `internal/mail/delivery.go:25-50`
**Description:** Two-phase delivery writes labels in sequence: `acked_by:<identity>`, `acked_at:<timestamp>`, then `acked` (final commit). If the final label write fails after the first two succeed, the message is in an inconsistent state.
**Impact:** Message appears partially-acked. On retry, `DeliveryAckLabelSequenceIdempotent` may reuse stale timestamps but does not validate label consistency.
**Root Cause:** No rollback mechanism for partial label writes. Beads label writes are individual operations, not transactional.
**Recommendation:** Make the ack check more defensive: on retry, verify all three labels are consistent before considering the message acked. Alternatively, write all labels in a single beads commit (if the beads API supports batched label writes).
**Effort:** M

---

### P12 — Missing Error Wrapping (~48 instances)

**Severity:** Medium
**Location:** Multiple files
**Description:** ~48 instances use `fmt.Errorf("...: %v", err)` instead of `%w`, breaking the error chain. Key examples:

| File | Line | Pattern |
|------|------|---------|
| `internal/witness/handlers.go` | 915 | `"finding town root: %v"` |
| `internal/web/api.go` | 266 | `"command failed: %v"` |
| `internal/refinery/engineer.go` | 392 | `"stale_claim_timeout must be positive, got %v"` |
| `internal/config/loader.go` | 251 | `"stale_claim_timeout must be positive, got %v"` |

**Impact:** Callers cannot use `errors.Is()` or `errors.As()` to inspect root causes. Makes debugging production failures harder.
**Root Cause:** Pre-Go-1.13 error formatting habit; not caught by current linter config.
**Recommendation:** Enable `errorlint` in golangci-lint config to catch `%v` on error types. Fix instances in a single sweep — most are mechanical substitutions.
**Effort:** M

---

### P13 — Missing `rows.Err()` in Database Iteration

**Severity:** Medium
**Location:** `internal/health/health.go:74-85`, `internal/reaper/reaper.go:363-897` (6 locations)
**Description:** Database row iteration loops call `rows.Next()` and `rows.Scan()` but do not check `rows.Err()` after the loop exits:

```go
for rows.Next() {
    var name string
    if err := rows.Scan(&name); err != nil { continue }
    databases = append(databases, name)
}
// MISSING: if err := rows.Err(); err != nil { ... }
```

**Impact:** Iterator errors (network timeout, partial result set) silently dropped. Reaper cleanup operations may act on incomplete data.
**Root Cause:** Omission in row-scanning boilerplate.
**Recommendation:** Add `rows.Err()` check after every row iteration loop. Enable `rowserrcheck` linter in golangci-lint.
**Effort:** S

---

### P14 — Witness Dedup State Lost on Restart

**Severity:** Medium
**Location:** `internal/witness/dedup.go:1-18`
**Description:** `MessageDeduplicator` uses in-memory `map[string]bool` (line 16 comment: *"The map grows without bound — 10k string keys is negligible memory, and correctness matters more than a soft cap."*). State is lost on witness restart.
**Impact:** After witness crash, duplicate protocol messages (POLECAT_DONE, MERGE_READY) may be reprocessed. Most handlers are idempotent, but duplicate merge attempts and duplicate escalations could cause confusing state.
**Root Cause:** Design choice — correctness over memory, but no persistence.
**Recommendation:** Persist last N message IDs to a state file on each patrol cycle (similar to heartbeat.json). On restart, load the file to restore dedup state. Cost: ~1KB per 100 entries.
**Effort:** S

---

### P15 — ACP Log File Unbounded Growth

**Severity:** Medium
**Location:** `internal/acp/propulsion.go:53-56`
**Description:** `acp.log` opened with `O_APPEND|O_CREATE|O_WRONLY`, stored in logger struct. No rotation, no `Close()` on shutdown.
**Impact:** Long-running ACP sessions with `GT_ACP_DEBUG=1` accumulate debug logs indefinitely.
**Root Cause:** Debug logging path not designed for long-lived processes.
**Recommendation:** Wrap with `lumberjack.v2` (MaxSize: 10MB, MaxBackups: 2). Add `Close()` to the propulsion logger and call it on ACP shutdown.
**Effort:** S

---

### P16 — Beads Audit Log Unbounded

**Severity:** Medium
**Location:** `internal/beads/audit.go:96`
**Description:** `audit.jsonl` records all beads mutations via `O_CREATE|O_APPEND|O_WRONLY`. No size limit or archival.
**Impact:** Accumulates full workflow/dispatch history indefinitely. On active rigs with many convoys, grows significantly over months.
**Root Cause:** Append-only audit design with no lifecycle management.
**Recommendation:** Add rotation or integrate with KRC's existing auto-prune mechanism. A 50MB cap with `lumberjack.v2` would retain ~6+ months of history for typical usage.
**Effort:** S

---

### P17 — Temp File Cleanup Dependency

**Severity:** Medium
**Location:** `internal/git/git.go:185, 2156`
**Description:** `os.MkdirTemp("", "gt-clone-*")` and `os.CreateTemp("", "gitmodules-*")` create temp files/dirs but cleanup depends entirely on the caller chain completing without error.
**Impact:** `/tmp` fills with `gt-clone-*` and `gitmodules-*` entries on repeated clone failures.
**Root Cause:** Temp resource cleanup tied to success path, not to `defer`.
**Recommendation:** Add `defer os.RemoveAll(tmpDir)` immediately after creation, or use a cleanup function registered on the calling context.
**Effort:** S

---

### P18 — Config Resolution Order Ambiguity

**Severity:** Medium
**Location:** `internal/config/env.go:20-25`, `internal/config/types.go:73`
**Description:** Configuration resolution order is documented differently in different files:
- `env.go:20` — *"serializes agent config resolution"*
- `types.go:73` — `--agent flag > rig WorkerAgents > town CrewAgents > role agents > defaults`
- `env.go:294` — *"config file first, then process env fallback"*

Same field (`stale_claim_timeout`) validated in both `refinery/engineer.go:392` and `config/loader.go:251` with different error messages.
**Impact:** Config might be resolved differently depending on code path. Operators debugging config issues face conflicting documentation.
**Root Cause:** Multi-layer config stacking with independently-evolving documentation.
**Recommendation:** Add a `gt config explain <key>` command showing the resolution chain (similar to `git config --show-origin`). Centralize validation for shared config keys.
**Effort:** M

---

## Low Severity

### P19 — NamePool Overflow State Inconsistency

**Severity:** Low
**Location:** `internal/polecat/namepool.go:194-238`
**Description:** `InUse` map is explicitly transient (`json:"-"`, discovered via `Reconcile()`), but `OverflowNext` is persisted. If a polecat directory is manually deleted but OverflowNext continues incrementing on restart, name collisions with leftover branches are possible.
**Impact:** Rare — requires manual directory deletion without branch cleanup.
**Root Cause:** Split persistence model (overflow counter persisted, usage map transient).
**Recommendation:** Call `Reconcile()` during polecat GC operations to keep pool state consistent. Add branch existence check before assigning overflow names.
**Effort:** S

---

### P20 — Nudge Queue Orphaned Files

**Severity:** Low
**Location:** `internal/nudge/queue.go`
**Description:** Nudge queue files in `.runtime/nudge_queue/<session>/` (max 50, TTL 30min/2hr) are not cleaned up when a session is killed without draining.
**Impact:** Accumulated expired nudge files in orphaned session directories.
**Root Cause:** No cleanup in session Stop() path.
**Recommendation:** Add nudge queue directory cleanup to session termination. Alternatively, add periodic sweep in Deacon patrol.
**Effort:** S

---

### P21 — PID File Stale Detection Race

**Severity:** Low
**Location:** `internal/acp/proxy.go:1049-1051`
**Description:** PID file monitoring uses `os.Stat()` for existence but doesn't validate the PID belongs to the expected process. OS PID reuse after crash can cause false-positive liveness detection.
**Impact:** Mayor may refuse to start a new ACP session if PID was reused. Requires manual PID file removal.
**Root Cause:** PID reuse by OS after process exit.
**Recommendation:** Check `/proc/<pid>/cmdline` on Linux to verify the process name matches the expected agent binary.
**Effort:** S

---

### P22 — Cross-Process Flock Contention on Events

**Severity:** Low
**Location:** `internal/events/`
**Description:** Events use flock-based synchronization for cross-process safety. Under high concurrency (10+ concurrent agents), flock contention queues up writes.
**Impact:** Event write latency increases under load. Not on critical path.
**Root Cause:** Single file lock for all concurrent writers.
**Recommendation:** Acceptable for typical load (5-10 agents). If scaling beyond, consider per-agent event files merged during compaction, or a Unix domain socket collector.
**Effort:** L

---

## Summary Matrix

| # | Pitfall | Severity | Effort | Category |
|---|---------|----------|--------|----------|
| P01 | Town log unbounded growth | **Critical** | S | Storage |
| P02 | Events JSONL unbounded growth | **Critical** | M | Storage |
| P03 | sync.Map unbounded growth (4 locations) | **High** | M | Memory |
| P04 | Web dashboard goroutine leaks | **High** | M | Concurrency |
| P05 | Batch merge failure loses MRs | **High** | M | Correctness |
| P06 | Protocol message ordering not enforced | **High** | L | Correctness |
| P07 | Redispatch state unbounded growth | **High** | S | Storage |
| P08 | Dolt server log FD leak | **High** | S | Resources |
| P09 | Non-atomic state file writes (3 locations) | Medium | S | Reliability |
| P10 | ACP proxy 7-mutex proliferation | Medium | M | Concurrency |
| P11 | Mail delivery two-phase no rollback | Medium | M | Correctness |
| P12 | Missing error wrapping (~48 instances) | Medium | M | Observability |
| P13 | Missing rows.Err() (7 locations) | Medium | S | Correctness |
| P14 | Witness dedup state lost on restart | Medium | S | Reliability |
| P15 | ACP log unbounded growth | Medium | S | Storage |
| P16 | Beads audit log unbounded | Medium | S | Storage |
| P17 | Temp file cleanup dependency | Medium | S | Resources |
| P18 | Config resolution ambiguity | Medium | M | Usability |
| P19 | NamePool overflow state inconsistency | Low | S | Reliability |
| P20 | Nudge queue orphaned files | Low | S | Storage |
| P21 | PID file stale detection race | Low | S | Process |
| P22 | Flock contention on events | Low | L | Concurrency |

---

## Risk Assessment

### Overall Posture

The codebase demonstrates **mature engineering** with well-considered trade-offs. The supervision tree (Deacon → Witness → Polecat) provides recovery paths, socket isolation prevents cross-town interference, and most protocol handlers are idempotent.

However, **22 pitfalls** were identified across 7 categories:

| Category | Critical | High | Medium | Low | Total |
|----------|----------|------|--------|-----|-------|
| Storage / Growth | 2 | 1 | 3 | 1 | 7 |
| Concurrency | — | 1 | 1 | 1 | 3 |
| Memory | — | 1 | — | — | 1 |
| Correctness | — | 2 | 3 | — | 5 |
| Resources | — | 1 | 1 | — | 2 |
| Reliability | — | — | 2 | 1 | 3 |
| Usability | — | — | 1 | — | 1 |

**Storage/growth** is the dominant risk category — 7 of 22 pitfalls involve unbounded file or memory growth. This is the natural consequence of an append-only, file-based architecture running as long-lived daemons.

### What's Working Well

- **Idempotent handlers** reduce replay risks after crashes
- **File-based state with 0600 permissions** prevents multi-user conflicts
- **Socket isolation** (`internal/tmux/tmux.go`) prevents cross-town interference
- **Daemon log rotation** (`internal/daemon/log_rotation.go`) — 100MB max, 3 backups — properly implemented for daemon-managed logs
- **Feed curator truncation** (`internal/feed/curator.go:206`) — 10MB cap with 50% retention
- **Nudge queue TTL + max depth** — bounded per-session message accumulation

---

## Recommended Fix Order

### Sprint 1 — Quick Wins (Effort S, High Impact)

| # | Fix | Why First |
|---|-----|-----------|
| P01 | Wrap town.log with lumberjack rotation | Critical — disk exhaustion vector |
| P07 | Wire PruneRedispatchState into patrol cycle | High — one-line integration |
| P08 | Fix dolt server logFile closure path | High — FD leak per restart |
| P09 | Use atomic write for spawn_count, autoprune, config | Medium — crash resilience |
| P13 | Add rows.Err() checks (7 locations) | Medium — silent data loss |
| P14 | Persist dedup state to file | Medium — crash-safe idempotency |

### Sprint 2 — Growth Mitigation (Effort M, Systemic Impact)

| # | Fix | Why Next |
|---|-----|----------|
| P02 | Rotate events.jsonl | Critical growth vector |
| P03 | TTL-sweep for sync.Map instances | High — 4 memory leak sites |
| P04 | Pass context to web fetch goroutines | High — goroutine leak |
| P05 | Re-queue MRs on partial batch rebuild failure | High — merge correctness |
| P12 | Enable errorlint, fix %v→%w | Medium — observability improvement |

### Sprint 3 — Hardening (Effort M-L, Defensive)

| # | Fix | Why Later |
|---|-----|-----------|
| P06 | Add sequence numbers to protocol messages | High but large effort |
| P10 | Document mutex lock ordering for ACP proxy | Medium — complexity reduction |
| P11 | Defensive ack validation in mail delivery | Medium — edge case |
| P15-16 | Rotate ACP log + beads audit log | Medium — storage hygiene |
| P18 | Add `gt config explain` command | Medium — operator UX |
