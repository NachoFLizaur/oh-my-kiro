# 11. Phase 4 Tests

## Meta
- **ID**: adaptive-11
- **Feature**: adaptive-planning-phase-validation
- **Phase**: 4
- **Priority**: P1
- **Depends On**: [adaptive-10]
- **Effort**: S (0.5-1h)
- **Tags**: [tests, phase-tests, manual-verification, prompt-engineering]
- **Requires UX/DX Review**: false

## Objective
Write comprehensive verification tests for all Phase 4 implementations (cross-file consistency verification across all 5 modified prompt/steering files).

## Context
This task creates tests for the following implementation task:
- Task 10: Cross-file consistency — verifies and fixes cross-file references, terminology, and flow consistency across ghost-analyst.md, plan-format.md, phantom.md, revenant.md, and architecture.md

Tests are designed from acceptance criteria, not implementation details. Since this is a prompt-engineering project with no test framework, "tests" means structured manual verification scripts using `rg` (ripgrep) and `cat` to verify file contents.

## Test Specifications

### Tests for Task 10: Cross-File Consistency

**Source Files**: `.kiro/prompts/ghost-analyst.md`, `.kiro/steering/omk/plan-format.md`, `.kiro/prompts/phantom.md`, `.kiro/prompts/revenant.md`, `.kiro/steering/omk/architecture.md`
**Test Method**: Shell commands (rg, cat) to verify content across multiple files

| Test Name | Type | Input | Expected Output | Validates |
|-----------|------|-------|-----------------|-----------|
| `verify_tier_names_consistent` | cross-file | rg for tier names across 4 files | "No Plan", "Lightweight", "Full Plan" in all relevant files | Terminology consistency |
| `verify_score_ranges_consistent` | cross-file | rg for score ranges across 4 files | "0-2", "3-5", "6+" in all relevant files | Score range consistency |
| `verify_max_score_consistent` | cross-file | rg for max score across 2 files | "16" or "0-16" in ghost-analyst and architecture | Max score consistency |
| `verify_dimension_names_consistent` | cross-file | rg for dimension names across 2 files | All 6 dimensions in ghost-analyst and architecture | Dimension name consistency |
| `verify_weight_notation_consistent` | cross-file | rg for "2x" across 2 files | File Count and Risk Level have 2x in both files | Weight notation consistency |
| `verify_phase_format_consistent` | cross-file | rg for phase headers across 2 files | `### Phase` format in plan-format and revenant | Phase format consistency |
| `verify_milestone_terminology_consistent` | cross-file | rg for Milestone across 2 files | Milestone terminology in plan-format and revenant | Milestone consistency |
| `verify_phase_verification_consistent` | cross-file | rg for Phase Verification across 2 files | Phase Verification in plan-format and revenant | Verification terminology |
| `verify_backward_compat_consistent` | cross-file | rg for backward compat across 3 files | Consistent language in plan-format, revenant, architecture | Backward compat consistency |
| `verify_notepad_path_consistent` | cross-file | rg for notepad path across 2 files | Same notepad path in ghost-analyst and phantom | Handoff path consistency |
| `verify_architecture_flow_matches_phantom` | cross-file | rg for Phase 0.7 in architecture | Phase 0.7 / routing in architecture matches phantom | Flow diagram accuracy |
| `verify_architecture_flow_matches_revenant` | cross-file | rg for phase-level in architecture | Phase-level execution in architecture matches revenant | Flow diagram accuracy |
| `verify_no_broken_cross_references` | cross-file | rg for cross-references | No references to nonexistent sections/phases | Reference integrity |
| `verify_failure_analysis_consistent` | cross-file | rg for Failure Analysis across 2 files | Failure Analysis in revenant and architecture | Failure analysis consistency |

## Implementation Steps

### Step 1: Run terminology consistency tests
Execute all tests verifying that tier names, score ranges, dimension names, and weights are consistent across files.

### Step 2: Run flow consistency tests
Execute all tests verifying that handoff paths, phase formats, and cross-references are valid.

### Step 3: Run backward compatibility consistency tests
Verify that all files agree on backward compatibility behavior for flat task lists.

### Step 4: Run architecture accuracy tests
Verify that architecture.md flow diagrams and agent descriptions match the actual behavior in phantom.md and revenant.md.

## Acceptance Criteria
- [ ] All 14 cross-file consistency tests pass
- [ ] Tier names ("No Plan", "Lightweight", "Full Plan") are identical across ghost-analyst, phantom, plan-format, and architecture
- [ ] Score ranges ("0-2", "3-5", "6+") are identical across ghost-analyst, phantom, plan-format, and architecture
- [ ] Dimension names and weights match between ghost-analyst and architecture
- [ ] Phase grouping format is consistent between plan-format and revenant
- [ ] Backward compatibility language is consistent across plan-format, revenant, and architecture
- [ ] Architecture flow diagrams match actual phase numbers in phantom and revenant
- [ ] No broken cross-references between any files
- [ ] Validation commands pass

## Validation Commands

```bash
# === Terminology Consistency ===

# Test: verify_tier_names_consistent
# All 4 files should contain all 3 tier names
for term in "No Plan" "Lightweight" "Full Plan"; do
  echo "=== Checking: $term ==="
  rg "$term" .kiro/prompts/ghost-analyst.md .kiro/prompts/phantom.md .kiro/steering/omk/plan-format.md .kiro/steering/omk/architecture.md
  echo ""
done

# Test: verify_score_ranges_consistent
# All 4 files should contain all 3 score ranges
for range in "0-2" "3-5"; do
  echo "=== Checking range: $range ==="
  rg "$range" .kiro/prompts/ghost-analyst.md .kiro/prompts/phantom.md .kiro/steering/omk/plan-format.md .kiro/steering/omk/architecture.md
  echo ""
done
echo "=== Checking range: 6+ ==="
rg "6\+" .kiro/prompts/ghost-analyst.md .kiro/prompts/phantom.md .kiro/steering/omk/plan-format.md .kiro/steering/omk/architecture.md

# Test: verify_max_score_consistent
echo "=== Max score (16) in ghost-analyst and architecture ==="
rg "0-16|max.*16|16.*max" .kiro/prompts/ghost-analyst.md .kiro/steering/omk/architecture.md

# Test: verify_dimension_names_consistent
echo "=== Dimension names in ghost-analyst and architecture ==="
for dim in "File Count" "Component Count" "Requirement Clarity" "Risk Level" "New Patterns" "Dependencies"; do
  echo "--- $dim ---"
  rg "$dim" .kiro/prompts/ghost-analyst.md .kiro/steering/omk/architecture.md
done

# Test: verify_weight_notation_consistent
echo "=== Weight notation (2x) in ghost-analyst and architecture ==="
rg "2x" .kiro/prompts/ghost-analyst.md .kiro/steering/omk/architecture.md

# === Flow Consistency ===

# Test: verify_phase_format_consistent
echo "=== Phase format in plan-format and revenant ==="
rg "### Phase" .kiro/steering/omk/plan-format.md
rg "### Phase|phase.*header" .kiro/prompts/revenant.md

# Test: verify_milestone_terminology_consistent
echo "=== Milestone in plan-format and revenant ==="
rg "Milestone" .kiro/steering/omk/plan-format.md .kiro/prompts/revenant.md

# Test: verify_phase_verification_consistent
echo "=== Phase Verification in plan-format and revenant ==="
rg "Phase.*Verification" .kiro/steering/omk/plan-format.md .kiro/prompts/revenant.md

# Test: verify_notepad_path_consistent
echo "=== Notepad path in ghost-analyst and phantom ==="
rg "pre-analysis" .kiro/prompts/ghost-analyst.md .kiro/prompts/phantom.md

# Test: verify_backward_compat_consistent
echo "=== Backward compatibility across 3 files ==="
rg -i "flat task|backward|implicit phase" .kiro/steering/omk/plan-format.md .kiro/prompts/revenant.md .kiro/steering/omk/architecture.md

# Test: verify_failure_analysis_consistent
echo "=== Failure Analysis in revenant and architecture ==="
rg "Failure Analysis" .kiro/prompts/revenant.md .kiro/steering/omk/architecture.md

# === Architecture Accuracy ===

# Test: verify_architecture_flow_matches_phantom
echo "=== Phase 0.7 / Routing in architecture ==="
rg "Phase 0\.7|Routing Decision" .kiro/steering/omk/architecture.md

# Test: verify_architecture_flow_matches_revenant
echo "=== Phase-level execution in architecture ==="
rg -i "phase.level|phase boundary" .kiro/steering/omk/architecture.md

# Test: verify_no_broken_cross_references
echo "=== Cross-reference check ==="
rg "plan-format" .kiro/prompts/phantom.md
rg "Phase.*Verification|Milestone" .kiro/prompts/revenant.md
rg "Phase 0\.7|Phase 0\.5" .kiro/steering/omk/architecture.md
```

## Notes
- This is the final verification task — it validates the integration work done in Task 10
- Cross-file consistency is the most common source of bugs in prompt-engineering projects
- All tests are cross-file (checking the same concept across multiple files) rather than single-file
- If any test fails, it indicates Task 10 missed an inconsistency that needs to be fixed
- These tests should be re-runnable at any time to verify the state of the files
