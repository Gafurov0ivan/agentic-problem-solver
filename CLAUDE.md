# Claude Code Project Memory

## Project Context

This is an **agentic workflow system** with 11 specialized agents that guide software development from problem to production-ready code using Test-Driven Development.

## Critical Rules to Remember

### 1. Tests Are Sacred
Once tests are written and approved:
- **NEVER change tests to make them pass**
- **ALWAYS fix the implementation**
- Only change tests if requirements actually changed (rare)

### 2. The 9-Step Flow
```
1. problem-challenger → 2. requirements-challenger → 3. architecture-challenger
→ 4. implementation-planner → 5. api-designer → 6. test-designer
→ 7. implementer → 8. test-fixer → 9. refactorer

Quality gates: code-reviewer runs after step 8 and after step 9
```

### 3. Allowed Loops
- **Planning loop** (steps 2-4): Max 3 iterations
- **Implementation loop** (steps 7-8): Until tests pass
- **Review loops**: If gates fail, go back to fix

### 4. Safety
Blocked paths (never read/write):
- `.env*`, `*secret*`, `*password*`, `*credential*`, `*token*`
- `id_rsa*`, `*.pem`, `*.key`, `*.pfx`
- `.aws/credentials`, `.gcp/credentials`

### 5. Artifacts
Each step outputs to `docs/agentic/`:
```
00_problem.md → 01_requirements.md → 02_architecture.md → 03_plan.md
→ 04_api_contract.md → 05_test_plan.md → 06_implementation_log.md
→ 07_test_fixes.md → 08_refactor_log.md → 09_code_review.md
```

## Available Agents

Located in `.claude/agents/`:

| Agent | When to Use |
|-------|-------------|
| workflow-orchestrator | Full problem → solution workflow |
| problem-challenger | Understand & challenge problem |
| requirements-challenger | Clarify requirements |
| architecture-challenger | Design with alternatives |
| implementation-planner | Break down into tasks |
| api-designer | Define interfaces first |
| test-designer | Write tests (TDD) |
| implementer | Write implementation |
| test-fixer | Fix failing tests |
| refactorer | Improve code quality |
| code-reviewer | Quality gates |

## Usage Patterns

```bash
# Full workflow
"Use workflow-orchestrator to implement: [feature]"

# Individual agent
"Use [agent-name] to [task]"

# Resume
"Resume workflow from workflow_state.json"
```

## Key Patterns from Real Sessions

**Challenge Complexity**: "Is this the simplest thing that could work?"

**Specific Assertions**: Use exact error messages, not `contains()`

**Fresh Clone Test**: Build must work on `git clone` without manual steps

**Naming Consistency**: Fix inconsistent naming during refactoring

**Test Infrastructure**: Use shared containers, transaction rollback for speed

## State Tracking

Current workflow state: `docs/agentic/workflow_state.json`

Contains:
- Current phase and step
- Iteration count
- Tests status (passing/failing)
- Quality gate results

## Troubleshooting

**Workflow loops forever**: Check iteration count, may need manual decision

**Tests won't pass**: Fix implementation, not tests

**Agent not found**: Verify `.claude/agents/[name].md` exists with YAML frontmatter

---

Remember: This system enforces TDD and quality gates. Tests define requirements. Implementation satisfies tests. Refactoring improves code.