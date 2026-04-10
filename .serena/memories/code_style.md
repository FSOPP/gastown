# Gas Town — Code Style & Conventions

## Language & Tooling
- **Language**: Go 1.25.8
- **Module**: `github.com/steveyegge/gastown`
- **Formatter**: `gofmt`
- **Linter**: `go vet`
- **CLI framework**: `github.com/spf13/cobra`
- **TUI**: Charmbracelet (bubbletea, bubbles, lipgloss, glamour)
- **Config format**: JSON (types.go) and TOML (plugins, formulas)
- **Test framework**: `github.com/stretchr/testify`

## Package Conventions
- All packages under `internal/` — public API is minimal
- Package comment on first file: `// Package <name> provides ...`
- No `config.go` — configuration types live in `types.go`
- Test files alongside source: `foo.go` → `foo_test.go`
- Integration tests in separate files: `foo_integration_test.go`
- Test helpers in `internal/testutil/`

## Naming
- Standard Go conventions (CamelCase for exported, camelCase for unexported)
- Config struct fields use JSON tags with snake_case: `json:"field_name,omitempty"`
- Error variables: `var ErrNotFound = errors.New("...")`
- Constants grouped with `const ( ... )`

## Error Handling
- Use `fmt.Errorf("context: %w", err)` for wrapping
- Return errors up; handle at command layer
- No panic except for truly unrecoverable developer errors

## Code Organization — internal/cmd
The main command implementations live in `internal/cmd/`, not `cmd/gt/`.
`cmd/gt/main.go` is a thin wrapper. Each subcommand has its own file:
- `root.go` — root cobra command + `persistentPreRunE`
- `<command>.go` — individual command implementation
- `<command>_test.go` — unit tests
- `<command>_integration_test.go` — integration tests with `//go:build integration`

## Design Constraint: ZFC (Zero Framework Cognition)
**Go = transport only.** Never add:
- Hardcoded thresholds (e.g., `if age > 5*time.Minute`)
- Heuristics for agent behavior detection
- Formulas/subcommands that embody reasoning

If it's cognition → it goes in a molecule formula (TOML/markdown), not Go code.

## Config / JSON Patterns
```go
// TownConfig represents the main town identity.
type TownConfig struct {
    Type    string    `json:"type"`             // "town"
    Version int       `json:"version"`          // schema version
    Name    string    `json:"name"`
    Owner   string    `json:"owner,omitempty"`
}
```

## Workspace Detection
- Town root: directory containing `mayor/town.json`
- Fallback: directory containing `mayor/` directory
- Always walks upward; returns outermost workspace
- `workspace.Find(startDir)` → `(string, error)`
- `workspace.ErrNotFound` for missing workspace

## Plugin Format (plugins/)
```toml
+++
name = "plugin-name"
description = "What this plugin does"
version = 2

[gate]
type = "cooldown"
duration = "1h"

[tracking]
labels = ["plugin:name", "rig:name", "category:maintenance"]
digest = true

[execution]
timeout = "5m"
notify_on_failure = true
severity = "medium"
+++
```
Plugin logic described in markdown; `run.sh` for direct shell execution.
