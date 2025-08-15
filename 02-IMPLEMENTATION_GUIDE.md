# Implementation Guide

*Part of the Peeps Agentic Development System*  
*Copyright © 2025 Peeps Labs, Inc. • Licensed under MIT*

## Prerequisites

Before implementing the Peeps Agentic Development System, ensure you have the following components installed and configured:

### Required Software
- **Claude CLI**: Anthropic's official command-line interface
- **Git 2.30+**: With worktree support
- **Node.js 18+**: For helper scripts and tooling
- **Python 3.9+**: For additional automation scripts
- **Linear Account**: With API access enabled
- **GitHub CLI**: For PR creation and management

### Recommended IDE Setup
- **VS Code** or **Cursor**: With Claude integration
- **Git Graph Extension**: For visualizing worktrees
- **Linear Extension**: For task management

## Step 1: Claude CLI Setup

### Installation
```bash
# Install Claude CLI (macOS/Linux)
curl -fsSL https://claude.ai/cli/install.sh | sh

# Verify installation
claude --version

# Authenticate
claude login
```

### Configuration
Create a `.claude/` directory in your project root:
```bash
mkdir -p .claude/{commands,utils,config}
```

## Step 2: CLAUDE.md Configuration

The CLAUDE.md file is the central configuration that defines how Claude interacts with your project.

### Basic Structure
Create `CLAUDE.md` in your project root:
```markdown
# Project Name - Agentic Development Configuration

## Project Overview
[Brief description of your project]

## Development Guidance
- Primary language: [e.g., TypeScript, Python]
- Framework: [e.g., Next.js, Django]
- Testing framework: [e.g., Jest, Pytest]

## Available Commands
- `/build [task]` - Intelligent task execution
- `/execute-solo [task]` - Force single agent
- `/execute-multi [task]` - Force multi-agent
- `/peeps-status` - System status
- `/worktree-manager` - Manage worktrees

## TDD Methodology
- All development follows Red-Green-Refactor
- Tests must be written before implementation
- Coverage threshold: 80%

## System Configuration
- Worktree directory: worktrees/
- Port ranges: 3001-3050
- Linear team ID: [your-team-id]
```

See [CLAUDE.md Template](./examples/claude-md-template.md) for a complete example.

## Step 3: Linear Integration

### API Setup
1. Go to Linear Settings → API → Personal API Keys
2. Create a new key with appropriate permissions
3. Store securely in environment variables

### Environment Configuration
Create `.env.local`:
```bash
LINEAR_API_KEY=lin_api_xxxxxxxxxxxxx
LINEAR_TEAM_ID=your-team-uuid
LINEAR_WORKSPACE_ID=your-workspace-uuid
```

### Label Configuration
Create the following label groups in Linear:

**Agent Assignment Labels:**
- `Agent: Solo` - Single agent execution
- `Agent: Backend` - Backend specialist
- `Agent: Frontend` - Frontend specialist
- `Agent: Quality` - Testing specialist
- `Agent: Ops` - Operations specialist

**TDD Status Labels:**
- `TDD: Red` - Writing failing tests
- `TDD: Green` - Making tests pass
- `TDD: Refactor` - Improving code
- `TDD: Complete` - TDD cycle complete

### Issue States Mapping
Configure issue states for workflow:
```javascript
const ISSUE_STATES = {
  TODO: 'your-todo-uuid',
  IN_PROGRESS: 'your-in-progress-uuid',
  IN_REVIEW: 'your-in-review-uuid',
  DONE: 'your-done-uuid'
};
```

## Step 4: MCP Server Installation

### Core MCP Servers

#### 1. Context7 (Code Understanding)
```bash
# Install Context7 MCP
npm install -g @context7/mcp-server

# Configure in claude_mcp_settings.json
{
  "servers": {
    "context7": {
      "command": "context7-mcp",
      "args": ["--port", "5000"]
    }
  }
}
```

#### 2. Playwright MCP (Browser Testing)
```bash
# Install Playwright MCP
npm install -g @playwright/mcp-server

# Configure
{
  "playwright": {
    "command": "playwright-mcp",
    "args": ["--headless"]
  }
}
```

#### 3. Zen MCP (Deep Analysis)
```bash
# Install Zen MCP
npm install -g @zen/mcp-server

# Configure with API keys
{
  "zen": {
    "command": "zen-mcp",
    "env": {
      "OPENROUTER_API_KEY": "your-key",
      "GEMINI_API_KEY": "your-key"
    }
  }
}
```

#### 4. Linear MCP
```bash
# Install Linear MCP
npm install -g @linear/mcp-server

# Configure
{
  "linear": {
    "command": "linear-mcp",
    "env": {
      "LINEAR_API_KEY": "${LINEAR_API_KEY}"
    }
  }
}
```

### Complete MCP Configuration
Create `claude_mcp_settings.json`:
```json
{
  "version": "1.0",
  "servers": {
    "context7": {
      "command": "context7-mcp",
      "args": ["--workspace", "./"]
    },
    "playwright": {
      "command": "playwright-mcp",
      "args": ["--headless", "--timeout", "30000"]
    },
    "zen": {
      "command": "zen-mcp",
      "env": {
        "OPENROUTER_API_KEY": "${OPENROUTER_API_KEY}"
      }
    },
    "linear": {
      "command": "linear-mcp",
      "env": {
        "LINEAR_API_KEY": "${LINEAR_API_KEY}"
      }
    }
  }
}
```

## Step 5: Helper Scripts Setup

### Command Structure
Create helper scripts in `.claude/commands/`:

#### get-project-name.sh
```bash
#!/bin/bash
# Extract project name from package.json or directory
if [ -f "package.json" ]; then
    jq -r '.name' package.json
else
    basename $(pwd)
fi
```

#### get-system-performance.sh
```bash
#!/bin/bash
# Monitor system resources
echo "CPU Usage: $(top -l 1 | grep "CPU usage")"
echo "Memory: $(vm_stat | grep "Pages free")"
echo "Disk: $(df -h . | tail -1)"
```

#### worktree-cleanup.sh
```bash
#!/bin/bash
# Clean up completed worktrees
for worktree in worktrees/*; do
    if [ -d "$worktree" ]; then
        # Check if branch is merged
        branch=$(git -C "$worktree" branch --show-current)
        if git branch --merged main | grep -q "$branch"; then
            echo "Removing merged worktree: $worktree"
            git worktree remove "$worktree"
        fi
    fi
done
```

### Make Scripts Executable
```bash
chmod +x .claude/commands/*.sh
chmod +x .claude/utils/*.sh
```

## Step 6: Git Worktree Configuration

### Initial Setup
```bash
# Create worktrees directory
mkdir -p worktrees

# Add to .gitignore
echo "worktrees/" >> .gitignore

# Configure git worktree pruning
git config worktree.pruneExpire 7.days.ago
```

### Worktree Naming Convention
```
worktrees/{project-name}-{issue-id}[-{agent-role}]

Examples:
worktrees/myapp-123
worktrees/myapp-456-backend
worktrees/myapp-456-frontend
```

## Step 7: Command Implementation

### Core Command Handlers

#### /build Command
The intelligent router that analyzes tasks:
```javascript
async function handleBuildCommand(task) {
  // 1. Analyze task complexity
  const analysis = await analyzeTask(task);
  
  // 2. Determine strategy
  const strategy = analysis.complexity > THRESHOLD 
    ? 'multi-agent' 
    : 'solo';
  
  // 3. Execute with appropriate approach
  return strategy === 'multi-agent'
    ? executeMultiAgent(task, analysis)
    : executeSolo(task, analysis);
}
```

#### /peeps-status Command
System monitoring and health checks:
```javascript
async function handleStatusCommand(scope = 'all') {
  return {
    worktrees: await getWorktreeStatus(),
    agents: await getAgentStatus(),
    resources: await getResourceUsage(),
    linear: await getLinearStatus(),
    tdd: await getTDDMetrics()
  };
}
```

## Step 8: TDD Integration

### Test Framework Configuration

#### For JavaScript/TypeScript Projects
```json
// package.json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:tdd": "jest --watch --coverage"
  }
}
```

#### For Python Projects
```ini
# pytest.ini
[tool.pytest.ini_options]
addopts = "-v --cov=src --cov-report=term-missing"
testpaths = ["tests"]
```

### TDD Enforcement Rules
1. **Pre-commit Hook**: Block commits without tests
2. **Coverage Threshold**: Minimum 80% coverage
3. **Test-First Policy**: Tests must exist before implementation
4. **Linear Labels**: Track TDD phase in issue

## Step 9: Resource Management

### Port Allocation Strategy
```javascript
const PORT_RANGES = {
  backend: [3001, 3010],
  frontend: [3011, 3020],
  testing: [3021, 3030],
  monitoring: [3031, 3040],
  integration: [3041, 3050]
};

function allocatePort(category) {
  const [min, max] = PORT_RANGES[category];
  // Find first available port in range
  return findAvailablePort(min, max);
}
```

### Cleanup Automation
Create `.claude/cleanup.sh`:
```bash
#!/bin/bash
# Kill orphaned processes
lsof -ti:3001-3050 | xargs kill -9 2>/dev/null

# Remove old worktrees
git worktree prune

# Clean up temp files
find /tmp -name "peeps-*" -mtime +1 -delete
```

## Step 10: Testing the System

### Verification Checklist
- [ ] Claude CLI responds to commands
- [ ] Linear API connection works
- [ ] MCP servers are running
- [ ] Worktree creation succeeds
- [ ] TDD labels appear in Linear
- [ ] Port allocation works
- [ ] Helper scripts execute

### Test Commands
```bash
# Test Claude CLI
claude --version

# Test Linear integration
claude "List my Linear issues"

# Test worktree creation
git worktree add worktrees/test-branch

# Test MCP servers
claude "Use Context7 to analyze this codebase"

# Test build command
claude "/build Create a simple hello world function"
```

## Step 11: Team Onboarding

### Developer Setup Guide
1. Clone the repository
2. Run setup script: `./setup-agentic-dev.sh`
3. Configure Linear API token
4. Test with simple command
5. Review CLAUDE.md for project specifics

### Training Materials
- Video walkthrough of system
- Example task executions
- TDD workflow demonstration
- Troubleshooting guide

## Step 12: Monitoring and Maintenance

### Daily Maintenance
```bash
# Morning startup routine
./.claude/commands/get-system-performance.sh
git worktree list
claude "/peeps-status all"
```

### Weekly Cleanup
```bash
# Weekly maintenance
./.claude/cleanup.sh
git worktree prune
git gc --aggressive
```

### Metrics to Track
- Task completion time
- TDD compliance rate
- Test coverage trends
- Agent utilization
- Error rates

## Troubleshooting

### Common Issues and Solutions

#### Claude CLI Not Responding
```bash
# Restart Claude CLI
pkill -f claude
claude login
```

#### MCP Server Connection Failed
```bash
# Check MCP server status
ps aux | grep mcp
# Restart servers
npm run mcp:restart
```

#### Worktree Conflicts
```bash
# Force remove problematic worktree
git worktree remove --force worktrees/problem-branch
git worktree prune
```

#### Linear API Errors
```bash
# Verify API key
echo $LINEAR_API_KEY
# Test connection
curl -H "Authorization: $LINEAR_API_KEY" \
  https://api.linear.app/graphql
```

## Best Practices

### DO's
- ✅ Always use worktrees for development
- ✅ Follow TDD Red-Green-Refactor strictly
- ✅ Update Linear labels as work progresses
- ✅ Clean up resources after task completion
- ✅ Document unusual decisions in Linear

### DON'Ts
- ❌ Never work directly on main branch
- ❌ Don't skip the TDD red phase
- ❌ Avoid manual port allocation
- ❌ Don't leave worktrees after merging
- ❌ Never commit without tests

## Advanced Configuration

### Custom Agent Roles
Extend the system with specialized agents:
```javascript
const CUSTOM_AGENTS = {
  'database': {
    tools: ['sql', 'migration'],
    ports: [5432, 5433]
  },
  'security': {
    tools: ['scanner', 'audit'],
    ports: [8443]
  }
};
```

### Integration Extensions
Add support for additional tools:
- Jira instead of Linear
- GitLab instead of GitHub
- Slack notifications
- Custom monitoring

---

*Next: [Command Framework](./03-COMMAND_FRAMEWORK.md) - Deep dive into the command system*