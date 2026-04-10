# Gas Town — Build, Test & Dev Commands

## Build
```bash
make build          # Build gt, gt-proxy-server, gt-proxy-client
make desktop-build  # Build gt-desktop (optional)
make clean          # Remove built binary
```

## Install
```bash
make install        # Build + install to ~/.local/bin/gt + restart daemon
make safe-install   # Build + atomic install WITHOUT restarting daemon
                    # Use for automated rebuilds (rebuild-gt plugin)
```
Binary location: `~/.local/bin/gt`

## Test
```bash
go test ./...                       # Full unit test suite
go test ./internal/wisp/...         # Specific package
go test ./cmd/gt/...                # Cmd package tests

make test-e2e-container             # E2E tests in Docker (only supported way)
```

### Integration Test Guards (internal/testutil)
- `testutil.RequireDoltContainer(t)` — needs running Dolt SQL server
- `testutil.StartIsolatedDoltContainer(t)` — per-test isolated Dolt container
- `testutil.RequireTownEnv(t)` — needs live Gas Town workspace
- Integration tests tagged: `//go:build integration`

## Linting / Formatting
```bash
gofmt -w .         # Format (standard Go)
go vet ./...       # Static analysis
```

## Running the Binary
```bash
gt                 # Show help
gt version         # Show version info
gt daemon start    # Start background daemon
gt daemon stop     # Stop daemon
gt daemon status   # Check daemon status
```

## Key Env Vars
- `GT_COMMAND` — overrides CLI command name
- `GT_TOWN_ROOT` — overrides town root detection
- `SKIP_UPDATE_CHECK=1` — skip git upstream check during make install
- `SKIP_FORWARD_CHECK=1` — skip forward-only check (dangerous)

## Version / Build Info
Injected via ldflags:
- `internal/cmd.Version`
- `internal/cmd.Commit`
- `internal/cmd.BuildTime`
- `internal/cmd.BuiltProperly`

## Plugin Development
Plugins live in `plugins/<name>/`:
- `plugin.md` — TOML frontmatter + markdown instructions for AI agent
- `run.sh` — Optional shell script for direct execution
- Deploy: `gt plugin sync --source ./plugins`

## Commit / PR Workflow
- Direct-to-main for trusted contributors
- External: feature branch → PR
- Branch naming: `fix/*`, `feat/*`, `refactor/*`, `docs/*`
- **Never PR from fork's main branch**
- Commit messages: present tense, first line < 72 chars
