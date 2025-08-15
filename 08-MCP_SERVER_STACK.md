# MCP Server Stack

*Part of the Peeps Agentic Development System*  
*Copyright © 2025 Peeps Labs, Inc. • Licensed under MIT*

## Overview

Model Context Protocol (MCP) servers extend Claude's capabilities with specialized tools. The Peeps system uses a carefully curated stack that balances power with simplicity, avoiding redundancy while maximizing capability.

## Core MCP Servers

### 1. Context7 - Code Understanding
**Purpose**: Deep codebase analysis and architectural understanding  
**When to use**: 
- Analyzing code structure
- Understanding dependencies
- Maintaining consistency
- Pattern detection

**Key Features**:
- Full codebase indexing
- Cross-file analysis
- Architecture validation
- Pattern enforcement

### 2. Playwright MCP - Browser Automation
**Purpose**: E2E testing and browser interaction  
**When to use**:
- Writing E2E tests
- UI validation
- User flow testing
- Screenshot capture

**Key Features**:
- Headless browser control
- Multi-browser support
- Visual regression
- Network interception

### 3. Zen MCP - Deep Analysis
**Purpose**: Complex reasoning with multiple AI models  
**When to use**:
- Architecture decisions
- Complex debugging
- Code review
- Strategic planning

**Key Features**:
- Multi-model consensus
- Deep reasoning chains
- Code comprehension
- Strategic analysis

### 4. Linear MCP - Task Management
**Purpose**: Issue tracking and project management  
**When to use**:
- Task discovery
- Progress tracking
- Team coordination
- Status updates

**Key Features**:
- Issue CRUD operations
- Label management
- Comment system
- Relationship tracking

### 5. Sentry MCP - Monitoring
**Purpose**: Error tracking and performance monitoring  
**When to use**:
- Production monitoring
- Error analysis
- Performance optimization
- Debugging

**Key Features**:
- Error capture
- Performance metrics
- Release tracking
- Alert management

## Selection Rationale

### Why These Servers?

**Complementary Capabilities**: Each server excels in its domain without overlap
- Context7: Static analysis
- Playwright: Dynamic testing
- Zen: Strategic reasoning
- Linear: Project management
- Sentry: Production monitoring

**Coverage**: Together they cover the entire development lifecycle
- Planning (Linear, Zen)
- Development (Context7)
- Testing (Playwright)
- Deployment (Sentry)

### What We Don't Use and Why

**GitHub MCP**: Use GitHub CLI directly for better control  
**Database MCPs**: Direct database access through application code  
**Cloud Provider MCPs**: Use respective CLIs for infrastructure  

## Integration Patterns

### Sequential Usage
```
Linear (get task) → Context7 (analyze) → Zen (plan) → Execute
```

### Parallel Usage
```
Context7 (structure) + Playwright (UI) + Zen (logic) → Comprehensive solution
```

### Validation Chain
```
Code → Context7 (validate) → Playwright (test) → Sentry (monitor)
```

## Best Practices

### DO's
- ✅ Use the right tool for each job
- ✅ Combine servers for complex tasks
- ✅ Cache server responses when appropriate
- ✅ Monitor server resource usage

### DON'Ts
- ❌ Don't use MCPs for simple operations
- ❌ Avoid redundant server calls
- ❌ Don't bypass Claude's built-in capabilities
- ❌ Never expose MCP credentials

---

*Next: [Resource Management](./09-RESOURCE_MANAGEMENT.md) - Learn about system resources*