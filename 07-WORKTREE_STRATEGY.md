# Worktree Strategy

*Part of the Peeps Agentic Development System*  
*Copyright © 2025 Peeps Labs, Inc. • Licensed under MIT*

## Overview

Git worktrees provide complete isolation for development work, ensuring the main branch remains untouched until changes are explicitly approved. This strategy eliminates merge conflicts, simplifies rollback, and enables true parallel development.

## Worktree Architecture

```
project-root/
├── .git/                    # Shared repository
├── src/                     # Main branch code
├── package.json            # Main branch config
├── README.md               # Main branch docs
└── worktrees/              # Isolated development
    ├── myapp-123/          # Solo agent task
    ├── myapp-456-backend/  # Multi-agent backend
    ├── myapp-456-frontend/ # Multi-agent frontend
    └── myapp-456-testing/  # Multi-agent testing
```

## Key Benefits

1. **Complete Isolation**: Each worktree is a separate working directory
2. **Zero Main Risk**: Main branch never modified during development
3. **Easy Rollback**: Delete worktree to abandon changes
4. **Parallel Work**: Multiple worktrees can exist simultaneously
5. **Clean History**: Squash commits before merging to main

## Worktree Lifecycle

```
Create → Develop → Test → Review → Merge → Cleanup
   │        │        │       │        │        │
   ▼        ▼        ▼       ▼        ▼        ▼
Branch   Commits  Validate  PR    Approve  Remove
```

### Creation
```bash
# Create worktree for issue
git worktree add worktrees/myapp-123 -b feature/myapp-123

# For multi-agent
git worktree add worktrees/myapp-123-backend -b feature/myapp-123-backend
git worktree add worktrees/myapp-123-frontend -b feature/myapp-123-frontend
```

### Development
Each worktree operates independently:
- Own working directory
- Own branch
- Own staged changes
- Shared repository history

### Cleanup
```bash
# After merge
git worktree remove worktrees/myapp-123
git branch -d feature/myapp-123

# Prune stale worktrees
git worktree prune
```

## Naming Conventions

```
worktrees/{project}-{issue}[-{agent}]

Examples:
worktrees/peeps-123           # Solo agent
worktrees/peeps-456-backend   # Backend agent
worktrees/peeps-789-feature   # Feature branch
```

## Safety Mechanisms

### Branch Protection
```javascript
// Never allow direct main branch modification
if (currentBranch === 'main') {
  throw new Error('Cannot modify main branch directly');
}
```

### Worktree Validation
```bash
#!/bin/bash
# Ensure worktree before operations
if [[ ! $(pwd) =~ worktrees/ ]]; then
  echo "Error: Must be in worktree for development"
  exit 1
fi
```

### Integration Gate
```javascript
// Require approval before merge
async function mergeToMain(worktree) {
  const approved = await getUserApproval();
  if (!approved) {
    throw new Error('User approval required for merge');
  }
  
  await createPullRequest(worktree);
  // User merges via GitHub UI
}
```

## Multi-Agent Worktree Coordination

### Synchronization Strategy
```bash
# Sync all agent worktrees with base
for worktree in worktrees/myapp-123-*; do
  cd "$worktree"
  git fetch origin
  git rebase origin/feature/myapp-123-base
done
```

### Integration Worktree
```
worktrees/
├── myapp-123-backend/     # Backend development
├── myapp-123-frontend/    # Frontend development
├── myapp-123-testing/     # Test development
└── myapp-123-integration/ # Combined integration
```

## Best Practices

### DO's
- ✅ Always develop in worktrees
- ✅ Use descriptive worktree names
- ✅ Clean up after merging
- ✅ Regular pruning of stale worktrees
- ✅ One worktree per task/agent

### DON'Ts
- ❌ Never modify main directly
- ❌ Don't share worktrees between tasks
- ❌ Avoid long-lived worktrees
- ❌ Don't skip cleanup
- ❌ Never force push from worktrees

---

*Next: [MCP Server Stack](./08-MCP_SERVER_STACK.md) - Learn about tool selection*