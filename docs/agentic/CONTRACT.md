# Workflow Contracts

## What Each Step Must Produce

| Step | Agent | Output File | Must Have |
|------|-------|-------------|-----------|
| 1 | problem-challenger | `00_problem.md` | Problem statement, context, edge cases, recommendation |
| 2 | requirements-challenger | `01_requirements.md` | Functional & non-functional requirements, acceptance criteria |
| 3 | architecture-challenger | `02_architecture.md` | 2-3 alternatives with pros/cons, recommendation |
| 4 | implementation-planner | `03_plan.md` | Tasks, dependencies, risks |
| 5 | api-designer | `04_api_contract.md` | Endpoints, DTOs, interfaces, validation rules |
| 6 | test-designer | `05_test_plan.md` + tests | Test strategy, test files (FAILING) |
| 7 | implementer | `06_implementation_log.md` | Implementation notes, files changed |
| 8 | test-fixer | `07_test_fixes.md` | Failures fixed, tests PASSING |
| 9 | refactorer | `08_refactor_log.md` | Refactorings applied, tests still passing |
| Review | code-reviewer | `09_code_review.md` | Issues by priority, decision |

## Validation Rules

Before moving to next step, check:

1. **File exists** at expected path
2. **Not empty** (> 100 bytes)
3. **Has required sections** (listed above)
4. **Prerequisites met** (previous steps done)

## Loop Rules

**Planning Loop (2↔3↔4)**:
- Can loop up to 3 times
- Loop if: architecture reveals missing requirements, plan reveals architectural issues

**Implementation Loop (7↔8)**:
- Loop until tests pass
- No max iterations

**Review Loops**:
- Gate 1 fails → back to implementer
- Gate 2 fails → back to refactorer

## Artifact Immutability

Once test-designer completes (step 6):
- **Tests are locked** - don't change them
- Only change if requirements actually changed (needs approval)

## Quality Gates

**Gate 1 (Post-Implementation)**:
- All tests passing?
- No critical security issues?
- Meets requirements?
→ APPROVE: proceed to refactorer
→ REJECT: back to implementer

**Gate 2 (Post-Refactoring)**:
- Tests still passing?
- No behavior changes?
- Code quality improved?
→ APPROVE: done!
→ REJECT: back to refactorer

## Escalation Triggers

Escalate to human if:
- Planning loops > 3 times
- Implementation loops > 20 times
- Critical security issue found
- Tests impossible to make pass
- Both gates rejected twice

## State File Format

`workflow_state.json`:
```json
{
  "currentPhase": "implementation",
  "currentStep": "test-fixer",
  "iteration": 2,
  "stepsCompleted": ["problem-challenger", "..."],
  "testsStatus": {
    "total": 23,
    "passing": 20,
    "failing": 3
  },
  "qualityGates": {
    "gate1": "PENDING",
    "gate2": "PENDING"
  }
}
```

---

This contract ensures consistency and prevents skipped steps.