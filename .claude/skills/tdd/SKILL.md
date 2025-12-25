---
name: tdd
description: Test-Driven Development
phase: 3
artifact: "Test files"
---

# TDD Skill

Write tests BEFORE implementation.

## Phase 3 Constraint

In Phase 3, you create ONLY test files. No implementation code.

## Test Structure

```typescript
describe('[Feature]', () => {
  describe('AC1: [criterion from spec]', () => {
    it('should [expected behavior]', () => {
      // Arrange
      const input = ...;
      
      // Act  
      const result = ...;
      
      // Assert
      expect(result).toBe(...);
    });
  });
});
```

## Test File Location

```
src/
  __tests__/
    [feature].test.ts
  components/
    __tests__/
      [Component].test.tsx
```

## Phase 3 Completion Proof

Run tests and show they FAIL:

```bash
npm test 2>&1
```

Expected output: Tests fail because implementation doesn't exist yet.

## Exit

- Test file(s) created
- One or more tests per acceptance criterion
- Tests fail (expected)
- Ready for Phase 4
