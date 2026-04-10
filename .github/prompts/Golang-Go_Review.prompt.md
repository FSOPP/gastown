---
description: "Go code review expertise prompt covering code quality standards, security review (gosec/Snyk), performance analysis, Sonar compliance, and review checklist for Go production systems."
---

# Golang Code Review Expertise

## Scope
This prompt provides comprehensive Go code review knowledge covering quality, security, performance, and maintainability standards aligned with golangci-lint, gosec, SonarQube, and Snyk requirements.

## Review Severity Levels

| Level | Definition | Action |
|-------|-----------|--------|
| **Critical** | Security vulnerability, data loss, crash | Block merge — fix immediately |
| **Major** | Bug, race condition, missing error handling | Block merge — fix required |
| **Minor** | Code style, naming, missing docs | Optional fix — note for author |
| **Info** | Suggestion, optimization opportunity | Non-blocking — author decides |

## Code Quality Checklist

### 1. Error Handling
```go
// ✅ GOOD: Wrapped with context
func (m *Manager) getItem(id string) (*Item, error) {
    item, err := m.store.Get(id)
    if err != nil {
        return nil, fmt.Errorf("get item %s: %w", id, err)
    }
    return item, nil
}

// ❌ BAD: Raw error, no context
func (m *Manager) getItem(id string) (*Item, error) {
    return m.store.Get(id) // caller has no idea what operation failed
}

// ❌ BAD: Swallowed error
result, _ := m.store.Get(id) // errcheck will catch this

// ❌ BAD: fmt.Errorf without %w (loses error chain)
return nil, fmt.Errorf("get item: %s", err) // use %w not %s
```

### 2. Concurrency Safety
```go
// ✅ GOOD: Documented mutex scope
type Manager struct {
    mu       sync.RWMutex // protects sessions and state
    sessions map[string]*Session
    state    State
}

// ✅ GOOD: Lock scope matches documentation  
func (m *Manager) GetSession(id string) (*Session, bool) {
    m.mu.RLock()
    defer m.mu.RUnlock()
    s, ok := m.sessions[id]
    return s, ok
}

// ❌ BAD: Unlocked shared map access
func (m *Manager) GetSession(id string) (*Session, bool) {
    s, ok := m.sessions[id] // DATA RACE
    return s, ok
}

// ❌ BAD: Lock held during I/O (can deadlock or block)
func (m *Manager) Save() error {
    m.mu.Lock()
    defer m.mu.Unlock()
    return m.store.Write(m.state) // holds lock during disk I/O
}
```

### 3. Resource Management
```go
// ✅ GOOD: Defer cleanup immediately after creation
f, err := os.Open(path)
if err != nil {
    return fmt.Errorf("open: %w", err)
}
defer f.Close()

// ✅ GOOD: Context-aware goroutine with exit path
func (m *Manager) run(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            return // goroutine exits when context cancelled
        case msg := <-m.inbox:
            m.handle(msg)
        }
    }
}

// ❌ BAD: Goroutine leak — no exit path
go func() {
    for msg := range ch {
        process(msg) // runs forever if ch is never closed
    }
}()

// ❌ BAD: File not closed on error path
f, err := os.Create(path)
if err != nil {
    return err
}
// If WriteAll fails, f is never closed
return WriteAll(f, data)
```

### 4. Interface Compliance
```go
// ✅ GOOD: Interface defined at consumer
// In package A (consumer):
type Sender interface {
    Send(ctx context.Context, msg Message) error
}

// In package B (provider):
type MailManager struct { ... }
func (m *MailManager) Send(ctx context.Context, msg Message) error { ... }

// ❌ BAD: Interface defined at provider (Go anti-pattern)
// In package B (provider):
type SenderInterface interface { ... } // Don't do this
```

## Security Review Checklist (gosec + Snyk)

### gosec Rules Applied
| Rule | Description | Review Action |
|------|-----------|---------------|
| G101 | Hardcoded credentials | Check for passwords, tokens, API keys in source |
| G104 | Unhandled errors | Every error return must be checked |
| G107 | URL from variable | Verify URL sources are trusted |
| G110 | Decompression bomb | Check archive extraction limits |
| G201 | SQL string formatting | Must use parameterized queries |
| G204 | Subprocess from variable | Verify command sources are trusted |
| G301 | Directory permissions > 0750 | Use restrictive permissions |
| G302 | File permissions > 0600 | Use `0644` or `0600` |
| G304 | File path from variable | Validate no path traversal |
| G306 | WriteFile permissions | Use `0644` not `0666` |
| G401 | Weak crypto (MD5, SHA1) | Use SHA-256+ for security contexts |
| G501 | Blacklisted import (crypto/md5) | Use crypto/sha256 |

### Security Patterns
```go
// ✅ GOOD: Parameterized SQL
rows, err := db.QueryContext(ctx, "SELECT * FROM items WHERE id = ?", id)

// ❌ BAD: SQL injection vector
rows, err := db.QueryContext(ctx, "SELECT * FROM items WHERE id = '" + id + "'")

// ✅ GOOD: Safe file path
cleanPath := filepath.Clean(userPath)
if !strings.HasPrefix(cleanPath, allowedDir) {
    return ErrPathTraversal
}

// ❌ BAD: Path traversal vulnerability
f, err := os.Open(filepath.Join(baseDir, userInput)) // ../../../etc/passwd

// ✅ GOOD: Safe subprocess
cmd := exec.CommandContext(ctx, "git", "status") // hardcoded command

// ❌ BAD: Command injection
cmd := exec.CommandContext(ctx, "sh", "-c", userInput) // arbitrary execution
```

### Snyk Dependency Review
```bash
# Check for known vulnerabilities in dependencies
snyk test

# Monitor continuously
snyk monitor

# Fix automatically
snyk fix
```

**Review Points**:
- Check `go.mod` for outdated dependencies with known CVEs
- Verify no `replace` directives point to local paths in production
- Ensure indirect dependencies are not pulling vulnerable transitive deps

## Performance Review Checklist

### Memory Efficiency
```go
// ✅ GOOD: Pre-allocated slice
items := make([]Item, 0, expectedCount)

// ❌ BAD: Grow-by-doubling (multiple allocations)
var items []Item
for _, raw := range data {
    items = append(items, parse(raw))
}

// ✅ GOOD: strings.Builder for concatenation
var b strings.Builder
for _, s := range parts {
    b.WriteString(s)
}
result := b.String()

// ❌ BAD: string concatenation in loop (O(n²) allocations)
result := ""
for _, s := range parts {
    result += s
}
```

### Concurrency Efficiency
```go
// ✅ GOOD: sync.Pool for frequent allocations
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}

func process() {
    buf := bufPool.Get().(*bytes.Buffer)
    defer func() {
        buf.Reset()
        bufPool.Put(buf)
    }()
    // use buf
}

// ✅ GOOD: RWMutex for read-heavy workloads
m.mu.RLock() // multiple readers allowed
defer m.mu.RUnlock()

// ❌ BAD: Mutex for read-only operations (unnecessary serialization)
m.mu.Lock() // blocks all other access for a read
defer m.mu.Unlock()
```

## SonarQube Compliance Targets

| Metric | Target | How to Achieve |
|--------|--------|----------------|
| **Coverage** | ≥ 80% new code | Table-driven tests, mock interfaces |
| **Cognitive Complexity** | ≤ 15 per function | Extract helper functions, early returns |
| **Duplicated Lines** | ≤ 3% | Extract shared logic, parameterize |
| **Maintainability Rating** | A | Follow all above guidelines |
| **Reliability Rating** | A | Handle all errors, no panics |
| **Security Rating** | A | Pass gosec, no Snyk criticals |

### Reducing Cognitive Complexity
```go
// ❌ BAD: Cognitive complexity ~20
func process(items []Item) error {
    for _, item := range items {
        if item.IsValid() {
            if item.Type == "A" {
                if item.Priority > 5 {
                    // deep nesting...
                }
            } else if item.Type == "B" {
                // more nesting...
            }
        }
    }
    return nil
}

// ✅ GOOD: Cognitive complexity ~6
func process(items []Item) error {
    for _, item := range items {
        if err := processItem(item); err != nil {
            return fmt.Errorf("process: %w", err)
        }
    }
    return nil
}

func processItem(item Item) error {
    if !item.IsValid() {
        return nil // early return reduces nesting
    }
    switch item.Type {
    case "A":
        return processTypeA(item)
    case "B":
        return processTypeB(item)
    default:
        return fmt.Errorf("unknown type: %s", item.Type)
    }
}
```

## Review Output Format

```markdown
### File: `internal/[package]/[file].go`

| Line | Severity | Category | Issue | Suggestion |
|------|----------|----------|-------|-----------|
| 42 | Critical | Security | SQL string concatenation | Use parameterized query |
| 78 | Major | Concurrency | Unlocked map access | Add `mu.RLock()` |
| 105 | Minor | Style | Error not wrapped | Use `fmt.Errorf("ctx: %w", err)` |
| 130 | Info | Performance | Growing slice without pre-alloc | `make([]T, 0, n)` |
```
