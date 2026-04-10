# Gas Town — Task Completion Checklist

When completing a coding task in the gastown repo, always:

## 1. Code Quality
```bash
gofmt -w <changed_files>    # Format changed files
go vet ./...                 # Run static analysis
```

## 2. Tests
```bash
go test ./...                # Run all unit tests (must pass)
go test ./internal/<pkg>/... # Run tests for specific package
```

## 3. Build Verification
```bash
make build                   # Ensure it compiles cleanly
```

## 4. Design Check (ZFC)
Before submitting:
- [ ] Does new Go code add **transport** or **cognition**?
- If cognition → refactor into molecule formula/template, not Go
- No hardcoded thresholds, timing assumptions, or heuristics

## 5. Integration Tests (if applicable)
```bash
# Only if touching Dolt, workspace, or external system code:
make test-e2e-container
```

## 6. Commit
```bash
git add <files>
git commit -m "Present tense description (under 72 chars)"
# Reference issue: "Fix timeout bug (gt-xxxxx)"
```

## 7. Install (if updating the binary)
```bash
make safe-install            # Atomic replace, no daemon restart
# OR
make install                 # Full install + daemon restart
```

## Notes
- Always `gofmt` — no PR should have unformatted code
- Tests must pass before commit
- Build must succeed before install
- Integration tests require Docker (Dolt container)
- Use `SKIP_UPDATE_CHECK=1 make install` only when on a branch without upstream
