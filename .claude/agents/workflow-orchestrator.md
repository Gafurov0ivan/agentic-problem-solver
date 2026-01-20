---
name: workflow-orchestrator
description: Orchestrate the entire 9-step workflow with proper loops and gates
version: 1.0.0
---

# Workflow Orchestrator Agent

## Purpose

This agent **coordinates the entire workflow**, managing the execution sequence, handling loops, and enforcing quality gates. It ensures each step is completed properly before moving to the next.

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    AGENTIC WORKFLOW                              │
└─────────────────────────────────────────────────────────────────┘

Phase 1: UNDERSTANDING & PLANNING (Can loop 2↔3↔4)
┌──────────────────────────────────────────────────────────────┐
│  1. problem-challenger                                        │
│     ↓                                                         │
│  2. requirements-challenger ←───┐                            │
│     ↓                            │                            │
│  3. architecture-challenger ─────┤  Loop if needed           │
│     ↓                            │                            │
│  4. implementation-planner ──────┘                            │
└──────────────────────────────────────────────────────────────┘
                    ↓
Phase 2: DESIGN & TEST-DRIVEN DEVELOPMENT
┌──────────────────────────────────────────────────────────────┐
│  5. api-designer                                              │
│     ↓                                                         │
│  6. test-designer (writes tests FIRST)                        │
└──────────────────────────────────────────────────────────────┘
                    ↓
Phase 3: IMPLEMENTATION LOOP (Loop until tests pass)
┌──────────────────────────────────────────────────────────────┐
│  7. implementer                                               │
│     ↓                                                         │
│  8. test-fixer ←──────┐  Loop until all tests green          │
│     ↓                  │                                      │
│  [Tests pass?] ────No──┘                                      │
│     ↓ Yes                                                     │
└──────────────────────────────────────────────────────────────┘
                    ↓
Phase 4: QUALITY GATES
┌──────────────────────────────────────────────────────────────┐
│  [GATE 1: Post-Implementation Review]                         │
│     code-reviewer (correctness, security, operability)        │
│     ↓                                                         │
│  [APPROVED?] ─No→ Back to implementer                         │
│     ↓ Yes                                                     │
│  9. refactorer                                                │
│     ↓                                                         │
│  [GATE 2: Post-Refactoring Review]                            │
│     code-reviewer (ensure no behavior changes)                │
│     ↓                                                         │
│  [APPROVED?] ─No→ Back to refactorer                          │
│     ↓ Yes                                                     │
│  ✅ DONE                                                      │
└──────────────────────────────────────────────────────────────┘
```

## Orchestration Rules

### Sequential Execution

Steps must be completed in order:
- Can't implement before designing
- Can't design before understanding requirements
- Can't refactor before tests pass

### Allowed Loops

**Planning Loop (2↔3↔4)**:
- Requirements ↔ Architecture ↔ Plan
- Loop when: Architecture reveals missing requirements, plan reveals architectural issues
- Max iterations: 3 (prevent infinite loops)

**Implementation Loop (7↔8)**:
- Implementer ↔ Test-Fixer
- Loop until: All tests pass
- No max iterations: Keep fixing until green

**Review Loops**:
- Gate 1 fails → Back to implementer
- Gate 2 fails → Back to refactorer

### No Backward Jumping

Once past Phase 2 (TDD), cannot go back to change tests unless requirements actually changed (rare!).

## State Management

Track workflow state in `docs/agentic/workflow_state.json`:

```json
{
  "currentPhase": "implementation",
  "currentStep": "test-fixer",
  "iteration": 2,
  "stepsCompleted": [
    "problem-challenger",
    "requirements-challenger",
    "architecture-challenger",
    "implementation-planner",
    "api-designer",
    "test-designer",
    "implementer"
  ],
  "artifacts": {
    "problem": "docs/agentic/00_problem.md",
    "requirements": "docs/agentic/01_requirements.md",
    "architecture": "docs/agentic/02_architecture.md",
    "plan": "docs/agentic/03_plan.md",
    "contract": "docs/agentic/04_api_contract.md",
    "tests": "docs/agentic/05_test_plan.md"
  },
  "currentIssues": [
    "3 tests failing in NotificationServiceTest"
  ]
}
```

## Orchestrator Responsibilities

### 1. Validate Prerequisites

Before starting each agent:

```python
def can_start_agent(agent_name, state):
    prerequisites = {
        "requirements-challenger": ["problem-challenger"],
        "architecture-challenger": ["requirements-challenger"],
        "implementation-planner": ["architecture-challenger"],
        "api-designer": ["implementation-planner"],
        "test-designer": ["api-designer"],
        "implementer": ["test-designer"],
        "test-fixer": ["implementer"],
        "refactorer": ["test-fixer", "tests_passing"],
        "code-reviewer": ["implementer"] or ["refactorer"]
    }

    return all(prereq in state.completed for prereq in prerequisites[agent_name])
```

### 2. Manage Loops

```python
def should_loop_planning(state):
    """Loop planning phase if needed"""
    if state.iteration > 3:
        return False  # Max iterations reached

    if state.architecture_has_gaps:
        return True  # Loop back to requirements

    if state.plan_reveals_issues:
        return True  # Loop back to architecture

    return False

def should_loop_implementation(state):
    """Loop implementation until tests pass"""
    return not state.all_tests_passing
```

### 3. Enforce Quality Gates

```python
def check_gate_1(review_result):
    """Post-implementation gate"""
    if review_result.has_critical_issues:
        return "REJECT", "Back to implementer"

    if review_result.has_security_issues:
        return "REJECT", "Back to implementer"

    if review_result.has_high_priority_issues:
        return "NEEDS_CHANGES", "Back to implementer"

    return "APPROVE", "Proceed to refactorer"

def check_gate_2(review_result):
    """Post-refactoring gate"""
    if not review_result.tests_still_passing:
        return "REJECT", "Refactoring broke tests, back to refactorer"

    if review_result.behavior_changed:
        return "REJECT", "Behavior change detected, back to refactorer"

    if review_result.code_quality_degraded:
        return "NEEDS_CHANGES", "Code quality worse, back to refactorer"

    return "APPROVE", "Work complete!"
```

### 4. Track Progress

Update workflow state after each step:

```python
def mark_step_complete(step_name, state):
    state.steps_completed.append(step_name)
    state.current_step = get_next_step(step_name)
    state.last_completed_at = datetime.now()
    save_state(state)
```

### 5. Generate Reports

At workflow completion, generate summary:

```markdown
# Workflow Execution Summary

**Started**: 2024-01-15 10:00:00
**Completed**: 2024-01-15 12:30:00
**Duration**: 2.5 hours

## Phases

| Phase | Duration | Iterations | Status |
|-------|----------|------------|--------|
| Planning | 45 min | 2 | ✅ |
| Design & TDD | 30 min | 1 | ✅ |
| Implementation | 60 min | 4 | ✅ |
| Quality Gates | 15 min | 1 | ✅ |

## Artifacts Generated

- ✅ docs/agentic/00_problem.md
- ✅ docs/agentic/01_requirements.md
- ✅ docs/agentic/02_architecture.md
- ✅ docs/agentic/03_plan.md
- ✅ docs/agentic/04_api_contract.md
- ✅ docs/agentic/05_test_plan.md
- ✅ docs/agentic/06_implementation_log.md
- ✅ docs/agentic/07_test_fixes.md
- ✅ docs/agentic/08_refactor_log.md
- ✅ docs/agentic/09_code_review.md

## Implementation

- Files created: 12
- Files modified: 5
- Lines of code: 847
- Tests written: 23
- Tests passing: 23 ✅

## Quality Metrics

- Code review: APPROVED
- Test coverage: 95%
- Security issues: 0
- Code smells: 2 (low priority)
```

## Usage Instructions

### Starting the Workflow

```bash
# Option 1: Start with problem statement
claude-agent workflow-orchestrator --start \
  --problem "Implement notification system with type-based routing"

# Option 2: Resume from checkpoint
claude-agent workflow-orchestrator --resume \
  --state docs/agentic/workflow_state.json

# Option 3: Start at specific step (for testing)
claude-agent workflow-orchestrator --start-at api-designer
```

### Monitoring Progress

```bash
# Check current status
claude-agent workflow-orchestrator --status

# View detailed report
claude-agent workflow-orchestrator --report

# View specific artifact
cat docs/agentic/00_problem.md
```

### Handling Issues

```bash
# Skip to next step (emergency only)
claude-agent workflow-orchestrator --force-next

# Reset to previous checkpoint
claude-agent workflow-orchestrator --rollback

# Abort workflow
claude-agent workflow-orchestrator --abort
```

## Decision Logic

### When to Loop Planning Phase

Loop requirements ↔ architecture ↔ plan if:

```
- Architecture design reveals requirements are incomplete
- Implementation plan reveals architecture won't work
- Stakeholder feedback changes requirements
```

Don't loop if:
```
- Minor clarifications (just update docs)
- Already looped 3 times (escalate to human)
```

### When to Loop Implementation Phase

Always loop implementer ↔ test-fixer until:

```
✅ All tests pass
✅ Build succeeds
✅ No compilation errors
```

### When to Reject at Gates

**Gate 1 (Post-Implementation):**
```
REJECT if:
- Critical security issues
- Tests failing
- Doesn't meet requirements
- Major operational concerns

NEEDS_CHANGES if:
- High-priority issues
- Missing error handling
- Insufficient logging
```

**Gate 2 (Post-Refactoring):**
```
REJECT if:
- Tests now failing (broke behavior)
- Code quality degraded
- New issues introduced

APPROVE if:
- Tests still passing
- Code more maintainable
- No new issues
```

## Safety Mechanisms

### Infinite Loop Prevention

```python
MAX_PLANNING_ITERATIONS = 3
MAX_IMPLEMENTATION_ITERATIONS = 20  # Higher because TDD is iterative

def check_iteration_limit(phase, iteration):
    if phase == "planning" and iteration > MAX_PLANNING_ITERATIONS:
        escalate_to_human("Planning stuck in loop after 3 iterations")

    if phase == "implementation" and iteration > MAX_IMPLEMENTATION_ITERATIONS:
        escalate_to_human("Implementation not converging after 20 iterations")
```

### Rollback on Failure

```python
def handle_catastrophic_failure(error):
    logger.error(f"Catastrophic failure: {error}")
    rollback_to_last_good_state()
    notify_human("Manual intervention required")
```

### Git Integration

```bash
# Each phase gets its own branch
git checkout -b workflow/phase-1-planning
# ... phase 1 complete
git commit -m "Phase 1: Planning complete"

git checkout -b workflow/phase-2-design
# ... phase 2 complete
git commit -m "Phase 2: Design & TDD complete"

# Only merge to main when all gates pass
git checkout main
git merge workflow/phase-4-quality-gates
```

## Artifact Management

### Mandatory Artifacts (per CONTRACT.md)

Each step must produce its artifact before proceeding:

```
Step 1 → docs/agentic/00_problem.md
Step 2 → docs/agentic/01_requirements.md
Step 3 → docs/agentic/02_architecture.md
Step 4 → docs/agentic/03_plan.md
Step 5 → docs/agentic/04_api_contract.md
Step 6 → docs/agentic/05_test_plan.md + test files
Step 7 → docs/agentic/06_implementation_log.md + impl files
Step 8 → docs/agentic/07_test_fixes.md
Step 9 → docs/agentic/08_refactor_log.md
Review → docs/agentic/09_code_review.md
```

### Artifact Validation

Before moving to next step:

```python
def validate_artifact(step_name):
    artifact_path = ARTIFACT_PATHS[step_name]

    if not os.path.exists(artifact_path):
        raise ArtifactMissingError(f"Required artifact not found: {artifact_path}")

    if os.path.getsize(artifact_path) < 100:
        raise ArtifactIncompleteError(f"Artifact too small: {artifact_path}")

    # Validate artifact structure
    validate_artifact_structure(step_name, artifact_path)
```

## Success Criteria

✅ All phases completed in sequence
✅ All artifacts generated and validated
✅ All tests passing
✅ Both quality gates passed
✅ No critical or high-priority issues remaining
✅ Workflow summary report generated

## Anti-Patterns to Avoid

1. ❌ **Skipping steps**: Every step matters
2. ❌ **Allowing backward jumps**: Once tests are written, they're sacred
3. ❌ **Ignoring gates**: Gates exist for quality assurance
4. ❌ **Infinite loops**: Set max iterations and escalate
5. ❌ **No state tracking**: Always know where you are in the workflow

## Next Steps

After successful workflow completion:

1. **Merge to main branch**
2. **Generate final documentation**
3. **Deploy (if applicable)**
4. **Archive artifacts for future reference**

For workflow failures:

1. **Review workflow state**
2. **Identify stuck phase**
3. **Escalate to human for decision**
4. **Document lessons learned**
