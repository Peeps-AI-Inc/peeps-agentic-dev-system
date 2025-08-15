# Command Framework

*Part of the Peeps Agentic Development System*  
*Copyright © 2025 Peeps Labs, Inc. • Licensed under MIT*

## Overview

The command framework provides an intuitive interface for controlling the agentic development system. Through simple slash commands, developers can trigger complex workflows, manage resources, and monitor system status without needing to understand the underlying complexity.

## Core Commands

### /build - Intelligent Task Router

The flagship command that embodies the system's intelligence.

```
/build [task description or Linear issue ID]
```

**What it does:**
1. Analyzes task complexity and scope
2. Determines optimal execution strategy
3. Spawns appropriate agents
4. Manages the complete development lifecycle
5. Reports progress to Linear

**Examples:**
```bash
# Natural language task
/build "Add user authentication with OAuth"

# Linear issue reference
/build PEE-123

# Complex multi-component task
/build "Refactor payment system to use Stripe, add webhooks, and update dashboard"
```

**Decision Tree:**
```
/build command received
        │
        ▼
    Parse Input
        │
    ┌───┴───┐
    │ Issue │ Natural
    │  ID?  │ Language?
    └───┬───┘
        │
    Fetch Context
        │
    Analyze Complexity
        │
    ┌───┴───────┐
    │ Simple?   │ Complex?
    └───┬───────┘
        │
    ┌───▼───┐   ┌────▼────┐
    │ Solo  │   │  Multi  │
    │ Agent │   │ Agents  │
    └───────┘   └─────────┘
```

### /execute-solo - Force Single Agent

Override the system's decision and force single-agent execution.

```
/execute-solo [task]
```

**When to use:**
- You know the task is simple
- Want to minimize resource usage
- Debugging a specific component
- Learning/training purposes

**Example:**
```bash
/execute-solo "Fix typo in README"
/execute-solo "Add logging to auth function"
```

### /execute-multi - Force Multi-Agent

Override the system's decision and force multi-agent execution.

```
/execute-multi [task]
```

**When to use:**
- Complex architectural changes
- Performance-critical implementations
- Parallel development needed
- Multiple components affected

**Example:**
```bash
/execute-multi "Implement real-time chat system"
/execute-multi "Migrate database from MySQL to PostgreSQL"
```

### /peeps-status - System Monitoring

Comprehensive system status and health checks.

```
/peeps-status [scope]
```

**Scopes:**
- `all` - Complete system status (default)
- `worktrees` - Git worktree status
- `agents` - Agent allocation and status
- `resources` - Port and memory usage
- `linear` - Linear integration status
- `tdd` - TDD metrics and coverage

**Output Example:**
```
=== PEEPS SYSTEM STATUS ===

WORKTREES (3 active):
✓ worktrees/myapp-123-backend (2 hours old)
✓ worktrees/myapp-124 (30 minutes old)
✓ worktrees/myapp-125-frontend (5 minutes old)

AGENTS:
• Solo Agent: Idle
• Backend Agent: Working on PEE-123
• Frontend Agent: Working on PEE-125
• Quality Agent: Idle
• Ops Agent: Idle

RESOURCES:
• Ports: 3/50 allocated (3001, 3011, 3021)
• Memory: 245 MB / 16 GB
• CPU: 2.3%

LINEAR:
• Connected: Yes
• Active Issues: 3
• In Progress: PEE-123, PEE-125
• Pending Review: PEE-122

TDD METRICS:
• Coverage: 87%
• Red Phase: 0
• Green Phase: 2
• Refactor Phase: 1
• Complete: 15 today
```

### /worktree-manager - Worktree Lifecycle

Manage Git worktrees for safe development.

```
/worktree-manager [action] [options]
```

**Actions:**
- `list` - Show all worktrees
- `create [branch]` - Create new worktree
- `remove [branch]` - Remove worktree
- `cleanup` - Remove merged worktrees
- `status` - Detailed worktree status

**Examples:**
```bash
/worktree-manager list
/worktree-manager create feature-auth
/worktree-manager cleanup
/worktree-manager remove myapp-123
```

### /pause - Pause Operations

Safely pause all agent operations.

```
/pause [reason]
```

**What happens:**
- All agents complete current operation
- No new operations start
- State is preserved
- Resources remain allocated
- Can resume with `/resume`

### /modify - Modify Execution

Change execution strategy mid-task.

```
/modify [changes]
```

**Supported modifications:**
- Switch from solo to multi-agent
- Add additional agents
- Change TDD approach
- Adjust resource limits

**Example:**
```bash
# Initially running solo, need more help
/modify add-frontend-agent

# Need security review
/modify add-security-validation
```

### /emergency-stop - Emergency Shutdown

Immediate halt of all operations with cleanup.

```
/emergency-stop [preserve-work?]
```

**What happens:**
1. All agents stop immediately
2. Current work is saved (if preserve-work=true)
3. Ports are released
4. Worktrees are preserved
5. Linear updated with status

## Helper Scripts Architecture

### Command Scripts (.claude/commands/)

#### build-issue-context.sh
Assembles comprehensive context for Linear issues:
```bash
#!/bin/bash
# Fetches parent issue, siblings, and relationships
# Analyzes for duplicate work
# Returns structured JSON context
```

#### get-project-name.sh
Extracts project name for worktree naming:
```bash
#!/bin/bash
# Sources from package.json, go.mod, or directory
# Ensures consistent naming across system
```

#### get-system-performance.sh
Real-time system metrics:
```bash
#!/bin/bash
# CPU, memory, disk usage
# Port allocation status
# Process health checks
```

#### dupcheck-core.sh
Intelligent duplicate detection:
```bash
#!/bin/bash
# Analyzes issue description
# Compares with completed siblings
# Calculates overlap percentage
# Recommends action
```

### Utility Scripts (.claude/utils/)

#### linear-helpers.sh
Linear API interaction utilities:
```bash
# Functions:
# - parse_issue_id() - Extract ID from various formats
# - auto_detect_issue() - Get issue from branch name
# - fetch_issue_details() - Get full issue data
# - find_sibling_issues() - Find related issues
# - get_completed_siblings() - Find potential duplicates
```

## Command Parsing and Routing

### Input Processing Pipeline

```
User Input
    │
    ▼
Command Parser
    │
    ├── Extract Command (/build, /status, etc.)
    ├── Parse Arguments
    └── Validate Syntax
    │
    ▼
Context Enrichment
    │
    ├── Git Status
    ├── Linear State
    ├── Codebase Scan
    └── Resource Check
    │
    ▼
Command Router
    │
    ├── Route to Handler
    └── Execute Command
```

### Command Registration

Commands are registered in CLAUDE.md:
```markdown
## Available Commands
- `/build [task]` - Intelligent execution
- `/execute-solo [task]` - Force solo
- `/execute-multi [task]` - Force multi
```

### Custom Command Creation

To add custom commands:

1. **Define in CLAUDE.md:**
```markdown
- `/custom-analyze [target]` - Deep code analysis
```

2. **Create handler script:**
```bash
# .claude/commands/custom-analyze.sh
#!/bin/bash
TARGET="$1"
# Implementation
```

3. **Register handler logic:**
```javascript
// In command router
case '/custom-analyze':
  return handleCustomAnalyze(args);
```

## Command Context Building

### Context Layers

Every command execution builds context from multiple layers:

```
┌─────────────────────────────────┐
│         User Context            │
│   (command, arguments, intent)  │
└─────────────────────────────────┘
┌─────────────────────────────────┐
│        Project Context          │
│  (codebase, dependencies, config)│
└─────────────────────────────────┘
┌─────────────────────────────────┐
│         Task Context            │
│   (Linear issue, relationships)  │
└─────────────────────────────────┘
┌─────────────────────────────────┐
│        System Context           │
│  (resources, agents, worktrees) │
└─────────────────────────────────┘
```

### Context Assembly Process

```javascript
async function buildCommandContext(command, args) {
  const context = {
    user: parseUserIntent(command, args),
    project: await scanCodebase(),
    task: await fetchLinearContext(args),
    system: await getSystemStatus(),
    history: await getRecentCommands()
  };
  
  return enrichContext(context);
}
```

## Command Execution Strategies

### Synchronous Execution
For immediate, simple commands:
```
Command → Execute → Return Result
```

Examples: `/status`, `/worktree-manager list`

### Asynchronous Execution
For long-running tasks:
```
Command → Queue → Execute → Update Linear → Notify
```

Examples: `/build`, `/execute-multi`

### Parallel Execution
For multi-agent coordination:
```
Command → Distribute → Parallel Execute → Merge → Complete
```

Examples: Multi-agent builds, complex refactoring

## Error Handling

### Error Categories

1. **Input Errors**
   - Invalid command syntax
   - Missing required arguments
   - Unknown commands

2. **Context Errors**
   - Linear connection failed
   - Git repository issues
   - Missing configuration

3. **Execution Errors**
   - Agent failures
   - Resource conflicts
   - Test failures

### Error Recovery Strategies

```javascript
async function handleCommandError(error, command, context) {
  switch(error.category) {
    case 'INPUT':
      return suggestCorrection(error, command);
    
    case 'CONTEXT':
      return attemptContextRecovery(error, context);
    
    case 'EXECUTION':
      return rollbackAndRetry(error, command, context);
    
    default:
      return escalateToUser(error);
  }
}
```

## Command Logging and Audit

### Logging Structure

All commands are logged for audit and learning:

```json
{
  "timestamp": "2025-01-15T10:30:00Z",
  "command": "/build",
  "args": "PEE-123",
  "user": "developer@example.com",
  "context": {
    "worktree": "myapp-123",
    "agents": ["solo"],
    "linearIssue": "PEE-123"
  },
  "execution": {
    "strategy": "solo",
    "duration": 340000,
    "status": "success"
  },
  "metrics": {
    "filesChanged": 12,
    "testsAdded": 8,
    "coverage": 89
  }
}
```

### Audit Trail

Maintain complete audit trail in Linear:
- Command initiated: Comment on issue
- Strategy selected: Label update
- Progress updates: Status changes
- Completion: Final comment with metrics

## Performance Optimization

### Command Caching

Cache frequently used context:
```javascript
const contextCache = new Map();

async function getCachedContext(key, fetcher) {
  if (contextCache.has(key)) {
    const cached = contextCache.get(key);
    if (cached.timestamp > Date.now() - CACHE_TTL) {
      return cached.data;
    }
  }
  
  const fresh = await fetcher();
  contextCache.set(key, {
    data: fresh,
    timestamp: Date.now()
  });
  
  return fresh;
}
```

### Lazy Loading

Load only required components:
```javascript
async function loadCommandHandler(command) {
  // Dynamic import only when needed
  const handler = await import(`./handlers/${command}.js`);
  return handler.default;
}
```

## Advanced Command Features

### Command Chaining

Execute multiple commands in sequence:
```bash
/build PEE-123 && /test && /deploy
```

### Command Aliases

Create shortcuts for common workflows:
```markdown
## Command Aliases
- `/fix` → `/build --type=bugfix`
- `/feature` → `/build --type=feature`
- `/hotfix` → `/execute-solo --priority=high`
```

### Conditional Commands

Execute based on conditions:
```bash
/if coverage > 80 then /deploy else /test
```

### Scheduled Commands

Schedule commands for later execution:
```bash
/schedule "2025-01-16 09:00" /build PEE-124
```

## Best Practices

### DO's
- ✅ Use natural language for `/build`
- ✅ Provide context in descriptions
- ✅ Check `/status` before major operations
- ✅ Use `/pause` when stepping away
- ✅ Clean up with `/worktree-manager cleanup`

### DON'Ts
- ❌ Don't force multi-agent for simple tasks
- ❌ Avoid command spamming
- ❌ Don't bypass TDD with commands
- ❌ Never use `/emergency-stop` casually
- ❌ Don't modify commands mid-execution repeatedly

---

*Next: [TDD Methodology](./04-TDD_METHODOLOGY.md) - Learn about Test-Driven Development integration*