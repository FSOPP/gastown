# Gas Town — Codebase Structure

## Repository Layout
```
gastown/
├── cmd/
│   ├── gt/                    # Main binary entry (thin main.go)
│   ├── gt-proxy-client/       # Proxy client entry
│   └── gt-proxy-server/       # Proxy server entry
├── internal/
│   ├── cmd/                   # ALL command implementations (huge — 300+ files)
│   ├── config/                # Config types (types.go, loader.go, agents.go, roles.go...)
│   ├── workspace/             # Town/workspace detection (find.go)
│   ├── rig/                   # Rig management (config.go, manager.go, types.go)
│   ├── hooks/                 # Hook system (config.go, installer.go, merge.go)
│   ├── agent/                 # Agent types/management
│   ├── polecat/               # Polecat worker logic
│   ├── session/               # Session management
│   ├── daemon/                # Background daemon
│   ├── deacon/                # Deacon supervisor
│   ├── witness/               # Witness per-rig monitor
│   ├── refinery/              # Merge queue processor
│   ├── crew/                  # Crew member management
│   ├── mail/                  # Mailbox system
│   ├── nudge/                 # Real-time messaging
│   ├── convoy/                # Convoy work tracking
│   ├── formula/               # Formula/molecule templates
│   ├── wisp/                  # Ephemeral bead logic
│   ├── beads/                 # Beads integration
│   ├── mq/                    # Merge queue
│   ├── mayor/                 # Mayor coordinator
│   ├── tmux/                  # Tmux session management
│   ├── git/                   # Git operations
│   ├── github/                # GitHub integration
│   ├── telemetry/             # OpenTelemetry integration
│   ├── health/                # Health monitoring
│   ├── doctor/                # Diagnostic commands
│   ├── dog/                   # Dog (deacon helper) logic
│   ├── scheduler/             # Work scheduler/dispatcher
│   ├── protocol/              # Internal protocol types
│   ├── proxy/                 # Proxy server/client
│   ├── tui/                   # Terminal UI components
│   ├── ui/                    # UI utilities
│   ├── style/                 # Styling/theming
│   ├── util/                  # Shared utilities
│   ├── testutil/              # Test helpers
│   └── ...                    # Many more packages
├── plugins/                   # Built-in plugins (plugin.md + run.sh)
│   ├── rebuild-gt/            # Auto-rebuild gt binary
│   ├── github-sheriff/        # GitHub PR/issue monitoring
│   ├── quality-review/        # Code quality checks
│   ├── stuck-agent-dog/       # Detect stuck agents
│   ├── git-hygiene/           # Git housekeeping
│   ├── dolt-snapshots/        # Dolt DB snapshots
│   └── ...
├── docs/                      # Documentation
│   ├── concepts/              # Core concept docs
│   ├── design/                # Architecture design docs
│   ├── guides/                # How-to guides
│   └── glossary.md
├── templates/                 # Agent role templates
│   ├── polecat-CLAUDE.md
│   ├── witness-CLAUDE.md
│   └── agents/
├── scripts/                   # Utility scripts
└── gt-model-eval/             # Model evaluation suite (Node.js)
```

## Key Packages Detail

### internal/cmd (Command layer)
One file per `gt` subcommand. This is the largest package. Notable files:
- `root.go` — root cobra + persistentPreRunE
- `daemon.go`, `deacon.go`, `witness.go`, `refinery.go` — infrastructure roles
- `polecat.go`, `crew.go` — worker management
- `convoy.go`, `sling.go` — work distribution
- `mail.go`, `nudge.go` — messaging
- `molecule.go`, `formula.go` — workflow management
- `hooks.go` — hook system management
- `rig.go` — rig management

### internal/config
Config types and serialization:
- `types.go` — TownConfig, MayorConfig, RigConfig, etc.
- `agents.go` — Agent configuration types
- `roles.go` — Role definitions
- `loader.go` — Config file loading
- `env.go` — Environment variable handling

### internal/workspace
- `find.go` — Town root detection (walks up dir tree looking for `mayor/town.json`)

## External Dependencies (key)
- `github.com/spf13/cobra` — CLI framework
- `github.com/steveyegge/beads` — Issue/work tracking system
- `github.com/charmbracelet/*` — TUI stack (bubbletea, bubbles, lipgloss)
- `github.com/BurntSushi/toml` — TOML parsing (formulas, plugins)
- `github.com/go-sql-driver/mysql` — Dolt SQL
- `github.com/testcontainers/testcontainers-go` — Docker test containers
- `go.opentelemetry.io/otel` — Observability/telemetry
- `gopkg.in/yaml.v3` — YAML config parsing
- `github.com/fsnotify/fsnotify` — File watching
- `github.com/go-rod/rod` — Browser automation
