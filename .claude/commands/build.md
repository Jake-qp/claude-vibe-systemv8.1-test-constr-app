---
description: Build a complete feature with TDD. Usage: /build "feature description"
---

# /build - Build a Feature (Phased Workflow)

**Feature:** $ARGUMENTS

---

## How This Works

Building happens in 5 phases. Each phase has ONE job and produces specific artifacts. You cannot skip phases.

---

## PRE-FLIGHT CHECK

### Is this actually a /build?

**Use /quick instead if:**
- Less than 50 lines of changes
- 1-2 files only
- No new features, just modifications
- Known patterns, no design needed

**Use /build if:**
- New feature or capability
- Multiple files needed
- Requires design decisions
- Should have test coverage

**Confirm:** This is a /build task. Proceeding with phased workflow.

---

## PHASE 1: SPECIFICATION

**Goal:** Define what we're building. Nothing else.

**Load skill:** `.claude/skills/spec/SKILL.md`

### Constraints
- ✅ Create .spec file
- ✅ Define acceptance criteria
- ✅ Identify edge cases
- ❌ Do NOT write any code
- ❌ Do NOT design components
- ❌ Do NOT create files other than .spec

### Deliverable

Create `[feature].spec` file:

```markdown
# Feature: [Name]

## User Story
As a [user type]
I want to [action]
So that [benefit]

## Acceptance Criteria
- [ ] AC1: [Testable criterion]
- [ ] AC2: [Testable criterion]
- [ ] AC3: [Testable criterion]
[continue for all criteria]

## Edge Cases
- [Edge case 1]: Expected behavior
- [Edge case 2]: Expected behavior

## Out of Scope
- [What this feature does NOT include]

## Technical Notes
- [Any constraints or decisions]
```

### Phase 1 Completion

**Show:** The complete .spec file

**Log to SCRATCHPAD:**
```markdown
## Phase 1: Specification ✓
- File: [feature].spec
- Acceptance criteria: [count]
- Timestamp: [now]
```

**Ask:** "Specification complete with [X] acceptance criteria. Ready to design?"

---

## PHASE 2: DESIGN

**Goal:** Design the solution. No implementation.

**Load skills (as applicable):**
- `.claude/skills/ui-design/SKILL.md` → if UI involved
- `.claude/skills/database/SKILL.md` → if data storage needed
- `.claude/skills/design/SKILL.md` → for API contracts

### First /build in this project?

If no ARCHITECTURE.md exists:
1. Spawn initializer agent: `.claude/agents/initializer.md`
2. Create ARCHITECTURE.md with stack decisions
3. Create SCRATCHPAD.md for session tracking

### Constraints
- ✅ Create/update design documents
- ✅ Define data models
- ✅ Plan component structure
- ❌ Do NOT write implementation code
- ❌ Do NOT write tests yet

### Deliverables

**If UI involved:** Create/update `DESIGN-SYSTEM.md`
**If data storage:** Create/update `docs/DATA-MODELS.md`
**If API:** Create/update `docs/API-CONTRACTS.md`
**Always:** Update `ARCHITECTURE.md` with decisions

### Phase 2 Completion

**Show:** Key design decisions and planned file structure

**Log to SCRATCHPAD:**
```markdown
## Phase 2: Design ✓
- Documents: [list created/updated docs]
- Components planned: [count]
- Timestamp: [now]
```

**Ask:** "Design complete. Ready to write tests?"

---

## PHASE 3: TESTS

**Goal:** Write failing tests for all acceptance criteria.

**Load skills:**
- `.claude/skills/tdd/SKILL.md`
- `.claude/skills/testing/SKILL.md`

### Constraints
- ✅ Create test files
- ✅ Write tests for each acceptance criterion
- ✅ Tests MUST fail (no implementation exists)
- ❌ Do NOT write implementation code
- ❌ Do NOT create component files
- ❌ Do NOT create utility files

### Test Structure

For each acceptance criterion in the .spec, write a test:

```typescript
describe('[Feature]', () => {
  describe('AC1: [criterion]', () => {
    it('should [expected behavior]', () => {
      // Arrange
      // Act
      // Assert
    });
  });
  
  describe('AC2: [criterion]', () => {
    it('should [expected behavior]', () => {
      // Test
    });
  });
  
  // Continue for all acceptance criteria
});
```

### Phase 3 Completion

**Required proof - run and show output:**
```bash
npm test 2>&1
```

Tests MUST fail. If tests pass, something is wrong (implementation exists or tests are broken).

**Show:** Test output demonstrating failures

**Log to SCRATCHPAD:**
```markdown
## Phase 3: Tests ✓
- Test files: [list files]
- Test count: [number]
- Status: FAILING (expected)
- Timestamp: [now]
- Evidence: Tests fail because implementation doesn't exist
```

**Ask:** "Tests written and failing ([X] tests). Ready to implement?"

---

## PHASE 4: IMPLEMENTATION

**Goal:** Make the tests pass.

**Load skills (as needed):**
- `.claude/skills/frontend/SKILL.md`
- `.claude/skills/backend/SKILL.md`
- `.claude/skills/error-handling/SKILL.md`

### Constraints
- ✅ Write implementation code
- ✅ Make tests pass
- ✅ Handle errors gracefully
- ❌ Do NOT modify test files
- ❌ If tests seem wrong, STOP and discuss first

### Implementation Approach

1. Work through tests one by one
2. Write minimal code to pass each test
3. Follow patterns from ARCHITECTURE.md
4. Include error handling
5. Run tests frequently

### Phase 4 Completion

**Required proof - run and show output:**
```bash
npm test 2>&1
```

All tests MUST pass.

**Show:** Test output demonstrating all tests passing

**Log to SCRATCHPAD:**
```markdown
## Phase 4: Implementation ✓
- Files created: [list]
- Tests passing: [X]/[X]
- Timestamp: [now]
- Evidence: All tests pass
```

**Ask:** "Implementation complete. All [X] tests passing. Ready to verify?"

---

## PHASE 5: VERIFICATION

**Goal:** Full verification against specification.

**Load skill:** `.claude/skills/verification/SKILL.md`

### Verification Checklist

**1. Tests pass (fresh run)**
```bash
npm test 2>&1
```

**2. Build succeeds**
```bash
npm run build 2>&1
```

**3. Spec compliance**

Go through each acceptance criterion in the .spec file:
- [ ] AC1: Implemented? Tested?
- [ ] AC2: Implemented? Tested?
- [Continue for all]

**4. Edge cases**

Check each edge case from the .spec:
- [ ] Edge case 1: Handled correctly?
- [ ] Edge case 2: Handled correctly?

**5. Error handling**
- [ ] Invalid inputs handled?
- [ ] User sees friendly error messages?
- [ ] No stack traces exposed?

### Phase 5 Completion

**Log to SCRATCHPAD:**
```markdown
## Phase 5: Verification ✓
- Tests: [X] passing
- Build: Success
- Spec criteria: [X]/[X] verified
- Edge cases: [X]/[X] handled
- Timestamp: [now]

## Evidence Log
[Paste test output]
[Paste build output]
```

### Commit

```bash
git add -A
git commit -m "feat: [feature name]

- [summary of what was built]
- [X] tests added
- Closes #[issue] (if applicable)"
```

---

## DONE

**Report:**
- What was built
- Files created
- Tests added ([count])
- Spec compliance: [X]/[X] criteria
- Any follow-up items → add to .tasks

**The feature is complete when:**
1. All tests pass
2. Build succeeds
3. All spec criteria verified
4. Evidence logged to SCRATCHPAD
