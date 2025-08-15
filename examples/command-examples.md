# Command Examples

*Real-world usage scenarios for the Peeps Agentic Development System*

## Basic Task Execution

### Simple Bug Fix
```bash
# Natural language description
/build Fix the login timeout issue where users are logged out after 5 minutes

# Using Linear issue ID
/build PEE-123

# Force solo agent for simple fix
/execute-solo Fix typo in error message
```

### Feature Development
```bash
# Complex feature - system will use multi-agent
/build Implement real-time chat with WebSocket support, typing indicators, and message history

# Explicitly request multi-agent
/execute-multi Create dashboard with analytics, charts, and export functionality
```

## TDD-Driven Development

### Starting with Tests
```bash
# System automatically starts with RED phase
/build Create user authentication with the following requirements:
- Email/password login
- OAuth with Google
- Session management
- Password reset flow

# Output:
# 1. Writes failing tests for all requirements
# 2. Implements minimal code to pass (GREEN)
# 3. Refactors for quality (REFACTOR)
# 4. Marks TDD: Complete
```

## System Management

### Check Status
```bash
# Full system status
/peeps-status

# Specific checks
/peeps-status worktrees    # List active worktrees
/peeps-status agents       # Show agent allocation
/peeps-status resources    # Port and memory usage
/peeps-status linear       # Linear integration status
/peeps-status tdd         # TDD metrics and coverage
```

### Worktree Management
```bash
# List all worktrees
/worktree-manager list

# Create specific worktree
/worktree-manager create feature-auth

# Clean up merged worktrees
/worktree-manager cleanup

# Remove specific worktree
/worktree-manager remove myapp-123
```

## Advanced Scenarios

### API Development with Testing
```bash
/build Create REST API for user management with:
- CRUD operations for users
- Role-based access control
- Input validation
- Rate limiting
- Comprehensive tests
- OpenAPI documentation

# System will:
# 1. Backend agent: Creates API with TDD
# 2. Quality agent: Writes integration tests
# 3. Ops agent: Adds monitoring
```

### Database Migration
```bash
/execute-multi Migrate from MongoDB to PostgreSQL:
- Design new schema
- Create migration scripts
- Update all queries
- Maintain backward compatibility
- Zero downtime migration

# Agents coordinate:
# - Backend: Schema and migrations
# - Quality: Migration tests
# - Ops: Deployment strategy
```

### Performance Optimization
```bash
/build Optimize dashboard performance:
- Reduce initial load time below 2 seconds
- Implement lazy loading
- Add caching layer
- Optimize database queries

# System analyzes, profiles, and optimizes
```

## Emergency Scenarios

### Pause Operations
```bash
# Pause for meeting
/pause Team standup in 5 minutes

# Resume later
/resume
```

### Modify Execution
```bash
# Start with solo, realize need more help
/build Implement payment system
# ... partway through ...
/modify add-frontend-agent   # Add frontend for payment UI
/modify add-security-check   # Add security validation
```

### Emergency Stop
```bash
# Stop everything immediately
/emergency-stop

# Stop but preserve work
/emergency-stop preserve
```

## Linear Integration Examples

### Working with Sub-Issues
```bash
# Parent issue: PEE-100 "Revamp authentication system"
/build PEE-100

# System automatically:
# 1. Creates sub-issues for each agent
# 2. PEE-100-1: [Backend] Authentication API
# 3. PEE-100-2: [Frontend] Login UI
# 4. PEE-100-3: [Quality] Auth tests
# 5. Tracks progress on each
```

### Duplicate Detection
```bash
/build Add user profile page

# System detects: PEE-89 "Create profile view" already exists
# Warning: 75% overlap with completed issue
# Recommendation: Review PEE-89 or modify requirements
```

## Complex Multi-Component Tasks

### Full Stack Feature
```bash
/build Implement notification system:
- Real-time push notifications
- Email notifications
- In-app notification center
- User preferences
- Notification history
- Admin controls

# Execution plan:
# 1. Backend agent: API, queue, email service
# 2. Frontend agent: UI components, real-time updates
# 3. Quality agent: E2E tests, load testing
# 4. Ops agent: Monitoring, alerts
```

### Refactoring Project
```bash
/execute-multi Refactor authentication to use JWT:
- Replace session-based auth
- Implement refresh tokens
- Update all API endpoints
- Migrate existing sessions
- Update frontend auth flow
- Maintain backward compatibility

# Coordinated execution with careful testing
```

## Debugging and Analysis

### Complex Bug Investigation
```bash
/build Debug intermittent connection drops in WebSocket service

# System will:
# 1. Analyze logs and patterns
# 2. Add diagnostic logging
# 3. Create reproduction tests
# 4. Identify root cause
# 5. Implement fix with tests
```

### Performance Analysis
```bash
/build Analyze and fix slow API response times

# System performs:
# 1. Profiling and benchmarking
# 2. Database query analysis
# 3. Caching evaluation
# 4. Code optimization
# 5. Load testing
```

## CI/CD Integration

### Deployment Preparation
```bash
/build Prepare for production deployment:
- Run full test suite
- Check coverage thresholds
- Build optimized bundles
- Verify environment variables
- Update documentation
- Create rollback plan

# Comprehensive deployment readiness
```

## Best Practices Examples

### Morning Routine
```bash
# Start your day
/peeps-status all                    # Check system health
/worktree-manager cleanup            # Clean old worktrees
git pull origin main                # Update main branch
/build PEE-TODAY                    # Start today's task
```

### End of Day
```bash
# Before leaving
/peeps-status resources              # Check resource usage
/pause "End of day"                 # Pause operations
# Commit any work in progress
# Document in Linear
```

### Code Review Request
```bash
/build Review PR #234 for security and performance issues

# System will:
# 1. Checkout PR branch
# 2. Run security analysis
# 3. Performance profiling
# 4. Generate review comments
```

## Custom Workflows

### Sprint Planning
```bash
# Analyze sprint backlog
/build Analyze next sprint tasks and estimate complexity

# System reviews all tasks and provides:
# - Complexity scores
# - Dependency mapping
# - Risk assessment
# - Time estimates
```

### Technical Debt Assessment
```bash
/build Assess technical debt in the codebase

# Comprehensive analysis:
# - Code quality metrics
# - Outdated dependencies
# - Anti-patterns
# - Refactoring opportunities
# - Prioritized action plan
```

## Tips and Tricks

### 1. Natural Language Works Best
Instead of: `/build function to hash password`
Use: `/build Create a secure password hashing utility with bcrypt and salt`

### 2. Provide Context
Instead of: `/build fix bug`
Use: `/build Fix bug where users can't login after password reset - appears to be session issue`

### 3. Specify Requirements
Instead of: `/build add search`
Use: `/build Add search with fuzzy matching, filters, pagination, and highlighting`

### 4. Trust the System
Let it choose between solo and multi-agent based on complexity

### 5. Monitor Progress
Use `/peeps-status` regularly to track agent work

---

*These examples demonstrate the power and flexibility of the Peeps Agentic Development System*