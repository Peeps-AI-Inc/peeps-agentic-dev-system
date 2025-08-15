# TDD Methodology

*Part of the Peeps Agentic Development System*  
*Copyright © 2025 Peeps Labs, Inc. • Licensed under MIT*

## Overview

Test-Driven Development (TDD) is not just a feature of the Peeps Agentic Development System - it's a core architectural principle. Every line of code written by the system follows the strict Red-Green-Refactor cycle, ensuring quality, maintainability, and correctness from the ground up.

## The Red-Green-Refactor Cycle

### The Sacred Trinity of TDD

```
     ┌─────────────┐
     │     RED     │
     │ Write Test  │
     │   (Fails)   │
     └──────┬──────┘
            │
            ▼
     ┌─────────────┐
     │    GREEN    │
     │ Write Code  │
     │   (Passes)  │
     └──────┬──────┘
            │
            ▼
     ┌─────────────┐
     │  REFACTOR   │
     │   Improve   │
     │  (Still Pass)│
     └──────┬──────┘
            │
            ▼
        [Repeat]
```

### Phase Definitions

#### RED Phase - Define the Requirement
**What happens:**
- Write a test that defines desired behavior
- Test must fail (no implementation exists)
- Test failure confirms test is valid
- Requirement is now executable

**Example:**
```javascript
// RED: Test written, will fail
describe('Authentication', () => {
  it('should hash passwords before storage', async () => {
    const password = 'myPassword123';
    const hashed = await hashPassword(password);
    
    expect(hashed).not.toBe(password);
    expect(hashed).toMatch(/^\$2[aby]\$\d{2}\$/); // bcrypt format
  });
});
```

#### GREEN Phase - Make It Work
**What happens:**
- Write minimal code to pass the test
- Focus on functionality, not optimization
- All tests must pass
- No new functionality beyond test requirements

**Example:**
```javascript
// GREEN: Minimal implementation to pass
import bcrypt from 'bcrypt';

async function hashPassword(password) {
  return bcrypt.hash(password, 10);
}
```

#### REFACTOR Phase - Make It Better
**What happens:**
- Improve code structure and readability
- Optimize performance if needed
- Remove duplication
- Tests must still pass

**Example:**
```javascript
// REFACTOR: Improved implementation
import bcrypt from 'bcrypt';

const SALT_ROUNDS = parseInt(process.env.BCRYPT_ROUNDS) || 10;

async function hashPassword(password) {
  if (!password || password.length < 8) {
    throw new Error('Password must be at least 8 characters');
  }
  
  return bcrypt.hash(password, SALT_ROUNDS);
}
```

## Linear Integration for TDD Tracking

### TDD Status Labels

The system automatically updates Linear labels to track TDD progress:

```
Issue: PEE-123 "Add user authentication"

Timeline:
09:00 - Label: "TDD: Red" - Writing authentication tests
09:30 - Label: "TDD: Green" - Implementing auth logic
10:15 - Label: "TDD: Refactor" - Optimizing code structure
10:45 - Label: "TDD: Complete" - All tests passing, code clean
```

### Automated Label Management

```javascript
async function updateTDDStatus(issueId, phase) {
  const labels = {
    RED: 'a6bfb5a8-28f7-4094-806d-26b2d70eabb3',
    GREEN: '1ab9bb90-6cef-4de1-a69e-a8c41586c52f',
    REFACTOR: '20c7a639-79c0-451e-87fb-3ae203c8a3d7',
    COMPLETE: '04b4e9a3-28ce-4488-83eb-7fe108a8a7ca'
  };
  
  await linearClient.updateIssue(issueId, {
    labelIds: [labels[phase]]
  });
  
  await linearClient.createComment(issueId, {
    body: `TDD Phase: ${phase} - ${new Date().toISOString()}`
  });
}
```

## Enforcement Mechanisms

### 1. Pre-Implementation Block

The system prevents writing implementation code before tests:

```javascript
function enforceTestFirst(fileChanges) {
  const hasImplementation = fileChanges.some(f => 
    !f.path.includes('.test.') && !f.path.includes('.spec.')
  );
  
  const hasTests = fileChanges.some(f => 
    f.path.includes('.test.') || f.path.includes('.spec.')
  );
  
  if (hasImplementation && !hasTests) {
    throw new Error('TDD Violation: Tests must be written first');
  }
}
```

### 2. Coverage Requirements

Minimum coverage thresholds are enforced:

```javascript
// jest.config.js
module.exports = {
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  },
  coveragePathIgnorePatterns: [
    '/node_modules/',
    '/test/'
  ]
};
```

### 3. Commit Hooks

Pre-commit hooks ensure TDD compliance:

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Check for tests
if ! git diff --cached --name-only | grep -E '\.(test|spec)\.[jt]sx?$'; then
  echo "❌ TDD Violation: No tests in commit"
  exit 1
fi

# Run tests
npm test || {
  echo "❌ Tests must pass before committing"
  exit 1
}

# Check coverage
npm run test:coverage || {
  echo "❌ Coverage requirements not met"
  exit 1
}
```

### 4. Linear Gates

Work cannot progress without TDD compliance:

```javascript
async function checkTDDCompliance(issueId) {
  const issue = await linearClient.getIssue(issueId);
  const labels = issue.labels.map(l => l.name);
  
  // Must have completed TDD cycle
  if (!labels.includes('TDD: Complete')) {
    throw new Error('Cannot close issue without completing TDD cycle');
  }
  
  // Must have test coverage comment
  const comments = await linearClient.getComments(issueId);
  const hasCoverage = comments.some(c => 
    c.body.includes('Coverage:') && 
    parseInt(c.body.match(/Coverage: (\d+)%/)[1]) >= 80
  );
  
  if (!hasCoverage) {
    throw new Error('Coverage report required in comments');
  }
}
```

## Agent-Specific TDD Strategies

### Backend Agent TDD
Focus on API contracts and business logic:

```javascript
// RED: API endpoint test
describe('POST /api/users', () => {
  it('should create user with valid data', async () => {
    const response = await request(app)
      .post('/api/users')
      .send({ email: 'test@example.com', password: 'Test123!' });
    
    expect(response.status).toBe(201);
    expect(response.body).toHaveProperty('id');
    expect(response.body.email).toBe('test@example.com');
  });
});
```

### Frontend Agent TDD
Focus on component behavior and user interactions:

```javascript
// RED: Component test
describe('LoginForm', () => {
  it('should disable submit button when form is invalid', () => {
    const { getByRole } = render(<LoginForm />);
    const submitButton = getByRole('button', { name: /login/i });
    
    expect(submitButton).toBeDisabled();
  });
});
```

### Quality Agent TDD
Focus on integration and end-to-end scenarios:

```javascript
// RED: E2E test
describe('User Registration Flow', () => {
  it('should complete full registration process', async () => {
    await page.goto('/register');
    await page.fill('[name="email"]', 'new@example.com');
    await page.fill('[name="password"]', 'SecurePass123!');
    await page.click('button[type="submit"]');
    
    await expect(page).toHaveURL('/dashboard');
    await expect(page.locator('.welcome')).toContainText('Welcome');
  });
});
```

## TDD Patterns and Anti-Patterns

### Good Patterns ✅

#### Test One Thing
```javascript
// GOOD: Single responsibility
it('should validate email format', () => {
  expect(isValidEmail('test@example.com')).toBe(true);
  expect(isValidEmail('invalid')).toBe(false);
});
```

#### Descriptive Test Names
```javascript
// GOOD: Clear intent
it('should return 404 when user does not exist', async () => {
  // test implementation
});
```

#### Arrange-Act-Assert
```javascript
it('should calculate discount correctly', () => {
  // Arrange
  const cart = { total: 100, coupon: 'SAVE20' };
  
  // Act
  const discounted = applyDiscount(cart);
  
  // Assert
  expect(discounted).toBe(80);
});
```

### Anti-Patterns ❌

#### Testing Implementation Details
```javascript
// BAD: Testing internals
it('should call internal method', () => {
  const spy = jest.spyOn(obj, '_privateMethod');
  obj.publicMethod();
  expect(spy).toHaveBeenCalled();
});
```

#### Overly Complex Tests
```javascript
// BAD: Too much in one test
it('should do everything', () => {
  // 50 lines of test code
  // Multiple responsibilities
  // Hard to understand failures
});
```

#### Skipping RED Phase
```javascript
// BAD: Writing implementation first
function add(a, b) {
  return a + b; // Implementation before test
}

// Test written after - might miss edge cases
it('should add numbers', () => {
  expect(add(1, 2)).toBe(3);
});
```

## Coverage Strategies

### Line Coverage vs Behavior Coverage

**Line Coverage (Quantitative):**
```javascript
function processUser(user) {
  if (user.age >= 18) {  // Line covered ✓
    user.status = 'adult'; // Line covered ✓
  } else {
    user.status = 'minor'; // Line covered ✓
  }
  return user; // Line covered ✓
}
// 100% line coverage ✓
```

**Behavior Coverage (Qualitative):**
```javascript
describe('processUser', () => {
  it('should mark adults correctly', () => {
    expect(processUser({ age: 18 }).status).toBe('adult');
    expect(processUser({ age: 25 }).status).toBe('adult');
  });
  
  it('should mark minors correctly', () => {
    expect(processUser({ age: 17 }).status).toBe('minor');
    expect(processUser({ age: 0 }).status).toBe('minor');
  });
  
  it('should handle edge cases', () => {
    expect(processUser({ age: -1 }).status).toBe('minor');
    expect(processUser({ age: 150 }).status).toBe('adult');
  });
});
// Comprehensive behavior coverage ✓
```

### Strategic Test Coverage

Focus testing effort where it matters most:

```
High Value + High Risk = Maximum Testing
High Value + Low Risk = Comprehensive Testing  
Low Value + High Risk = Targeted Testing
Low Value + Low Risk = Basic Testing
```

## TDD Metrics and Monitoring

### Key Metrics

```javascript
const tddMetrics = {
  // Cycle Metrics
  averageCycleTime: '45 minutes',
  cyclesPerDay: 12,
  
  // Phase Distribution
  timeInRed: '30%',
  timeInGreen: '40%',
  timeInRefactor: '30%',
  
  // Quality Metrics
  coverageAverage: 87,
  testFailureRate: 0.02,
  defectEscapeRate: 0.001,
  
  // Compliance
  tddComplianceRate: 0.98,
  violationsPerWeek: 2
};
```

### Dashboard Integration

Real-time TDD metrics in `/peeps-status`:

```
TDD METRICS (Last 7 Days)
========================
Cycles Completed: 84
Average Cycle Time: 42 min
Coverage Trend: ↑ 85% → 87%

Current Phase Distribution:
RED:      ████░░░░░░ 40%
GREEN:    █████░░░░░ 50%
REFACTOR: ██░░░░░░░░ 10%

Compliance Score: 96/100
- Test-first: ✓ 98%
- Coverage: ✓ 87%
- Refactoring: ✓ 92%
```

## TDD in Production Incidents

### Regression Test Creation

When bugs are found in production:

```javascript
// 1. RED: Write test that reproduces the bug
it('should handle null user gracefully', () => {
  expect(() => processUser(null)).not.toThrow();
  expect(processUser(null)).toEqual({ status: 'unknown' });
});

// 2. GREEN: Fix the bug
function processUser(user) {
  if (!user) return { status: 'unknown' };
  // ... rest of implementation
}

// 3. REFACTOR: Improve error handling
function processUser(user) {
  const safeUser = user || {};
  const age = safeUser.age || 0;
  // ... improved implementation
}
```

## TDD Learning and Improvement

### Continuous Learning Loop

```
Write Test → Run Test → See Failure → Understand Gap
     ↑                                      ↓
     └──── Learn from Pattern ←── Implement Solution
```

### TDD Retrospectives

Regular reviews of TDD practices:

1. **What patterns emerged?**
   - Common test structures
   - Repeated refactoring needs
   - Coverage gaps

2. **What violations occurred?**
   - Why did they happen?
   - How to prevent them?
   - Process improvements needed?

3. **What metrics improved?**
   - Defect rates
   - Development velocity
   - Code quality scores

## Advanced TDD Techniques

### Property-Based Testing
```javascript
// Test properties, not specific cases
describe('sort function', () => {
  it('should maintain array length', () => {
    fc.assert(
      fc.property(fc.array(fc.integer()), (arr) => {
        expect(sort(arr).length).toBe(arr.length);
      })
    );
  });
});
```

### Mutation Testing
```javascript
// Ensure tests actually catch bugs
// Stryker mutates code, tests must fail
module.exports = {
  mutator: 'javascript',
  testRunner: 'jest',
  thresholds: { high: 80, low: 60, break: 50 }
};
```

### Contract Testing
```javascript
// Define contracts between services
describe('User Service Contract', () => {
  it('should fulfill user creation contract', async () => {
    const contract = {
      input: { email: 'string', password: 'string' },
      output: { id: 'string', email: 'string', createdAt: 'date' }
    };
    
    await verifyContract('user-service', contract);
  });
});
```

---

*Next: [Multi-Agent Coordination](./05-MULTI_AGENT_COORDINATION.md) - Learn about agent orchestration*