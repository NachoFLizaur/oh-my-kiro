# 09. Phase 3 Tests

## Meta
- **ID**: adaptive-09
- **Feature**: adaptive-planning-phase-validation
- **Phase**: 3
- **Priority**: P1
- **Depends On**: [adaptive-07, adaptive-08]
- **Effort**: S (0.5-1h)
- **Tags**: [tests, phase-tests, manual-verification, prompt-engineering]
- **Requires UX/DX Review**: false

## Objective
Write comprehensive verification tests for all Phase 3 implementations (architecture documentation update and version bump).

## Context
This task creates tests for the following implementation tasks:
- Task 07: Architecture documentation -- adds Adaptive Planning and Phase-Level Validation pattern sections to architecture.md
- Task 08: Version bump -- updates package.json version from 0.4.0 to 0.5.0

Tests are designed from acceptance criteria, not implementation details. Since this is a prompt-engineering project with no test framework, "tests" means structured manual verification scripts using `rg` (ripgrep) and `cat` to verify file contents.

## Test Specifications

### Tests for Task 07: Architecture Documentation

**Source File**: `.kiro/steering/omk/architecture.md`
**Test Method**: Shell commands (rg, cat) to verify content

| Test Name | Type | Input | Expected Output | Validates |
|-----------|------|-------|-----------------|-----------|
| `verify_adaptive_planning_section` | content | rg for section header | "Adaptive Planning" found | New pattern documented |
| `verify_phase_level_validation_section` | content | rg for section header | "Phase-Level Validation" found | New pattern documented |
| `verify_routing_decision_in_flow` | content | rg for Phase 0.7 | Phase 0.7 / Routing Decision in flow diagram | Flow diagram updated |
| `verify_complexity_scoring_mentioned` | content | rg for complexity | Complexity scoring referenced | Scoring documented |
| `verify_three_tiers_in_arch` | content | rg for tier names | No Plan, Lightweight, Full Plan present | Tiers documented |
| `verify_phase_execution_in_flow` | content | rg for phase execution | Phase-level execution in flow diagram | Execution flow updated |
| `verify_ghost_analyst_updated` | content | rg for scoring in analyst desc | Complexity scoring in ghost-analyst description | Agent description updated |
| `verify_phantom_updated` | content | rg for routing in phantom desc | Routing mentioned in Phantom description | Agent description updated |
| `verify_revenant_updated` | content | rg for phase in revenant desc | Phase-level in Revenant description | Agent description updated |
| `verify_existing_patterns_intact` | content | rg for original patterns | Notepad System, Write Restrictions, Oracle, Trusted Agents, MCP all present | No regressions |

### Tests for Task 08: Version Bump

**Source File**: `package.json`
**Test Method**: Shell commands (rg, cat) to verify content

| Test Name | Type | Input | Expected Output | Validates |
|-----------|------|-------|-----------------|-----------|
| `verify_version_050` | content | rg for version | `"version": "0.5.0"` found | Version bumped |
| `verify_valid_json` | content | python3 JSON parse | Valid JSON output | File integrity |
| `verify_name_unchanged` | content | rg for name | `"name": "oh-my-kiro"` found | No other changes |

## Implementation Steps

### Step 1: Run Task 07 verification commands
Execute all 10 tests for architecture.md documentation.

### Step 2: Run Task 08 verification commands
Execute all 3 tests for package.json version bump.

### Step 3: Verify no regressions
Confirm that existing content in architecture.md is preserved (all original patterns and agent descriptions).

## Acceptance Criteria
- [ ] All 10 tests for Task 07 (architecture documentation) pass
- [ ] All 3 tests for Task 08 (version bump) pass
- [ ] No regressions in existing architecture.md content (5 original architectural patterns intact)
- [ ] No regressions in existing architecture.md agent descriptions (all 7 subagents + 3 main agents described)
- [ ] Validation commands pass

## Validation Commands

```bash
# === Task 07: Architecture Documentation ===

# Test: verify_adaptive_planning_section
rg "Adaptive Planning" .kiro/steering/omk/architecture.md

# Test: verify_phase_level_validation_section
rg "Phase-Level Validation" .kiro/steering/omk/architecture.md

# Test: verify_routing_decision_in_flow
rg "Phase 0\.7|Routing Decision" .kiro/steering/omk/architecture.md

# Test: verify_complexity_scoring_mentioned
rg -i "complexity scor" .kiro/steering/omk/architecture.md

# Test: verify_three_tiers_in_arch
rg "No Plan" .kiro/steering/omk/architecture.md && \
rg "Lightweight" .kiro/steering/omk/architecture.md && \
rg "Full Plan" .kiro/steering/omk/architecture.md

# Test: verify_phase_execution_in_flow
rg -i "phase.level execution|phase.*execution loop" .kiro/steering/omk/architecture.md

# Test: verify_ghost_analyst_updated
rg -i "complexity" .kiro/steering/omk/architecture.md | rg -i "analyst"

# Test: verify_existing_patterns_intact
rg "Notepad System" .kiro/steering/omk/architecture.md && \
rg "Write Restrictions" .kiro/steering/omk/architecture.md && \
rg "Oracle Consultation" .kiro/steering/omk/architecture.md && \
rg "Trusted Agents" .kiro/steering/omk/architecture.md && \
rg "MCP Integration" .kiro/steering/omk/architecture.md

# === Task 08: Version Bump ===

# Test: verify_version_050
rg '"version": "0.5.0"' package.json

# Test: verify_valid_json
cat package.json | python3 -c "import sys, json; json.load(sys.stdin); print('Valid JSON')"

# Test: verify_name_unchanged
rg '"name": "oh-my-kiro"' package.json
```

## Notes
- Architecture documentation accuracy is critical since it's a steering file read by agents on startup
- The version bump test is trivial but included for completeness
- Cross-file consistency between architecture.md and the prompt files is verified in Phase 4 (Task 10), not here
