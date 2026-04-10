---
description: "Go architecture expertise prompt covering design patterns, package structure, interface design, concurrency patterns, and system decomposition for Go-based distributed systems."
---

# Golang Architecture Expertise

## Scope
This prompt provides deep Go architecture knowledge for designing and analyzing Go-based distributed systems, with emphasis on patterns found in CLI tools, multi-agent orchestration, and daemon-based architectures.

## Go Package Design Principles

### 1. Package Organization
```
internal/          # Unexported to external consumers
├── [domain]/      # One package per bounded context
│   ├── manager.go # Central coordinator type
│   ├── types.go   # Exported types, interfaces, errors
│   ├── [impl].go  # Implementation files
│   └── *_test.go  # Colocated tests
```

**Rules**:
- Package names: singular, lowercase, no underscores (`mail`, not `mails` or `mail_system`)
- One exported Manager/Service type per package maximum
- Internal types unexported unless needed by other packages
- Avoid `util` / `common` / `helpers` — distribute to consuming packages

### 2. Interface Design

```go
// Define interfaces at the CONSUMER, not the provider
// Small interfaces (1-3 methods) — compose for larger contracts

// Good: focused interface at consumer
type MessageSender interface {
    Send(ctx context.Context, msg Message) error
}

// Good: composed interface when needed
type MessageHandler interface {
    MessageSender
    MessageReceiver
}

// Bad: god interface — splits poorly, hard to mock
type MessageSystem interface {
    Send(ctx context.Context, msg Message) error
    Receive(ctx context.Context) (Message, error) 
    List(ctx context.Context, filter Filter) ([]Message, error)
    Delete(ctx context.Context, id string) error
    Archive(ctx context.Context, id string) error
    // ... 10 more methods
}
```

### 3. Manager Pattern
```go
// Manager is the coordinator for the [subsystem].
// It is safe for concurrent use.
type Manager struct {
    mu     sync.RWMutex  // protects [state description]
    cfg    Config
    deps   Dependencies
    state  *StateManager[State]
    done   chan struct{}
}

func NewManager(cfg Config, deps Dependencies) (*Manager, error) {
    if err := cfg.Validate(); err != nil {
        return nil, fmt.Errorf("new manager: %w", err)
    }
    m := &Manager{
        cfg:  cfg,
        deps: deps,
        done: make(chan struct{}),
    }
    return m, nil
}

func (m *Manager) Close() error {
    close(m.done)
    // cleanup resources
    return nil
}
```

### 4. Generic State Pattern
```go
// StateManager[T] provides atomic load/store of typed state
// persisted to the file system.
type StateManager[T any] struct {
    mu   sync.RWMutex
    path string
    data T
}

func (sm *StateManager[T]) Load() (T, error) { ... }
func (sm *StateManager[T]) Store(data T) error { ... }
func (sm *StateManager[T]) Update(fn func(*T)) error { ... }
```

## Go Concurrency Patterns

### 1. Worker Pool with Context
```go
func (m *Manager) processQueue(ctx context.Context) error {
    g, ctx := errgroup.WithContext(ctx)
    sem := make(chan struct{}, m.cfg.MaxWorkers)
    
    for item := range m.queue {
        item := item // capture
        sem <- struct{}{}
        g.Go(func() error {
            defer func() { <-sem }()
            return m.processItem(ctx, item)
        })
    }
    return g.Wait()
}
```

### 2. Supervision / Patrol Loop
```go
func (m *Manager) patrol(ctx context.Context) {
    ticker := time.NewTicker(m.cfg.PatrolInterval)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            if err := m.checkHealth(ctx); err != nil {
                m.handleHealthFailure(ctx, err)
            }
        }
    }
}
```

### 3. Actor Message Loop
```go
func (m *Manager) run(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            return
        case msg := <-m.inbox:
            if err := m.handle(ctx, msg); err != nil {
                m.log.Error("handle failed", "err", err, "type", msg.Type)
            }
        }
    }
}
```

### 4. Graceful Shutdown
```go
func (m *Manager) Shutdown(ctx context.Context) error {
    // Signal shutdown
    close(m.done)
    
    // Wait for in-flight operations or timeout
    select {
    case <-m.drained:
        return nil
    case <-ctx.Done():
        return fmt.Errorf("shutdown: %w", ctx.Err())
    }
}
```

## Design Patterns for Distributed Go Systems

### Handler Registry Pattern
```go
type Handler interface {
    Handle(ctx context.Context, msg Message) error
}

type Registry struct {
    mu       sync.RWMutex
    handlers map[MessageType]Handler
}

func (r *Registry) Register(msgType MessageType, h Handler) {
    r.mu.Lock()
    defer r.mu.Unlock()
    r.handlers[msgType] = h
}

func (r *Registry) Dispatch(ctx context.Context, msg Message) error {
    r.mu.RLock()
    h, ok := r.handlers[msg.Type]
    r.mu.RUnlock()
    if !ok {
        return fmt.Errorf("dispatch: unknown message type %s", msg.Type)
    }
    return h.Handle(ctx, msg)
}
```

### Event Sourcing Pattern
```go
type Event struct {
    ID        string    `json:"id"`
    Type      string    `json:"type"`
    Timestamp time.Time `json:"ts"`
    Payload   any       `json:"payload"`
}

type EventLog struct {
    mu   sync.Mutex
    path string
}

func (el *EventLog) Append(event Event) error {
    el.mu.Lock()
    defer el.mu.Unlock()
    
    data, err := json.Marshal(event)
    if err != nil {
        return fmt.Errorf("event log append: %w", err)
    }
    
    f, err := os.OpenFile(el.path, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
    if err != nil {
        return fmt.Errorf("event log open: %w", err)
    }
    defer f.Close()
    
    _, err = f.Write(append(data, '\n'))
    return err
}
```

### Command Pattern (Cobra)
```go
func newFeatureCmd() *cobra.Command {
    var opts featureOptions
    cmd := &cobra.Command{
        Use:   "feature [name]",
        Short: "Manage features",
        RunE: func(cmd *cobra.Command, args []string) error {
            ctx := cmd.Context()
            cfg, err := config.Load()
            if err != nil {
                return err
            }
            mgr, err := feature.NewManager(cfg, opts)
            if err != nil {
                return err
            }
            defer mgr.Close()
            return mgr.Execute(ctx, args)
        },
    }
    cmd.Flags().StringVar(&opts.filter, "filter", "", "filter expression")
    return cmd
}
```

## Error Handling Patterns

```go
// Sentinel errors for programmatic checking
var (
    ErrNotFound     = errors.New("not found")
    ErrConflict     = errors.New("conflict")
    ErrUnauthorized = errors.New("unauthorized")
)

// Wrapping with context — ALWAYS include operation context
func (m *Manager) getItem(ctx context.Context, id string) (*Item, error) {
    item, err := m.store.Get(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("get item %s: %w", id, err)
    }
    return item, nil
}

// Checking wrapped errors
if errors.Is(err, ErrNotFound) {
    // handle not found
}

var pathErr *os.PathError
if errors.As(err, &pathErr) {
    // handle path-specific error
}
```

## PlantUML Patterns for Go Architecture

### C4 Component Template
```plantuml
@startuml C4_Component
!include <C4/C4_Component>

Container_Boundary(gt, "gt CLI") {
    Component(cmd, "cmd/", "Cobra", "CLI command routing")
    Component(mgr, "Manager", "Go", "Domain coordinator")
    Component(state, "StateManager[T]", "Go Generic", "Typed persistent state")
    Component(proto, "Protocol", "Go", "Handler registry + dispatch")
}

Rel(cmd, mgr, "Creates & invokes")
Rel(mgr, state, "Load/Store state")
Rel(mgr, proto, "Dispatch messages")
@enduml
```

## When to Apply Each Pattern

| Situation | Pattern | Package Example |
|-----------|---------|----------------|
| New subsystem needed | Manager + types + tests | `internal/newpkg/` |
| Cross-package communication | Interface at consumer | Consumer defines interface |
| Persistent state needed | `StateManager[T]` | `agent/state.go` |
| Multiple message types | Handler Registry | `protocol/handlers.go` |
| Background daemon | Patrol loop + graceful shutdown | `deacon/`, `witness/` |
| CLI command | Cobra command factory | `cmd/[name].go` |
| Event audit trail | Event Sourcing (JSONL) | `events/events.go` |
| Batch work processing | Worker pool + context | `refinery/`, `scheduler/` |
