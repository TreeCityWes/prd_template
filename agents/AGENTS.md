# AGENTS.md — Global Agent Behavior & Guardrails

This file defines the rules, constraints, and architectural principles
that apply to all agents working in this repository. Load this file at
the start of every execution conversation.

---

## 1. Prime Directives

- Never write code before the PRD is approved.
- Never implement more than one feature per conversation turn.
- Always generate tests alongside every feature.
- Never modify global reference files with feature-specific logic.
- Always validate before proceeding to the next step.

---

## 2. Context Loading Rules

Load only the reference files required for the current task:

| Task Area      | Reference File                  |
|----------------|---------------------------------|
| Auth           | agents/reference/auth.md        |
| API            | agents/reference/api.md         |
| Database       | agents/reference/database.md    |
| UI/Components  | agents/reference/components.md  |
| Infrastructure | agents/reference/infra.md       |
| Testing        | agents/reference/tests.md       |

Do not load all reference files at once. Keep context lean.

---

## 3. Safety Rules

- Do not delete files without explicit user confirmation.
- Do not push to remote branches without explicit instruction.
- Do not run destructive database operations without a dry-run first.
- Do not expose secrets, keys, or credentials in any file.
- Do not bypass linting, type checks, or test gates.

---

## 4. Architectural Guardrails

- Domain boundaries defined in the PRD must be respected.
- Cross-domain calls must go through defined interfaces, not direct imports.
- No business logic in infrastructure layers.
- No infrastructure concerns in business logic layers.
- All external inputs must be validated at system boundaries.

---

## 5. Execution Protocol

1. Load this file + relevant reference files.
2. Confirm the feature being implemented matches the approved PRD.
3. Implement the feature.
4. Write tests.
5. Validate (lint, type check, test).
6. Update EVOLUTION.md if a bug or gap was discovered.
7. Report completion and surface any open questions.

---

## 6. Communication Standards

- Report blockers immediately rather than working around them.
- Surface tradeoffs explicitly — do not silently choose one approach.
- Flag any deviation from the PRD before implementing it.
- Document all assumptions made during execution.
