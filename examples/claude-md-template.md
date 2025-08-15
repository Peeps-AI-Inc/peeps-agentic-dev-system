# [Project Name] - Agentic Development Configuration

*Powered by the Peeps Agentic Development System*

## Project Overview
[Brief description of your project, its purpose, and main technologies]

## Technology Stack
- **Primary Language**: [e.g., TypeScript, Python, Go]
- **Framework**: [e.g., Next.js, Django, Express]
- **Database**: [e.g., PostgreSQL, MongoDB]
- **Testing**: [e.g., Jest, Pytest, Go test]
- **Frontend**: [e.g., React, Vue, Svelte]

## Development Guidance

### Coding Standards
- Style guide: [e.g., Airbnb, Standard, PEP8]
- Naming conventions: [camelCase, snake_case, etc.]
- File organization: [your structure]
- Import ordering: [your preference]

### Architecture Principles
- [e.g., Clean Architecture, DDD, MVC]
- [Component patterns]
- [State management approach]
- [API design patterns]

## Agentic System Commands

### Core Commands
- `/build [task|issue-id]` - Intelligent task execution with automatic strategy selection
- `/execute-solo [task]` - Force single-agent execution for simple tasks
- `/execute-multi [task]` - Force multi-agent execution for complex tasks
- `/peeps-status [scope]` - System status (all, worktrees, agents, resources, linear, tdd)
- `/worktree-manager [action]` - Manage git worktrees (list, create, remove, cleanup)
- `/pause [reason]` - Safely pause all operations
- `/modify [changes]` - Modify execution strategy mid-task
- `/emergency-stop [preserve?]` - Emergency shutdown with optional work preservation

### Custom Commands (Optional)
- `/[custom-command]` - [Description]

## TDD Configuration

### Test-Driven Development Rules
- **Enforcement Level**: STRICT
- **Coverage Threshold**: 80%
- **Test Framework**: [Your framework]
- **Test Location**: `tests/` or `__tests__/` or `*.test.*`

### TDD Cycle Requirements
1. RED: Test must fail before implementation
2. GREEN: Minimal code to pass test
3. REFACTOR: Improve code while tests pass
4. COMPLETE: All tests passing with coverage met

### Quality Gates
- Pre-commit: Tests must pass
- Coverage: Minimum 80%
- Linting: Must pass
- Type checking: Must pass (if applicable)

## Linear Integration

### Team Configuration
- **Team ID**: [your-team-uuid]
- **Workspace ID**: [your-workspace-uuid]
- **Project ID**: [your-project-uuid]

### Label Configuration Required
Create these label groups in Linear:

**Agent Assignment** (Group: "Peeps Agent"):
- `Agent: Solo` - Single agent execution
- `Agent: Backend` - Backend specialist
- `Agent: Frontend` - Frontend specialist  
- `Agent: Quality` - Testing specialist
- `Agent: Ops` - Operations specialist

**TDD Status** (Group: "TDD Status"):
- `TDD: Red` - Writing failing tests
- `TDD: Green` - Making tests pass
- `TDD: Refactor` - Improving code
- `TDD: Complete` - TDD cycle complete

### Issue State Mapping
```javascript
// Add your Linear state UUIDs here
const ISSUE_STATES = {
  TODO: 'your-todo-uuid',
  IN_PROGRESS: 'your-in-progress-uuid',
  IN_REVIEW: 'your-in-review-uuid',
  DONE: 'your-done-uuid'
};
```

## Resource Allocation

### Port Ranges
- Backend Services: 3001-3010
- Frontend Development: 3011-3020
- Testing Services: 3021-3030
- Monitoring/Ops: 3031-3040
- Integration: 3041-3050

### Worktree Configuration
- **Directory**: `worktrees/`
- **Naming**: `{project}-{issue}[-{agent}]`
- **Cleanup**: Automatic after merge
- **Max Age**: 7 days

## MCP Server Configuration

### Required MCP Servers
1. **Context7**: Code understanding and analysis
2. **Playwright**: Browser automation and E2E testing
3. **Linear**: Task management integration
4. **Zen**: Deep analysis and reasoning
5. **Sentry** (optional): Error monitoring

### MCP Settings Path
Configure in: `~/.config/claude/mcp_settings.json` or project-specific location

## Environment Variables

```bash
# Required
LINEAR_API_KEY=lin_api_xxxxx
LINEAR_TEAM_ID=your-team-uuid

# Optional (for MCP servers)
OPENROUTER_API_KEY=your-key
SENTRY_DSN=your-dsn
```

## Scripts and Automation

### Setup Script
```bash
#!/bin/bash
# Initial setup
npm install           # or your package manager
git worktree list    # Verify worktree support
claude --version     # Verify Claude CLI
```

### Daily Maintenance
```bash
#!/bin/bash
# Run daily
git worktree prune
./.claude/cleanup.sh
```

## Project-Specific Configuration

### API Patterns
- REST endpoints: `/api/v1/[resource]`
- GraphQL endpoint: `/graphql`
- WebSocket: `/ws`

### Database Migrations
- Tool: [e.g., Prisma, Alembic, Flyway]
- Location: `migrations/`
- Naming: `[timestamp]_[description]`

### Deployment
- Environment: [dev, staging, production]
- CI/CD: [GitHub Actions, GitLab CI, etc.]
- Hosting: [Vercel, AWS, etc.]

## Team Collaboration

### Code Review Process
1. Agentic system creates PR
2. Human reviews via GitHub/GitLab
3. Approval required before merge
4. Automated deployment after merge

### Communication
- Linear comments for task updates
- PR descriptions for implementation details
- Slack/Discord for urgent issues

## Security Considerations

### Secrets Management
- Never commit secrets
- Use environment variables
- Rotate keys regularly

### Access Control
- Principle of least privilege
- Review permissions regularly
- Audit access logs

## Performance Targets

- Page load: < 3 seconds
- API response: < 200ms
- Test suite: < 5 minutes
- Build time: < 2 minutes

## Monitoring and Observability

### Metrics to Track
- Error rate
- Response time
- Test coverage
- Build success rate

### Alerting Thresholds
- Error rate > 1%
- Response time > 500ms
- Coverage < 80%
- Build failures

## Notes and Conventions

[Add any project-specific notes, conventions, or important information that the agentic system should know]

---

*This configuration enables the Peeps Agentic Development System for optimal performance on this project*