# Artifact Templates

Quick reference for what each workflow step should output.

## General Format

```markdown
# Step N: [Title]

**Date**: YYYY-MM-DD
**Status**: DRAFT | COMPLETE

---

[Required sections below]

---

**Next Step**: [next-agent-name]
```

## Step 1: Problem Analysis

File: `00_problem.md`

```markdown
## Problem Statement
[What needs to be solved?]

## Context
[What exists today? Why does this problem exist?]

## Investigation Findings
[What was discovered in the codebase]

## Assumptions
1. [Assumption 1]
2. [Assumption 2]

## Edge Cases
1. [Edge case and why it matters]

## Questions
1. [What needs clarification?]

## Recommendation
[Proceed? Concerns?]
```

## Step 2: Requirements

File: `01_requirements.md`

```markdown
## Functional Requirements

### FR-1: [Name]
**Priority**: CRITICAL | HIGH | MEDIUM | LOW
**Acceptance Criteria**:
- [ ] GIVEN [context] WHEN [action] THEN [outcome]

## Non-Functional Requirements
[Performance, security, usability requirements]

## Edge Cases
[Boundary conditions and error scenarios]

## Out of Scope
[What we're NOT doing]
```

## Step 3: Architecture

File: `02_architecture.md`

```markdown
## Proposed Architecture
[High-level design, components, data flow]

## Alternative 1: [Name]
**Pros**: [...]
**Cons**: [...]

## Alternative 2: [Name]
**Pros**: [...]
**Cons**: [...]

## Recommended Approach
**Choice**: [Which one]
**Rationale**: [Why]
**Trade-offs**: [What we're accepting]

## Key Decisions
[Important decisions made and why]
```

## Step 4: Implementation Plan

File: `03_plan.md`

```markdown
## Phases
1. Infrastructure/Setup
2. Data Layer
3. Business Logic
4. API Layer
5. Tests

## Task Breakdown

### Phase 1: [Name]

#### Task 1.1: [Specific Task]
**Priority**: CRITICAL | HIGH | MEDIUM | LOW
**Depends on**: [Other tasks]
**Files**: [Files to create/modify]
**Steps**:
1. [Step 1]
2. [Step 2]
**Success**: [How to know it's done]

## Risks
1. **[Risk]**: [Impact and mitigation]
```

## Step 5: API Contract

File: `04_api_contract.md`

```markdown
## API Endpoints

### POST /api/resource
**Request**:
```json
{
  "field": "type (validation rules)"
}
```

**Response 200**:
```json
{
  "result": "value"
}
```

**Response 400**:
```json
{
  "error": "ERROR_CODE",
  "message": "Specific error message"
}
```

## DTOs
```kotlin
data class RequestDTO(
    @field:NotNull
    val field: Type
)
```

## Service Interfaces
```kotlin
interface Service {
    fun method(params): Result
}
```

## Validation Rules
| Field | Rules |
|-------|-------|
| field | Required, [constraints] |
```

## Step 6: Test Plan

File: `05_test_plan.md` + actual test files

```markdown
## Test Strategy
- Integration tests: [count] tests
- Unit tests: [count] tests

## Integration Tests

### Test: should [behavior] when [condition]
**Given**: [Setup]
**When**: [Action]
**Then**: [Expected result]

## Unit Tests

### Test: should [behavior] when [condition]
[Same format]

## Expected Result
- ✅ Tests compile
- ❌ Tests FAIL (no implementation yet) ← Correct!
```

## Step 7: Implementation Log

File: `06_implementation_log.md`

```markdown
## Files Created
- path/to/file1
- path/to/file2

## Files Modified
- path/to/file3

## Implementation Decisions
1. **[Decision]**: [Rationale]

## Challenges
1. **[Challenge]**: [How solved]

## Patterns Used
[Which patterns from existing codebase]
```

## Step 8: Test Fixes

File: `07_test_fixes.md`

```markdown
## Test Failures

### Failure 1: [Test name]
**Error**: [What failed]
**Root Cause**: [Why it failed]
**Fix**: [What was changed in implementation]
**Verified**: ✅ Tests now pass

### Failure 2: [Test name]
[Same format]

## Final Result
- Total tests: [count]
- Passing: [count] ✅
- Failing: 0
```

## Step 9: Refactor Log

File: `08_refactor_log.md`

```markdown
## Refactorings Applied

### 1. [Refactoring Name]
**Before**: [Code snippet or description]
**After**: [Code snippet or description]
**Reason**: [Why this improves code]
**Tests**: ✅ Still passing

### 2. [Refactoring Name]
[Same format]

## Verification
- ✅ All tests still pass
- ✅ No behavior changes
- ✅ Code quality improved
```

## Code Review Report

File: `09_code_review.md`

```markdown
# Code Review

**Date**: YYYY-MM-DD
**Review**: Gate 1 | Gate 2

## Assessment
APPROVE | NEEDS_CHANGES | REJECT

## Critical Issues
[Must fix before proceeding]

## High Priority Issues
[Should fix]

## Medium/Low Priority
[Consider fixing or document]

## Positive Observations
[What was done well]

## Decision
[Approve / Send back to [agent]]
```

---

Keep templates simple. Focus on content, not formatting.