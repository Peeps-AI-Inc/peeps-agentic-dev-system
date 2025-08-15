# Linear Integration

*Part of the Peeps Agentic Development System*  
*Copyright © 2025 Peeps Labs, Inc. • Licensed under MIT*

## Overview

Linear serves as the single source of truth for task management in the Peeps Agentic Development System. This deep integration ensures complete visibility, prevents duplicate work, and maintains team coordination even when autonomous agents are executing tasks.

## Integration Architecture

```
┌────────────────────────────────────────────┐
│              Linear Platform               │
│                                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐│
│  │  Issues  │  │  Labels  │  │ Comments ││
│  └────┬─────┘  └────┬─────┘  └────┬─────┘│
│       └──────────────┼──────────────┘      │
│                      │                     │
└──────────────────────┼─────────────────────┘
                       │
                  Linear API
                       │
┌──────────────────────┼─────────────────────┐
│                      ▼                     │
│           Linear MCP Server                │
│                      │                     │
└──────────────────────┼─────────────────────┘
                       │
┌──────────────────────┼─────────────────────┐
│                      ▼                     │
│        Peeps Agentic System                │
│                                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐│
│  │  Agents  │  │ Commands │  │  Tracker ││
│  └──────────┘  └──────────┘  └──────────┘│
│                                            │
└────────────────────────────────────────────┘
```

## Label System Design

### Label Groups and Purpose

#### Agent Assignment Labels
Track which agent or execution mode is handling the task:

```
Label Group: "Peeps Agent"
├── Agent: Solo (Single agent execution)
├── Agent: Backend (Backend specialist)
├── Agent: Frontend (Frontend specialist)
├── Agent: Quality (Testing specialist)
└── Agent: Ops (Operations specialist)
```

#### TDD Status Labels
Track Test-Driven Development phase:

```
Label Group: "TDD Status"
├── TDD: Red (Writing failing tests)
├── TDD: Green (Making tests pass)
├── TDD: Refactor (Improving code)
└── TDD: Complete (Cycle finished)
```

#### Issue Type Labels
Categorize work type:

```
Label Group: "Type"
├── Bug (Defect fix)
├── Feature (New functionality)
└── Improvement (Enhancement)
```

### Label Lifecycle

```javascript
// Issue lifecycle with label updates
async function trackIssueProgress(issueId) {
  const lifecycle = [
    { status: 'Todo', labels: [] },
    { status: 'In Progress', labels: ['Agent: Backend', 'TDD: Red'] },
    { status: 'In Progress', labels: ['Agent: Backend', 'TDD: Green'] },
    { status: 'In Progress', labels: ['Agent: Backend', 'TDD: Refactor'] },
    { status: 'In Review', labels: ['Agent: Backend', 'TDD: Complete'] },
    { status: 'Done', labels: ['Agent: Backend', 'TDD: Complete'] }
  ];
  
  for (const stage of lifecycle) {
    await updateIssue(issueId, stage);
    await addComment(issueId, `Stage: ${stage.status}`);
  }
}
```

## Comment System

### Comment Types and Templates

#### 1. Task Initiation
```markdown
🚀 **Agentic System Activated**

**Command:** `/build`
**Strategy:** Multi-agent execution
**Agents Assigned:** Backend, Frontend, Quality

**Worktrees Created:**
- `worktrees/myapp-123-backend`
- `worktrees/myapp-123-frontend`
- `worktrees/myapp-123-testing`

**Resource Allocation:**
- Backend: Ports 3001-3003
- Frontend: Port 3011
- Testing: Port 3021
```

#### 2. Progress Updates
```markdown
📊 **Progress Update**

**TDD Phase:** Green (Implementation)
**Components Completed:**
- ✅ User authentication API
- ✅ Password hashing service
- 🔄 JWT token generation
- ⏳ Session management

**Test Coverage:** 84%
**Time Elapsed:** 23 minutes
```

#### 3. Duplicate Detection
```markdown
⚠️ **Potential Duplicate Detected**

**Similar Issue:** PEE-122 "Add user login"
**Overlap Analysis:**
- Scope overlap: 75%
- Already implemented: Authentication service
- Already tested: Login endpoints

**Recommendation:** Review PEE-122 implementation before proceeding
```

#### 4. Completion Report
```markdown
✅ **Task Completed**

**Final Metrics:**
- Files Changed: 12
- Tests Added: 18
- Coverage: 91%
- TDD Cycles: 4
- Execution Time: 47 minutes

**Pull Request:** [#234](https://github.com/org/repo/pull/234)
**Ready for review**
```

## Workflow Integration

### Issue Discovery Flow

```javascript
async function discoverNextTask() {
  // 1. Check for assigned issues
  const assigned = await linear.listMyIssues();
  if (assigned.length > 0) {
    return assigned[0];
  }
  
  // 2. Check for high-priority unassigned
  const highPriority = await linear.listIssues({
    priority: { gte: 1 },
    assignee: null,
    status: 'Todo'
  });
  
  if (highPriority.length > 0) {
    await linear.assignToMe(highPriority[0].id);
    return highPriority[0];
  }
  
  // 3. Check team backlog
  const backlog = await linear.listIssues({
    status: 'Todo',
    team: TEAM_ID
  });
  
  return selectBestFit(backlog);
}
```

### Sub-Issue Management

```javascript
async function createAgentSubIssues(parentId, agents) {
  const subIssues = [];
  
  for (const agent of agents) {
    const subIssue = await linear.createIssue({
      title: `[${agent}] ${parentTitle}`,
      parentId: parentId,
      assigneeId: SYSTEM_USER_ID,
      labelIds: [
        getAgentLabelId(agent),
        TDD_RED_LABEL_ID
      ],
      description: generateAgentDescription(agent, parentId)
    });
    
    subIssues.push(subIssue);
  }
  
  return subIssues;
}
```

### Status Synchronization

```javascript
class LinearSync {
  async syncStatus(worktree, linearIssue) {
    // Get git status
    const gitStatus = await getWorktreeStatus(worktree);
    
    // Map to Linear status
    const linearStatus = this.mapStatus(gitStatus);
    
    // Update if different
    if (linearIssue.status !== linearStatus) {
      await linear.updateIssue(linearIssue.id, {
        statusId: STATUS_IDS[linearStatus]
      });
      
      await linear.createComment(linearIssue.id, {
        body: `Status updated: ${linearStatus}\nGit: ${gitStatus.branch}`
      });
    }
  }
  
  mapStatus(gitStatus) {
    if (gitStatus.ahead > 0) return 'In Review';
    if (gitStatus.uncommitted > 0) return 'In Progress';
    if (gitStatus.merged) return 'Done';
    return 'Todo';
  }
}
```

## Duplicate Detection System

### Detection Algorithm

```javascript
async function detectDuplicates(issueId) {
  const issue = await linear.getIssue(issueId);
  
  // Check if sub-issue
  if (issue.parent) {
    return checkSiblingDuplicates(issue);
  }
  
  // Check project-wide
  return checkProjectDuplicates(issue);
}

async function checkSiblingDuplicates(issue) {
  const siblings = await linear.listIssues({
    parentId: issue.parent.id,
    status: 'Done'
  });
  
  const overlaps = [];
  
  for (const sibling of siblings) {
    const overlap = calculateOverlap(issue, sibling);
    if (overlap > 0.5) {
      overlaps.push({
        issue: sibling,
        overlap: overlap,
        implementedFeatures: extractFeatures(sibling)
      });
    }
  }
  
  return overlaps;
}

function calculateOverlap(issue1, issue2) {
  const keywords1 = extractKeywords(issue1);
  const keywords2 = extractKeywords(issue2);
  
  const intersection = keywords1.filter(k => keywords2.includes(k));
  const union = [...new Set([...keywords1, ...keywords2])];
  
  return intersection.length / union.length;
}
```

### Duplicate Resolution

```javascript
async function handleDuplicate(issue, duplicate) {
  // Add warning comment
  await linear.createComment(issue.id, {
    body: formatDuplicateWarning(duplicate)
  });
  
  // Add duplicate label
  await linear.updateIssue(issue.id, {
    labelIds: [...issue.labelIds, DUPLICATE_CHECK_LABEL]
  });
  
  // Create relationship
  await linear.createIssueRelation({
    issueId: issue.id,
    relatedIssueId: duplicate.issue.id,
    type: 'duplicate'
  });
  
  // Notify assignee
  if (issue.assignee) {
    await notifyUser(issue.assignee, {
      type: 'duplicate_detected',
      issue: issue,
      duplicate: duplicate
    });
  }
}
```

## Automation Rules

### Linear Automation Configuration

```yaml
automations:
  - name: "Block without TDD Complete"
    trigger: 
      - issue.status_changed_to: "Done"
    condition:
      - label.not_includes: "TDD: Complete"
    action:
      - set_status: "In Progress"
      - add_comment: "Cannot close without completing TDD cycle"
  
  - name: "Auto-assign agent label"
    trigger:
      - issue.status_changed_to: "In Progress"
    condition:
      - label.missing: "Agent:*"
    action:
      - add_label: "Agent: Solo"
      - add_comment: "Auto-assigned to Solo Agent"
  
  - name: "Resource cleanup reminder"
    trigger:
      - issue.status_changed_to: "Done"
    action:
      - add_comment: "Remember to cleanup: worktrees, ports"
```

## API Integration

### GraphQL Queries

```graphql
# Fetch issue with full context
query GetIssueContext($id: String!) {
  issue(id: $id) {
    id
    identifier
    title
    description
    status { name }
    labels { nodes { name } }
    parent { id identifier title }
    children { nodes { id identifier status { name } } }
    comments { nodes { body createdAt user { name } } }
    assignee { id name }
    project { id name }
    team { id key name }
  }
}

# Update issue with labels
mutation UpdateIssueLabels($id: String!, $labelIds: [String!]!) {
  issueUpdate(id: $id, input: { labelIds: $labelIds }) {
    success
    issue { id labels { nodes { name } } }
  }
}
```

### REST API Wrapper

```javascript
class LinearClient {
  constructor(apiKey) {
    this.apiKey = apiKey;
    this.baseUrl = 'https://api.linear.app/graphql';
  }
  
  async query(query, variables = {}) {
    const response = await fetch(this.baseUrl, {
      method: 'POST',
      headers: {
        'Authorization': this.apiKey,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ query, variables })
    });
    
    const data = await response.json();
    if (data.errors) {
      throw new LinearError(data.errors);
    }
    
    return data.data;
  }
  
  // Convenience methods
  async getIssue(id) {
    return this.query(GET_ISSUE_QUERY, { id });
  }
  
  async updateLabels(id, labelIds) {
    return this.query(UPDATE_LABELS_MUTATION, { id, labelIds });
  }
}
```

## Metrics and Reporting

### Linear Dashboard Metrics

```javascript
const metrics = {
  velocity: {
    completed: 23,
    inProgress: 5,
    blocked: 1,
    averageCycleTime: '2.3 days'
  },
  
  agentPerformance: {
    solo: { completed: 12, avgTime: '1.2 days' },
    backend: { completed: 5, avgTime: '1.8 days' },
    frontend: { completed: 4, avgTime: '2.1 days' },
    quality: { completed: 2, avgTime: '0.8 days' }
  },
  
  tddCompliance: {
    compliant: 22,
    violations: 1,
    coverageAverage: 87
  },
  
  duplicates: {
    detected: 3,
    prevented: 2,
    resolved: 1
  }
};
```

### Weekly Report Generation

```javascript
async function generateWeeklyReport(teamId) {
  const report = {
    period: getWeekPeriod(),
    team: await linear.getTeam(teamId),
    metrics: await collectMetrics(teamId),
    highlights: [],
    issues: []
  };
  
  // Analyze performance
  if (report.metrics.velocity > lastWeek.velocity) {
    report.highlights.push('Velocity increased by ' + 
      calculateIncrease(report.metrics.velocity, lastWeek.velocity));
  }
  
  // Check compliance
  if (report.metrics.tddCompliance < 0.95) {
    report.issues.push('TDD compliance below threshold');
  }
  
  // Create Linear document
  await linear.createDocument({
    title: `Weekly Report - ${report.period}`,
    content: formatReport(report),
    projectId: PROJECT_ID
  });
  
  return report;
}
```

## Best Practices

### DO's
- ✅ Always update labels when phase changes
- ✅ Add context in comments
- ✅ Link related issues
- ✅ Use consistent naming conventions
- ✅ Clean up resources in completion comment

### DON'Ts
- ❌ Don't skip status updates
- ❌ Avoid generic comments
- ❌ Don't ignore duplicate warnings
- ❌ Never delete comments (audit trail)
- ❌ Don't bypass label requirements

---

*Next: [Worktree Strategy](./07-WORKTREE_STRATEGY.md) - Learn about Git isolation techniques*