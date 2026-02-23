# COMMANDS.md — Reusable Development Commands

Any workflow repeated more than twice becomes a command. Define it here.

---

## Command Format

Each command entry must include:
- **Trigger phrase** — how to invoke it
- **Inputs** — what must be provided
- **Outputs** — what will be produced
- **Validation steps** — checks that must pass
- **Files modified** — what changes

---

## Registered Commands

---

### `/new-feature`

**Trigger:** "Implement feature: [feature name from PRD]"

**Inputs:**
- Feature name (must exist in PRD.md)
- Phase (MVP / Expansion / Advanced)
- Reference files needed

**Outputs:**
- Implementation code
- Test file
- Updated EVOLUTION.md (if bugs or gaps discovered)

**Validation Steps:**
1. Confirm feature exists in approved PRD.md
2. Load AGENTS.md + required reference files
3. Implement feature
4. Write tests
5. Run lint + type check + tests
6. Report completion

**Files Modified:** varies by feature

---

### `/bug-report`

**Trigger:** "Log bug: [description]"

**Inputs:**
- Bug description
- Steps to reproduce
- Expected vs actual behavior
- Domain affected (auth / api / db / ui / infra)

**Outputs:**
- Bug entry added to EVOLUTION.md
- Test added to prevent regression
- Fix implemented

**Validation Steps:**
1. Reproduce the bug
2. Write a failing test that captures it
3. Fix the bug
4. Confirm test now passes
5. Update EVOLUTION.md with root cause + system improvement

**Files Modified:** source file, test file, EVOLUTION.md

---

### `/new-command`

**Trigger:** "Create command: [command name]"

**Inputs:**
- Command name
- Trigger phrase
- Inputs required
- Expected outputs
- Validation steps
- Files that will be modified

**Outputs:**
- New entry added to COMMANDS.md

**Validation Steps:**
1. Confirm the workflow has been repeated 2+ times
2. Confirm it is not already registered
3. Add entry to COMMANDS.md

**Files Modified:** COMMANDS.md

---

### `/prd-review`

**Trigger:** "Review PRD"

**Inputs:** Current PRD.md

**Outputs:**
- Gap analysis (missing sections, undefined edge cases, unclear success criteria)
- List of open questions to resolve before execution

**Validation Steps:**
1. All 10 sections present and filled
2. Non-goals explicitly stated
3. Each MVP feature has testable success criteria
4. Security section populated

**Files Modified:** PRD.md (additions only)

---

<!-- Add new commands below this line -->
