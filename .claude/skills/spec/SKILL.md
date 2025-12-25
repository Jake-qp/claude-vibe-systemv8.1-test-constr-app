---
name: spec
description: Create feature specifications
phase: 1
artifact: "[feature].spec"
---

# Spec Skill

Create clear, testable specifications.

## Required Artifact

You MUST create a `.spec` file with this structure:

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

## Edge Cases
- [Edge case]: [Expected behavior]

## Out of Scope
- [Explicitly excluded]

## Technical Notes
- [Constraints or decisions]
```

## Good vs Bad Criteria

✅ "User can create a project with name, client, and budget"
❌ "Project creation works"

✅ "Budget displays in dollars with 2 decimal places"
❌ "Budget looks right"

## Phase 1 Constraint

In Phase 1, you create ONLY the .spec file. No code. No design docs.

## Exit

- .spec file exists
- All criteria are testable
- Edge cases identified
- Ready for Phase 2
