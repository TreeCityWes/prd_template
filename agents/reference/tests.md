# Tests Reference

> Load this file when writing or reviewing tests for any domain.

---

## Testing Stack

<!-- e.g., pytest, Jest, Vitest, Playwright, Cypress — define what is used and why -->

---

## Test Taxonomy

| Type            | Tool | Scope | Run Frequency |
|-----------------|------|-------|---------------|
| Unit            |      |       |               |
| Integration     |      |       |               |
| End-to-End      |      |       |               |
| Performance     |      |       |               |
| Security        |      |       |               |

---

## Coverage Requirements

- Minimum line coverage:
- Minimum branch coverage:
- Critical paths requiring 100% coverage:

---

## Test File Conventions

- Location: (e.g., `__tests__/`, colocated `*.test.ts`)
- Naming: (e.g., `feature.test.ts`, `test_feature.py`)
- Structure: Arrange / Act / Assert

---

## Unit Test Template

```
describe("[Module/Function Name]", () => {
  it("should [expected behavior] when [condition]", () => {
    // Arrange
    // Act
    // Assert
  });
});
```

---

## Integration Test Standards

- Use real database (test instance) or stable mocks — define which:
- Seed data strategy:
- Teardown strategy:

---

## E2E Test Standards

- Critical user flows to cover:
  1.
  2.
  3.
- Browser targets:
- Test data strategy:

---

## Test Gates (CI)

- Tests that must pass before merge:
- Tests that run on schedule only:
- Flaky test protocol:

---

## Known Gaps & Improvement Rules

<!-- When a bug escapes to production, document here what test type would have caught it,
     and add the corresponding test. This feeds the Evolution Loop. -->
