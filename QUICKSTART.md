# Quick Start Guide

## 30 Second Start

```bash
# In Claude Code
"Use workflow-orchestrator to implement: [your feature]"
```

That's it. The workflow guides you through all 9 steps.

## What Happens

```
You say what to build
  ↓
1. Analyzes problem → asks clarifying questions
2. Writes requirements → you approve
3. Proposes 2-3 architectures → you pick one
4. Creates task plan
5. Defines API contracts
6. Writes tests (they fail - correct!)
7. Implements code
8. Fixes until tests pass
9. Refactors for quality
  ↓
Reviews code twice (after step 8 and 9)
  ↓
Done! Production-ready code
```

## Individual Agents

```bash
"Use problem-challenger to analyze this codebase"
"Use code-reviewer to check for security issues"
"Use test-designer to write tests for this API"
"Use refactorer to improve this code"
```

## The Golden Rules

**Tests First**: Write tests before code (TDD)

**Tests Are Sacred**: Never change tests to make them pass

**Two Reviews**: Code reviewed after implementation and after refactoring

**Can Loop**: Planning (steps 2-4) and implementation (7-8) loop until right

## Examples from Real Use

**Challenge complexity**: "Is this the simplest thing that could work?"

**Fresh clone test**: Build must work immediately after `git clone`

**Specific assertions**: Use exact error messages in tests

**Naming consistency**: Fix inconsistent naming during refactoring

See `agentic_workflow/` for 129 more real examples.

---

**For more details**: See [README.md](README.md)

**Configuration**: Edit `.claude/settings.json`

**Troubleshooting**: See README.md Troubleshooting section