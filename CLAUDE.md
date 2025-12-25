# Project: [Name]

> [One sentence: what this does and for whom]

## Stack

- **Framework:** [Next.js / React / etc.]
- **Language:** [TypeScript / JavaScript]
- **Database:** [PostgreSQL / SQLite / etc.]
- **Styling:** [Tailwind / CSS Modules / etc.]

## Commands

```bash
npm run dev      # Start dev server
npm test         # Run tests
npm run build    # Production build
npm run lint     # Linting
```

## Structure

```
src/
  app/           # App directory
  components/    # UI components
  lib/           # Utilities
  __tests__/     # Test files
```

## Conventions

- [Your code style rules]
- [Your naming conventions]
- [Any gotchas]

---

## Claude Code V8.1

### Quick Reference

| Need | Command | Description |
|------|---------|-------------|
| Tiny change | `/quick "change"` | < 50 lines, 1-2 files, no new features |
| New feature | `/build "feature"` | Full phased workflow with TDD |
| Fix bug | `/fix "bug"` | Debugging flow |
| Improve code | `/refactor "goal"` | Safe improvements |
| Add tests to existing code | `/harden` | Retrofit tests and hardening |
| Batch tasks | `/batch` | Process queue |
| Explore idea | `/brainstorm "idea"` | Clarify vague ideas |
| Launch check | `/launch` | Production readiness |
| See status | `/status` | Current state |
| Get help | `/help` | Guidance |

### The V8.1 Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                    /build "feature"                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  PHASE 1: SPECIFICATION                                          │
│  ├─ Load: spec skill                                            │
│  ├─ Output: [feature].spec file                                 │
│  ├─ Constraint: NO code, NO design, ONLY spec                   │
│  └─ Checkpoint: "Spec complete. Ready to design?"               │
│                           ↓                                      │
│  PHASE 2: DESIGN                                                 │
│  ├─ Load: ui-design, database, design skills                    │
│  ├─ Output: ARCHITECTURE.md, DATA-MODELS.md, DESIGN-SYSTEM.md   │
│  ├─ Constraint: NO code, ONLY design documents                  │
│  └─ Checkpoint: "Design complete. Ready to write tests?"        │
│                           ↓                                      │
│  PHASE 3: TESTS                                                  │
│  ├─ Load: tdd, testing skills                                   │
│  ├─ Output: Test files ONLY                                     │
│  ├─ Constraint: NO implementation code                          │
│  ├─ Proof: Run `npm test`, show FAILING tests                   │
│  └─ Checkpoint: "Tests failing. Ready to implement?"            │
│                           ↓                                      │
│  PHASE 4: IMPLEMENTATION                                         │
│  ├─ Load: frontend, backend, error-handling skills              │
│  ├─ Output: Implementation code ONLY                            │
│  ├─ Constraint: NO test modifications                           │
│  ├─ Proof: Run `npm test`, show PASSING tests                   │
│  └─ Checkpoint: "Tests passing. Ready to verify?"               │
│                           ↓                                      │
│  PHASE 5: VERIFICATION                                           │
│  ├─ Load: verification skill                                    │
│  ├─ Check: All spec criteria met, edge cases handled            │
│  ├─ Proof: Test output, build output, spec checklist            │
│  └─ Complete: Summary + evidence log in SCRATCHPAD              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Phase Rules

**PHASE 1 - SPECIFICATION**
- Create the .spec file
- Do NOT write any code
- Do NOT create components
- Do NOT design database
- ONLY define what we're building

**PHASE 2 - DESIGN**
- Create design documents
- Do NOT write implementation code
- Do NOT write tests
- ONLY design the solution

**PHASE 3 - TESTS**
- Write test files
- Do NOT write implementation code
- Tests MUST fail (nothing to test yet)
- ONLY create test files

**PHASE 4 - IMPLEMENTATION**
- Write code to make tests pass
- Do NOT modify test files
- If tests are wrong, STOP and discuss
- ONLY write implementation code

**PHASE 5 - VERIFICATION**
- Verify everything works
- Run all tests, show output
- Check each spec criterion
- Log evidence to SCRATCHPAD

### Skills (22)

Skills provide domain expertise. Load them when entering relevant phases.

#### Process Skills (10)
| Skill | When | Artifacts |
|-------|------|-----------|
| brainstorm | Vague ideas | - |
| spec | Phase 1 | .spec file |
| design | Phase 2 | API contracts |
| verify-api | External dependencies | SCRATCHPAD notes |
| implementation-plan | Breaking into tasks | SCRATCHPAD plan |
| tdd | Phase 3 | Test files |
| debugging | Bug investigation | - |
| security | Auth, payments, PII | docs/SECURITY.md |
| verification | Phase 5 | Evidence log |
| error-handling | Phase 4 | Error patterns |

#### Domain Skills (12)
| Skill | When | Artifacts |
|-------|------|-----------|
| ui-design | Phase 2 (UI) | DESIGN-SYSTEM.md |
| frontend | Phase 4 (UI) | - |
| backend | Phase 4 (API) | docs/API-CONTRACTS.md |
| database | Phase 2 (data) | docs/DATA-MODELS.md |
| testing | Phase 3 setup | - |
| performance | Optimization | - |
| accessibility | UI work | - |
| devops | CI/CD, deploy | docs/DEPLOYMENT.md |
| integration | Third-party | - |
| mobile | React Native | - |
| documentation | README, guides | README.md |
| compliance | GDPR, PCI | docs/COMPLIANCE.md |

### Agents (5)

| Agent | Purpose | When |
|-------|---------|------|
| initializer | Project setup | First /build, no ARCHITECTURE.md |
| explorer | Read-only investigation | Large codebase exploration |
| reviewer | Quality review | Before /launch |
| researcher | API verification | External dependencies |
| fixer | Error recovery | 3+ failures on same issue |
