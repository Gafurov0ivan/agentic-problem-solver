# Agentic Problem Solver

A systematic 9-step workflow for solving software engineering problems using AI agents. Built from 129 real development sessions.

## Quick Start

```bash
# In Claude Code, just say:
"Use workflow-orchestrator to implement: [your feature]"

# Or use individual agents:
"Use problem-challenger to analyze this codebase"
```

## What This Does

Takes you from problem to production-ready code in 9 steps:

```
1. Understand the problem
2. Clarify requirements
3. Design architecture
4. Plan implementation
5. Define APIs/interfaces
6. Write tests FIRST ← (TDD)
7. Implement code
8. Fix until tests pass
9. Refactor for quality

+ Code review after steps 8 and 9
```

## Key Rules

**Tests Are Sacred**: Write tests before code. Never change tests to make them pass.

**Two Quality Gates**: Code gets reviewed after implementation and after refactoring.

**Can Loop**: Planning phase (2-4) and implementation phase (7-8) can loop until right.

**Safety First**: Secrets are blocked. Destructive commands need confirmation.

## Directory Layout

```
.claude/agents/           11 AI agents (don't edit these)
docs/agentic/            Workflow outputs appear here
agentic_workflow/        Real examples from 129 sessions
```

## How It Works

### Full Workflow

```bash
"Implement notification system with user preferences"
```

The orchestrator runs all 9 steps automatically:
- Analyzes the problem
- Clarifies requirements (asks you questions)
- Proposes 2-3 architecture options
- Creates implementation plan
- Defines API contracts
- Writes tests (they'll fail - that's correct!)
- Implements code to pass tests
- Fixes any failures
- Reviews code (Gate 1)
- Refactors for quality
- Reviews again (Gate 2)
- Done!

### Individual Agents

```bash
"Use requirements-challenger to review these requirements"
"Use code-reviewer to check for security issues"
"Use test-designer to write tests for this API"
```

### Resume from Checkpoint

```bash
"Resume the workflow from yesterday"
```

State is saved in `docs/agentic/workflow_state.json`.

## Real Examples (from actual sessions)

### Challenge Complexity
```
"The validation looks too complex for a home coding challenge.
Make it simple but still works."
```
→ Always ask: is this the simplest thing that could work?

### Build Must Work Fresh
```
"./gradlew build fails when I clone the project.
Fix it so reviewers can run it immediately."
```
→ Always test from a fresh clone.

### Specific Test Assertions
```
"Check specific error messages, not just 'contains'"
```
→ Precise assertions catch more bugs.

See `agentic_workflow/` for 129 more examples organized by workflow step.

## Configuration

Edit `.claude/settings.json` to:
- Add blocked file paths (secrets, credentials)
- Change max iteration limits
- Adjust security checks
- Configure git behavior

## Common Use Cases

**New Feature**: Run full workflow from start to finish.

**Code Review**: Use `code-reviewer` agent directly.

**Refactoring**: Use `refactorer` agent on existing code.

**Architecture Decision**: Use `architecture-challenger` to compare options.

**Test Writing**: Use `test-designer` to create test suite.

## What Gets Created

Every workflow execution creates artifacts in `docs/agentic/`:

```
00_problem.md              Problem analysis
01_requirements.md         Clarified requirements
02_architecture.md         Design decisions
03_plan.md                 Implementation plan
04_api_contract.md         API/interface definitions
05_test_plan.md            Test strategy + test files
06_implementation_log.md   Implementation notes
07_test_fixes.md           Bug fixes applied
08_refactor_log.md         Refactorings done
09_code_review.md          Review results
workflow_state.json        Current progress
```

These documents track everything and let you resume later.

## Philosophy

> "Make it work, make it right, make it fast — in that order."

1. **Make it work**: Write tests, make them pass (TDD)
2. **Make it right**: Code review + refactor
3. **Make it fast**: Only if needed (measure first)

## Troubleshooting

**Workflow stuck?** Check `workflow_state.json` - may need manual decision.

**Tests won't pass?** Use `test-fixer` agent. Remember: fix code, not tests.

**Agent not found?** Make sure you're in the project directory.

## Built From Real Work

This system was extracted from:
- 129 actual development prompts
- Sessions from 2025-12 to 2026-01
- Real problems: home tasks, production features, code reviews
- Real patterns that actually worked

---

**Status**: Production ready. Drop into any project and use immediately.

For detailed agent documentation, see `.claude/agents/*.md`.