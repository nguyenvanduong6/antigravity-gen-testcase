---
name: testcase-generator
description: Design a complete test strategy that identifies what to test, at which level (unit/integration/e2e/regression), and why. This ensures efficient test coverage without redundancy while maintaining appropriate test boundaries.
---

# Testcase Generator

Design a complete test strategy that identifies what to test, at which level (unit/integration/e2e/regression), and why. This ensures efficient test coverage without redundancy while maintaining appropriate test boundaries.

## When to use this skill

- Use this when workflows trigger `create-manual-test`

## How to use it

### 1. Analyze Story Requirements

Break down each acceptance criterion into testable scenarios. For each AC:

- Identify the core functionality to test
- Determine data variations needed
- Consider error conditions
- Note edge cases

### 2. Apply Test Level Framework

Quick rules:

- **Unit**: Pure logic, algorithms, calculations
- **Integration**: Component interactions, DB operations
- **E2E**: Critical user journeys, compliance
- **Regression**: Test cases that need to be run again after code changes

### 3. Assign Priorities

Quick priority assignment:

- **P0**: Revenue-critical, security, compliance
- **P1**: Core user journeys, frequently used
- **P2**: Secondary features, admin functions
- **P3**: Nice-to-have, rarely used

### 4. Design Test Cases

**Reference:** Load `.agent/skills/testcase-generator/references/manual.csv` for test case templates

For each identified test need, create:

```yaml
test_case:
  Main Category: 'Main Category'
  Sub Category: 'Sub Category'
  Pre-conditions: 'Prepare test data, what screen to open, setup, etc.'
  Steps to Perform (include Data test): 'Steps to perform and step verification. step 1, step 2, etc.'
  Expected Results: 'Expected results for the testing or verification steps'
```

### 5. Validate Coverage

Ensure:

- Every AC has at least one test
- No duplicate coverage across levels
- Critical paths have multiple levels
- Risk mitigations are addressed