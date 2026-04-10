# Gas Town — Key Commands & Workflows

## Agent Coordination (gt CLI)
```bash
gt nudge <target> "message"          # Real-time message to agent session
gt mail inbox                        # List mail messages
gt mail read <id>                    # Read specific message
gt mail send <target> -s "Subject" -m "Body"
gt mail send <target> -s "Subject" --stdin <<'BODY'
...
BODY

gt prime                             # Load full role context (after restart)
gt hook                              # Check assigned work
```

## Work Management
```bash
gt convoy create "Name" <bead-id...> # Create convoy
gt convoy status <convoy-id>         # Check convoy progress
gt convoy list                       # List active convoys

gt sling <bead-id> <target>          # Assign bead to agent
bd ready                             # Show unblocked issues
bd list --status=open                # All open issues
bd show <id>                         # Full issue details
bd create --title="..." --type=task  # Create issue
bd update <id> --status=in_progress  # Update status
bd close <id>                        # Close issue
bd sync                              # Sync with git

bv --robot-triage                    # Ranked issue picks (read-only)
bv --robot-next                      # Single top pick + claim command
bv --robot-plan                      # Parallel execution tracks
```

## Rig Management
```bash
gt rig list                          # List all rigs
gt rig status                        # Current rig status
gt rig add <path>                    # Add new rig
```

## Agent Lifecycle
```bash
gt polecat list                      # List polecats
gt polecat spawn <name>              # Spawn new polecat
gt crew list                         # List crew members
gt witness status                    # Witness health status
gt refinery status                   # Merge queue status
```

## Daemon
```bash
gt daemon start                      # Start background daemon
gt daemon stop                       # Stop daemon
gt daemon status                     # Check daemon
```

## Health & Monitoring
```bash
gt status                            # Overall system status
gt vitals                            # Agent vitals
gt doctor                            # Run diagnostics
gt stale --json                      # Check if gt binary is stale
```

## Session Close Protocol (from AGENTS.md)
```bash
git status                           # Check changes
git add <files>                      # Stage code
bd sync                              # Commit beads changes
git commit -m "..."                  # Commit code
bd sync                              # Commit any new beads changes
git push                             # Push to remote
```

## Beads Issue ID Format
`<prefix>-<5char>` e.g., `gt-abc12`, `hq-x7k2m`
Prefix = origin rig or namespace.
