# Resource Management

*Part of the Peeps Agentic Development System*  
*Copyright © 2025 Peeps Labs, Inc. • Licensed under MIT*

## Overview

Efficient resource management ensures the system operates smoothly without conflicts or resource exhaustion. This includes port allocation, process management, memory usage, and cleanup strategies.

## Port Allocation Strategy

### Port Ranges by Category
```
3001-3010: Backend Development
3011-3020: Frontend Development  
3021-3030: Testing Services
3031-3040: Monitoring/Operations
3041-3050: Integration Testing
```

### Dynamic Allocation
```javascript
class PortManager {
  async allocatePort(category, service) {
    const [min, max] = PORT_RANGES[category];
    
    for (let port = min; port <= max; port++) {
      if (await isPortAvailable(port)) {
        await this.register(port, service);
        return port;
      }
    }
    
    throw new Error(`No ports available in ${category}`);
  }
  
  async release(port) {
    const service = this.registry.get(port);
    if (service) {
      await killProcess(service.pid);
      this.registry.delete(port);
    }
  }
}
```

### Port Registry
Tracked in Linear comments:
```markdown
**Resource Allocation:**
- API Server: Port 3001 (PID: 12345)
- Database: Port 3002 (PID: 12346)
- Frontend Dev: Port 3011 (PID: 12347)
```

## Process Management

### Process Lifecycle
```
Spawn → Register → Monitor → Cleanup
  │        │         │         │
  ▼        ▼         ▼         ▼
Create   Track    Health    Terminate
Process   PID     Check      & Clean
```

### Orphan Process Detection
```bash
#!/bin/bash
# Find and clean orphaned processes
for port in {3001..3050}; do
  pid=$(lsof -ti:$port)
  if [[ -n "$pid" ]]; then
    # Check if process is orphaned
    if ! ps -p $pid > /dev/null; then
      kill -9 $pid 2>/dev/null
      echo "Cleaned orphan on port $port"
    fi
  fi
done
```

## Memory Management

### Memory Limits
```javascript
const MEMORY_LIMITS = {
  agent: 512 * 1024 * 1024,      // 512 MB per agent
  mcp_server: 256 * 1024 * 1024, // 256 MB per MCP
  total: 4 * 1024 * 1024 * 1024  // 4 GB total
};
```

### Memory Monitoring
```javascript
async function monitorMemory() {
  const usage = process.memoryUsage();
  
  if (usage.heapUsed > MEMORY_LIMITS.agent) {
    await performGarbageCollection();
  }
  
  if (usage.rss > MEMORY_LIMITS.total) {
    await emergencyCleanup();
  }
}
```

## Disk Space Management

### Worktree Cleanup
```bash
# Remove old worktrees
find worktrees/ -maxdepth 1 -type d -mtime +7 -exec rm -rf {} \;

# Prune git objects
git gc --aggressive --prune=now
```

### Build Artifact Cleanup
```bash
# Clean node_modules in old worktrees
find worktrees/ -name "node_modules" -type d -prune -exec rm -rf {} \;

# Clean build outputs
find worktrees/ -name "dist" -type d -exec rm -rf {} \;
find worktrees/ -name "build" -type d -exec rm -rf {} \;
```

## Cleanup Automation

### Scheduled Cleanup
```javascript
// Run every hour
setInterval(async () => {
  await cleanupOrphanedProcesses();
  await pruneOldWorktrees();
  await releaseUnusedPorts();
  await cleanBuildArtifacts();
}, 60 * 60 * 1000);
```

### Task Completion Cleanup
```javascript
async function onTaskComplete(taskId) {
  const resources = await getTaskResources(taskId);
  
  // Release ports
  for (const port of resources.ports) {
    await portManager.release(port);
  }
  
  // Remove worktrees
  for (const worktree of resources.worktrees) {
    await removeWorktree(worktree);
  }
  
  // Document cleanup
  await linear.addComment(taskId, 'Resources cleaned up');
}
```

## Resource Monitoring Dashboard

### Status Command Output
```
RESOURCE STATUS
===============
Ports:
  Allocated: 5/50
  By Category:
    Backend: 2/10
    Frontend: 1/10
    Testing: 2/10

Memory:
  Total: 16 GB
  Used: 3.2 GB (20%)
  Agents: 450 MB
  MCP Servers: 320 MB

Disk:
  Worktrees: 1.2 GB (5 active)
  Build Cache: 450 MB
  Available: 234 GB

Processes:
  Active: 12
  Orphaned: 0 (cleaned)
```

## Best Practices

### DO's
- ✅ Always release resources after use
- ✅ Monitor resource usage continuously
- ✅ Document resource allocation
- ✅ Implement automatic cleanup
- ✅ Set resource limits

### DON'Ts
- ❌ Don't hardcode port numbers
- ❌ Avoid resource leaks
- ❌ Don't skip cleanup on failure
- ❌ Never exceed memory limits
- ❌ Don't ignore disk space warnings

---

*Next: [Benefits and Rationale](./10-BENEFITS_AND_RATIONALE.md) - Learn why this system is superior*