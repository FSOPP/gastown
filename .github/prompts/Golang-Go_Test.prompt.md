---
description: "Go testing expertise prompt covering unit testing with testify, table-driven tests, integration testing with testcontainers, benchmark testing, race detection, and test organization patterns for Go systems."
---

# Golang Testing Expertise

## Scope
This prompt provides deep Go testing knowledge for comprehensive test coverage including unit, integration, benchmark, and fuzz tests with emphasis on testify, testcontainers-go, and Go's built-in testing infrastructure.

## Testing Stack

| Tool | Purpose | Import |
|------|---------|--------|
| `testing` | Go standard test framework | `"testing"` |
| `testify/assert` | Soft assertions (test continues) | `"github.com/stretchr/testify/assert"` |
| `testify/require` | Hard assertions (test stops) | `"github.com/stretchr/testify/require"` |
| `testcontainers-go` | Docker-based integration tests | `"github.com/testcontainers/testcontainers-go"` |
| `gotestsum` | CI test runner with formatting | CLI tool |
| `go test -race` | Race condition detection | Built-in |
| `go test -cover` | Code coverage analysis | Built-in |
| `go test -bench` | Benchmark execution | Built-in |
| `go test -fuzz` | Fuzz testing (Go 1.18+) | Built-in |

## Unit Test Patterns

### 1. Table-Driven Tests (Standard Pattern)
```go
func TestCalculate(t *testing.T) {
    tests := []struct {
        name    string
        input   Input
        want    Result
        wantErr error
    }{
        {
            name:  "valid input produces expected output",
            input: Input{Value: 42},
            want:  Result{Computed: 84},
        },
        {
            name:    "zero input returns validation error",
            input:   Input{Value: 0},
            wantErr: ErrInvalidInput,
        },
        {
            name:    "negative input returns range error",
            input:   Input{Value: -1},
            wantErr: ErrOutOfRange,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := Calculate(tt.input)
            if tt.wantErr != nil {
                require.ErrorIs(t, err, tt.wantErr)
                return
            }
            require.NoError(t, err)
            assert.Equal(t, tt.want, got)
        })
    }
}
```

### 2. Test with Setup/Teardown
```go
func setupTestManager(t *testing.T) *Manager {
    t.Helper()
    
    tmpDir := t.TempDir() // auto-cleaned
    cfg := Config{
        DataDir:  tmpDir,
        MaxItems: 100,
    }
    
    mgr, err := NewManager(cfg)
    require.NoError(t, err)
    
    t.Cleanup(func() {
        require.NoError(t, mgr.Close())
    })
    
    return mgr
}

func TestManager_Operation(t *testing.T) {
    mgr := setupTestManager(t)
    // test using mgr...
}
```

### 3. Parallel Tests
```go
func TestManager_ConcurrentAccess(t *testing.T) {
    mgr := setupTestManager(t)
    
    t.Run("parallel reads", func(t *testing.T) {
        for i := 0; i < 10; i++ {
            i := i
            t.Run(fmt.Sprintf("reader-%d", i), func(t *testing.T) {
                t.Parallel()
                result, err := mgr.Read(context.Background(), fmt.Sprintf("key-%d", i))
                require.NoError(t, err)
                assert.NotNil(t, result)
            })
        }
    })
}
```

### 4. Mock Interfaces
```go
// mockSender implements MessageSender for testing
type mockSender struct {
    sent    []Message
    sendErr error
}

func (m *mockSender) Send(ctx context.Context, msg Message) error {
    if m.sendErr != nil {
        return m.sendErr
    }
    m.sent = append(m.sent, msg)
    return nil
}

func TestHandler_SendsMessage(t *testing.T) {
    sender := &mockSender{}
    handler := NewHandler(sender)
    
    err := handler.Process(context.Background(), input)
    require.NoError(t, err)
    
    require.Len(t, sender.sent, 1)
    assert.Equal(t, expectedMsg, sender.sent[0])
}
```

### 5. Testing Error Paths
```go
func TestManager_HandleError(t *testing.T) {
    tests := []struct {
        name    string
        setupFn func(*mockDep)
        wantErr string
    }{
        {
            name: "database unavailable",
            setupFn: func(m *mockDep) {
                m.err = errors.New("connection refused")
            },
            wantErr: "store item: connection refused",
        },
        {
            name: "context cancelled",
            setupFn: func(m *mockDep) {
                m.err = context.Canceled
            },
            wantErr: "store item: context canceled",
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            dep := &mockDep{}
            tt.setupFn(dep)
            mgr := NewManager(dep)
            
            _, err := mgr.StoreItem(context.Background(), validInput)
            require.Error(t, err)
            assert.Contains(t, err.Error(), tt.wantErr)
        })
    }
}
```

## Integration Test Patterns

### 1. Environment Guard
```go
func TestFeature_Integration(t *testing.T) {
    testutil.RequireTownEnv(t) // Skips if no live town environment
    
    env := testutil.SetupTownEnv(t)
    defer env.Cleanup()
    
    // Test with real infrastructure
}
```

### 2. Testcontainers (Dolt)
```go
func TestDoltIntegration(t *testing.T) {
    if testing.Short() {
        t.Skip("skipping integration test in short mode")
    }
    
    ctx := context.Background()
    
    container, err := dolt.Run(ctx, "dolthub/dolt-sql-server:latest",
        dolt.WithDatabase("testdb"),
    )
    require.NoError(t, err)
    defer func() {
        require.NoError(t, container.Terminate(ctx))
    }()
    
    connStr, err := container.ConnectionString(ctx)
    require.NoError(t, err)
    
    db, err := sql.Open("mysql", connStr)
    require.NoError(t, err)
    defer db.Close()
    
    // Run tests against real Dolt
}
```

### 3. File System Integration
```go
func TestFileBasedState(t *testing.T) {
    dir := t.TempDir()
    
    // Write state
    state := State{Version: 1, Items: []Item{{ID: "a"}}}
    err := WriteState(filepath.Join(dir, "state.json"), state)
    require.NoError(t, err)
    
    // Read back
    loaded, err := LoadState(filepath.Join(dir, "state.json"))
    require.NoError(t, err)
    assert.Equal(t, state, loaded)
}
```

## Benchmark Patterns

### 1. Basic Benchmark
```go
func BenchmarkParse(b *testing.B) {
    input := generateLargeInput()
    
    b.ResetTimer()
    b.ReportAllocs()
    
    for i := 0; i < b.N; i++ {
        _, err := Parse(input)
        if err != nil {
            b.Fatal(err)
        }
    }
}
```

### 2. Parallel Benchmark
```go
func BenchmarkConcurrentRead(b *testing.B) {
    mgr := setupBenchManager(b)
    seed(mgr, 1000)
    
    b.ResetTimer()
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            _, _ = mgr.Read(context.Background(), randomKey())
        }
    })
}
```

### 3. Sub-Benchmarks (Size Variants)
```go
func BenchmarkProcess(b *testing.B) {
    sizes := []int{10, 100, 1000, 10000}
    
    for _, size := range sizes {
        b.Run(fmt.Sprintf("size-%d", size), func(b *testing.B) {
            input := generateInput(size)
            b.ResetTimer()
            for i := 0; i < b.N; i++ {
                Process(input)
            }
        })
    }
}
```

## Fuzz Testing
```go
func FuzzParseMessage(f *testing.F) {
    // Seed corpus
    f.Add([]byte(`{"type":"MERGE_READY","payload":{}}`))
    f.Add([]byte(`{"type":"invalid"}`))
    f.Add([]byte(`{}`))
    f.Add([]byte(``))
    
    f.Fuzz(func(t *testing.T, data []byte) {
        msg, err := ParseMessage(data)
        if err != nil {
            return // invalid input is expected
        }
        // Valid parse should produce consistent results
        reparsed, err := ParseMessage(msg.Marshal())
        require.NoError(t, err)
        assert.Equal(t, msg, reparsed)
    })
}
```

## Test Execution Commands

```bash
# Unit tests (fast)
go test -short ./internal/[package]/...

# Full test suite with race detection
go test -race -timeout=10m ./...

# CI-style with formatting
gotestsum --format testname -race -short -timeout=10m ./...

# Coverage report
go test -coverprofile=coverage.out ./internal/[package]/...
go tool cover -func=coverage.out           # summary
go tool cover -html=coverage.out           # HTML report

# Benchmarks
go test -bench=. -benchmem ./internal/[package]/...

# Fuzz testing (60 seconds)
go test -fuzz=FuzzParseMessage -fuzztime=60s ./internal/[package]/...

# Specific test
go test -run TestManager_Send -v ./internal/mail/...

# Integration tests only (requires town env)
go test -run Integration -timeout=5m ./internal/...
```

## Test Organization Best Practices

| Rule | Convention |
|------|-----------|
| File placement | `*_test.go` same directory as source |
| Test naming | `Test[Type]_[Method]_[Scenario]` |
| Helper naming | `setup*`, `new*ForTest`, `mock*` |
| Test helper | Always call `t.Helper()` |
| Cleanup | Use `t.Cleanup()` or `defer` |
| Temp files | Use `t.TempDir()` (auto-cleaned) |
| Assertions | `require` for preconditions, `assert` for checks |
| Parallel | `t.Parallel()` only when no shared mutable state |
| Skip | `t.Skip("reason")` with explanation |
| Integration guard | `testutil.RequireTownEnv(t)` or `testing.Short()` |
