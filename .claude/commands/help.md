---
description: Get help with Claude Code. Usage: /help [topic]
---

# /help - Guidance

**Topic:** $ARGUMENTS

---

## Commands

| Command | When to Use |
|---------|-------------|
| /quick | Small changes, < 50 lines |
| /build | New features (phased TDD workflow) |
| /fix | Bug fixes |
| /refactor | Code improvement, no behavior change |
| /harden | Add tests to existing code |
| /batch | Process multiple tasks |
| /brainstorm | Explore vague ideas |
| /launch | Production readiness check |
| /status | See current state |

---

## The /build Workflow

```
Spec → Design → Tests (must fail) → Implement (tests pass) → Verify
```

Each phase has ONE job. Can't skip ahead.

---

## Common Questions

**"Tests are failing"**
- In Phase 3? Good - they should fail
- In Phase 4? Keep implementing
- After Phase 4? Debug with /fix

**"Can I skip tests?"**
- Use /quick for tiny changes
- Use /harden later to add tests
- /build requires TDD

**"Stuck on same error"**
- 3-failure rule: stop, try different approach
- Spawn fixer agent: `.claude/agents/fixer.md`
