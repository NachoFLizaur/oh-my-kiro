# 03. Phase 1 Tests

## Meta
- **ID**: adaptive-03
- **Feature**: adaptive-planning-phase-validation
- **Phase**: 1
- **Priority**: P1
- **Depends On**: [adaptive-01, adaptive-02]
- **Effort**: S (0.5-1h)
- **Tags**: [tests, phase-tests, manual-verification, prompt-engineering]
- **Requires UX/DX Review**: false

## Objective
Write comprehensive verification tests for all Phase 1 implementations (complexity scoring in ghost-analyst and phase grouping in plan-format).

## Context
This task creates tests for the following implementation tasks:
- Task 01: Complexity scoring in ghost-analyst — adds 6-dimension heuristic scoring (0-16)
- Task 02: Phase grouping in plan-format — adds optional phase structure to plan template

Tests are designed from acceptance criteria, not implementation details. Since this is a prompt-engineering project with no test framework, "tests" means structured manual verification scripts using `rg` (ripgrep) and `cat` to verify file contents.

## Test Specifications

### Tests for Task 01: Complexity Scoring in ghost-analyst

**Source File**: `.kiro/prompts/ghost-analyst.md`
**Test Method**: Shell commands (rg, cat) to verify content

| Test Name | Type | Input | Expected Output | Validates |
|-----------|------|-------|-----------------|-----------|
| `verify_scoring_section_exists` | content | rg for section header | `### 6. Complexity Score` found | Scoring section added |
| `verify_all_6_dimensions` | content | rg for dimension names | All 6 dimension names found | Complete dimension set |
| `verify_weight_distribution` | content | rg for "2x" weight markers | File Count and Risk Level have 2x | Correct weighting |
| `verify_max_score_16` | content | rg for max score reference | "0-16" or "max.*16" found | Score range correct |
| `verify_three_tiers` | content | rg for tier definitions | No Plan (0-2), Lightweight (3-5), Full Plan (6+) | Tier boundaries correct |
| `verify_output_format_updated` | content | rg for output template | `### Complexity Score` in output format | Output format includes score |
| `verify_output_has_breakdown` | content | rg for breakdown fields | Score, Tier, Breakdown, Justification present | Complete output fields |
| `verify_must_do_updated` | content | rg for scoring rules | Scoring enforcement rules present | Rules updated |
| `verify_must_not_skip` | content | rg for skip prevention | "MUST NOT skip the complexity score" present | Skip prevention rule |
| `verify_category_count_updated` | content | rg for "six categories" | "six categories" found (not "five") | Category count correct |
| `verify_existing_categories_intact` | content | rg for all 5 original headers | All 5 original category headers present | No regressions |

### Tests for Task 02: Phase Grouping in plan-format

**Source File**: `.kiro/steering/omk/plan-format.md`
**Test Method**: Shell commands (rg, cat) to verify content

| Test Name | Type | Input | Expected Output | Validates |
|-----------|------|-------|-----------------|-----------|
| `verify_phase_headers_in_template` | content | rg for phase headers | `### Phase` headers found in template | Phase grouping added |
| `verify_milestone_field` | content | rg for Milestone | `**Milestone**` field present | Phase milestone defined |
| `verify_phase_verification_field` | content | rg for Phase Verification | `Phase.*Verification` present | Phase-level verification |
| `verify_backward_compat_note` | content | rg for backward compatibility | Backward compatibility note present | Flat lists still valid |
| `verify_plan_depth_tiers_section` | content | rg for section header | `## Plan Depth Tiers` found | Tiers section exists |
| `verify_three_tiers_defined` | content | rg for tier names | No Plan, Lightweight, Full Plan all present | All tiers defined |
| `verify_tier_score_ranges` | content | rg for score ranges | 0-2, 3-5, 6+ ranges present | Score boundaries correct |
| `verify_lightweight_template` | content | rg for lightweight template | `Lightweight Plan Template` section present | Simplified template exists |
| `verify_section_guide_updated` | content | rg for phase grouping in guide | Phase grouping described in Section Guide | Guide updated |
| `verify_complexity_in_status_line` | content | rg for complexity in status | `Complexity:` in status line template | Status line updated |
| `verify_existing_sections_intact` | content | rg for original sections | TL;DR, Context, Work Objectives, etc. all present | No regressions |

## Implementation Steps

### Step 1: Create verification script structure
Document the test commands as a structured checklist that can be run sequentially.

### Step 2: Run Task 01 verification commands
Execute all 11 tests for ghost-analyst.md complexity scoring.

### Step 3: Run Task 02 verification commands
Execute all 11 tests for plan-format.md phase grouping.

### Step 4: Verify no regressions
Confirm that existing content in both files is preserved.

## Acceptance Criteria
- [ ] All 11 tests for Task 01 (complexity scoring) pass
- [ ] All 11 tests for Task 02 (phase grouping) pass
- [ ] No regressions in existing ghost-analyst.md content (5 original categories intact)
- [ ] No regressions in existing plan-format.md content (all original sections intact)
- [ ] Validation commands pass

## Validation Commands

```bash
# === Task 01: ghost-analyst.md Complexity Scoring ===

# Test: verify_scoring_section_exists
rg "### 6\. Complexity Score" .kiro/prompts/ghost-analyst.md

# Test: verify_all_6_dimensions
rg "File Count" .kiro/prompts/ghost-analyst.md && \
rg "Component Count" .kiro/prompts/ghost-analyst.md && \
rg "Requirement Clarity" .kiro/prompts/ghost-analyst.md && \
rg "Risk Level" .kiro/prompts/ghost-analyst.md && \
rg "New Patterns" .kiro/prompts/ghost-analyst.md && \
rg "Dependencies" .kiro/prompts/ghost-analyst.md

# Test: verify_weight_distribution (File Count and Risk Level should have 2x)
rg "File Count.*2x|2x.*File Count" .kiro/prompts/ghost-analyst.md && \
rg "Risk Level.*2x|2x.*Risk Level" .kiro/prompts/ghost-analyst.md

# Test: verify_max_score_16
rg "0-16" .kiro/prompts/ghost-analyst.md

# Test: verify_three_tiers
rg "0-2" .kiro/prompts/ghost-analyst.md && \
rg "3-5" .kiro/prompts/ghost-analyst.md && \
rg "6\+" .kiro/prompts/ghost-analyst.md

# Test: verify_output_format_updated
rg "### Complexity Score" .kiro/prompts/ghost-analyst.md

# Test: verify_category_count_updated
rg "six categories" .kiro/prompts/ghost-analyst.md

# Test: verify_existing_categories_intact
rg "### 1\. Hidden Intentions" .kiro/prompts/ghost-analyst.md && \
rg "### 2\. Ambiguities" .kiro/prompts/ghost-analyst.md && \
rg "### 3\. Risks" .kiro/prompts/ghost-analyst.md && \
rg "### 4\. Missing Acceptance Criteria" .kiro/prompts/ghost-analyst.md && \
rg "### 5\. Directives for Plan Generation" .kiro/prompts/ghost-analyst.md

# === Task 02: plan-format.md Phase Grouping ===

# Test: verify_phase_headers_in_template
rg "### Phase" .kiro/steering/omk/plan-format.md

# Test: verify_milestone_field
rg "Milestone" .kiro/steering/omk/plan-format.md

# Test: verify_phase_verification_field
rg "Phase.*Verification" .kiro/steering/omk/plan-format.md

# Test: verify_backward_compat_note
rg -i "backward" .kiro/steering/omk/plan-format.md

# Test: verify_plan_depth_tiers_section
rg "Plan Depth Tiers" .kiro/steering/omk/plan-format.md

# Test: verify_lightweight_template
rg "Lightweight Plan Template" .kiro/steering/omk/plan-format.md

# Test: verify_complexity_in_status_line
rg "Complexity:" .kiro/steering/omk/plan-format.md

# Test: verify_existing_sections_intact
rg "## TL;DR" .kiro/steering/omk/plan-format.md && \
rg "## Context" .kiro/steering/omk/plan-format.md && \
rg "## Work Objectives" .kiro/steering/omk/plan-format.md && \
rg "## Scope" .kiro/steering/omk/plan-format.md && \
rg "## Execution Strategy" .kiro/steering/omk/plan-format.md && \
rg "## Acceptance Criteria" .kiro/steering/omk/plan-format.md
```

## Notes
- All tests are shell-based (rg/cat) since this is a prompt-engineering project with no test framework
- Tests verify content presence and structure, not runtime behavior
- "No regressions" means existing sections/categories are still present and unmodified
- These tests should be re-runnable at any time to verify the state of the files
