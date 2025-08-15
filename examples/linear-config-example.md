# Linear Configuration Example

*Part of the Peeps Agentic Development System*

## Step 1: Create Team Labels

Navigate to Linear → Settings → Labels and create the following:

### Agent Assignment Labels (Group: "Peeps Agent")

| Label Name | Color | Description | UUID (will be generated) |
|------------|-------|-------------|--------------------------|
| Agent: Solo | 🟢 Green | Single agent execution | `[generated-uuid]` |
| Agent: Backend | 🔵 Blue | Backend specialist agent | `[generated-uuid]` |
| Agent: Frontend | 🟣 Purple | Frontend specialist agent | `[generated-uuid]` |
| Agent: Quality | 🟡 Yellow | Testing specialist agent | `[generated-uuid]` |
| Agent: Ops | 🟠 Orange | Operations specialist agent | `[generated-uuid]` |

### TDD Status Labels (Group: "TDD Status")

| Label Name | Color | Description | UUID (will be generated) |
|------------|-------|-------------|--------------------------|
| TDD: Red | 🔴 Red | Writing failing tests | `[generated-uuid]` |
| TDD: Green | 🟢 Green | Making tests pass | `[generated-uuid]` |
| TDD: Refactor | 🔵 Blue | Improving code quality | `[generated-uuid]` |
| TDD: Complete | ✅ Gray | TDD cycle complete | `[generated-uuid]` |

### Issue Type Labels (Group: "Type")

| Label Name | Color | Description | UUID (will be generated) |
|------------|-------|-------------|--------------------------|
| Bug | 🔴 Red | Defect or error | `[generated-uuid]` |
| Feature | 🟢 Green | New functionality | `[generated-uuid]` |
| Improvement | 🔵 Blue | Enhancement | `[generated-uuid]` |

## Step 2: Configure Automation Rules

### Rule 1: Block Completion Without TDD
```yaml
Name: "Require TDD Complete for Done"
Trigger: Status changed to "Done"
Condition: Does not have label "TDD: Complete"
Action: 
  - Change status to "In Review"
  - Add comment: "❌ Cannot mark as Done without completing TDD cycle"
```

### Rule 2: Auto-Assign Solo Agent
```yaml
Name: "Default to Solo Agent"
Trigger: Status changed to "In Progress"
Condition: No "Agent:*" label present
Action:
  - Add label "Agent: Solo"
  - Add comment: "🤖 Auto-assigned to Solo Agent"
```

### Rule 3: Resource Cleanup Reminder
```yaml
Name: "Cleanup Reminder"
Trigger: Status changed to "Done"
Action:
  - Add comment: "🧹 Remember to cleanup:
    - [ ] Git worktrees removed
    - [ ] Ports released
    - [ ] Processes terminated"
```

## Step 3: Create Issue Templates

### Feature Template
```markdown
## Description
[Clear description of the feature]

## Acceptance Criteria
- [ ] Criteria 1
- [ ] Criteria 2
- [ ] Criteria 3

## Technical Requirements
- [ ] API endpoints defined
- [ ] Database schema updated
- [ ] Frontend components created
- [ ] Tests written (80% coverage)

## Labels
- Type: Feature
- Agent: [To be assigned]
- TDD: [To be tracked]
```

### Bug Template
```markdown
## Description
[What is broken?]

## Steps to Reproduce
1. Step 1
2. Step 2
3. Step 3

## Expected Behavior
[What should happen]

## Actual Behavior
[What actually happens]

## Environment
- Browser/OS:
- Version:
- User Role:

## Labels
- Type: Bug
- Priority: [High/Medium/Low]
```

## Step 4: API Configuration

### Get Your API Key
1. Go to Linear → Settings → API
2. Create Personal API Key
3. Name it: "Peeps Agentic System"
4. Copy the key (starts with `lin_api_`)

### Get Team and Workspace IDs

Run this GraphQL query in Linear's API explorer:

```graphql
query GetIds {
  viewer {
    id
    teams {
      nodes {
        id
        key
        name
      }
    }
    organization {
      id
      name
    }
  }
}
```

## Step 5: Environment Setup

Create `.env.local` in your project:

```bash
# Linear Configuration
LINEAR_API_KEY=lin_api_xxxxxxxxxxxxxxxxxxxxx
LINEAR_TEAM_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
LINEAR_WORKSPACE_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

# Label UUIDs (update after creating labels)
LABEL_AGENT_SOLO=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
LABEL_AGENT_BACKEND=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
LABEL_AGENT_FRONTEND=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
LABEL_AGENT_QUALITY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
LABEL_AGENT_OPS=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

LABEL_TDD_RED=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
LABEL_TDD_GREEN=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
LABEL_TDD_REFACTOR=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
LABEL_TDD_COMPLETE=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

# Issue States (get from your Linear workspace)
STATE_TODO=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
STATE_IN_PROGRESS=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
STATE_IN_REVIEW=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
STATE_DONE=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

## Step 6: Test the Integration

### Test Script
```javascript
// test-linear.js
const { LinearClient } = require('@linear/sdk');

async function testConnection() {
  const client = new LinearClient({
    apiKey: process.env.LINEAR_API_KEY
  });
  
  try {
    // Test: Get current user
    const me = await client.viewer;
    console.log('✅ Connected as:', me.name);
    
    // Test: Get team
    const team = await client.team(process.env.LINEAR_TEAM_ID);
    console.log('✅ Team found:', team.name);
    
    // Test: List recent issues
    const issues = await client.issues({
      first: 5,
      filter: {
        team: { id: { eq: process.env.LINEAR_TEAM_ID } }
      }
    });
    console.log('✅ Recent issues:', issues.nodes.length);
    
    // Test: Create test issue
    const testIssue = await client.issueCreate({
      teamId: process.env.LINEAR_TEAM_ID,
      title: '[TEST] Agentic System Integration',
      description: 'This is a test issue created by the Peeps Agentic System',
      labelIds: [process.env.LABEL_AGENT_SOLO]
    });
    console.log('✅ Test issue created:', testIssue.issue.identifier);
    
    // Cleanup: Archive test issue
    await client.issueArchive(testIssue.issue.id);
    console.log('✅ Test issue archived');
    
    console.log('\n🎉 Linear integration successful!');
  } catch (error) {
    console.error('❌ Error:', error.message);
  }
}

testConnection();
```

## Step 7: Webhook Configuration (Optional)

### Create Webhook for Real-time Updates
1. Go to Linear → Settings → API → Webhooks
2. Create new webhook:
   - URL: `https://your-app.com/webhooks/linear`
   - Events: Issue updates, Comment created, Label changes
   - Secret: Generate secure secret

### Webhook Handler Example
```javascript
// webhook-handler.js
const crypto = require('crypto');

function verifyLinearWebhook(payload, signature, secret) {
  const hash = crypto
    .createHmac('sha256', secret)
    .update(JSON.stringify(payload))
    .digest('hex');
  
  return hash === signature;
}

async function handleWebhook(req, res) {
  const signature = req.headers['linear-signature'];
  const isValid = verifyLinearWebhook(req.body, signature, process.env.LINEAR_WEBHOOK_SECRET);
  
  if (!isValid) {
    return res.status(401).send('Invalid signature');
  }
  
  const { action, data, type } = req.body;
  
  switch (type) {
    case 'Issue':
      await handleIssueUpdate(action, data);
      break;
    case 'Comment':
      await handleComment(action, data);
      break;
    case 'Label':
      await handleLabelChange(action, data);
      break;
  }
  
  res.status(200).send('OK');
}
```

## Common Issues and Solutions

### Issue: Labels not appearing
**Solution**: Ensure labels are created at the team level, not workspace level

### Issue: API permission errors
**Solution**: Regenerate API key with full permissions

### Issue: Automation not triggering
**Solution**: Check automation is enabled and conditions match exactly

### Issue: Duplicate issues created
**Solution**: Implement idempotency keys in issue creation

## Best Practices

1. **Use Consistent Naming**: Always prefix automated comments with emoji
2. **Track Everything**: Every action should be logged in Linear
3. **Clean Up**: Always remove test issues and unused labels
4. **Monitor Usage**: Track API rate limits and usage
5. **Backup Configuration**: Export label and state UUIDs

---

*This configuration enables full Linear integration for the Peeps Agentic Development System*