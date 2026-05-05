# 06. Phase 2 Tests

## Meta
- **ID**: adaptive-06
- **Feature**: adaptive-planning-phase-validation
- **Phase**: 2
- **Priority**: P1
- **Depends On**: [adaptive-04, adaptive-05]
- **Effort**: S (0.5-1h)
- **Tags**: [tests, phase-tests, manual-verification, prompt-engineering]
- **Requires UX/DX Review**: false

## Objective
Write comprehensive verification tests for all Phase 2 implementations (Phantom routing logic and Revenant phase-level validation).

## Context
This task creates tests for the following implementation tasks:
- Task 04: Phantom routing logic — adds complexity-based routing after pre-analysis
- Task 05: Revenant phase-level validation — replaces per-task execution with phase-level batching

Tests are designed from acceptance criteria, not implementation details.

## Test Specifications

### Tests for Task 04: Phantom Routing Logic

**Source File**: `.kiro/prompts/phantom.md`
**Test Method**: Shell commands (rg, cat) to verify content

| Test Name | Type | Input | Expected Output | Validates |
|-----------|------|-------|-----------------|-----------|
| `verify_phase_07_exists` | content | rg for Phase 0.7 | Section header found | Routing phase added |
| `verify_three_tiers_defined` | content | rg for tier definitions | All 3 tiers with score ranges | Tier definitions |
| `verify_no_plan_advises_wraith` | content | rg for Wraith reference | Wraith switch advice for 0-2 | No Plan routing |
| `verify_lightweight_skips_research` | content | rg for skip references | Research/Interview skip for 3-5 | Lightweight routing |
| `verify_full_plan_proceeds` | content | rg for Phase 1 reference | Full Plan goes to Phase 1 | Full Plan routing |
| `verify_phase_05_transition_updated` | content | rg for transition | Points to Phase 0.7 | Transition updated |
| `verify_phase_3_handles_tiers` | content | rg for Lightweight in Phase 3 | Lightweight template handling | Plan generation updated |
| `verify_complexity_in_status` | content | rg for Complexity | Status line includes score | Status line updated |
| `verify_invocation_efficiency` | content | rg for efficiency table | Invocation efficiency table present | Efficiency documented |
| `verify_routing_must_do` | content | rg for routing rules | Routing enforcement rules present | Rules updated |
| `verify_routing_must_not` | content | rg for routing prohibitions | Routing prohibition rules present | Rules updated |
| `verify_existing_phases_intact` | content | rg for all phase headers | All original phases present | No regressions |

### Tests for Task 05: Revenant Phase-Level Validation

**Source File**: `.kiro/prompts/revenant.md`
**Test Method**: Shell commands (rg, cat) to verify content

| Test Name | Type | Input | Expected Output | Validates |
|-----------|------|-------|-----------------|-----------|
| `verify_phase_level_execution` | content | rg for Phase-Level | Phase-Level Execution Loop present | Core rewrite done |
| `verify_batch_delegate` | content | rg for batch delegation | Batch-Delegate terminology present | Batch delegation described |
| `verify_phase_boundary_verification` | content | rg for boundary verification | Phase Boundary Verification section | Verification at boundary |
| `verify_backward_compat` | content | rg for flat task list | Flat task list handling described | Backward compatibility |
| `verify_failure_analysis_mandatory` | content | rg for MANDATORY | Failure Analysis marked MANDATORY | Analysis before fixes |
| `verify_max_3_iterations` | content | rg for 3 iterations | Max 3 iterations per phase | Iteration limit |
| `verify_subagents_lie_preserved` | content | rg for "subagents lie" | Phrase still present | Core principle preserved |
| `verify_phase_detection` | content | rg for phase detection | Phase detection in Phase 1 | Structure detection |
| `verify_oracle_consultation` | content | rg for ghost-oracle | Oracle still referenced | Oracle pattern preserved |
| `verify_context_passing` | content | rg for context/wisdom | Context passing between tasks | Wisdom accumulation |
| `verify_phase_progress_reporting` | content | rg for phase reporting | Phase-level progress format | Reporting updated |
| `verify_existing_phases_intact` | content | rg for Phase 0, 1, 3, 4 | All non-rewritten phases present | No regressions |

## Implementation Steps

### Step 1: Run Task 04 verification commands
Execute all 12 tests for phantom.md routing logic.

### Step 2: Run Task 05 verification commands
Execute all 12 tests for revenant.md phase-level validation.

### Step 3: Cross-file consistency check
Verify that Phantom's routing tiers match the plan-format.md tier definitions.

## Acceptance Criteria
- [ ] All 12 tests for Task 04 (Phantom routing) pass
- [ ] All 12 tests for Task 05 (Revenant phase-level validation) pass
- [ ] Phantom's tier definitions (0-2, 3-5, 6+) match plan-format.md tier definitions
- [ ] No regressions in existing phantom.md phases (0, 0.5, 1, 2, 3, 3.5, 4)
- [ ] No regressions in existing revenant.md phases (0, 1, 3, 4)
- [ ] Validation commands pass

## Validation Commands

```bash
# === Task 04: Phantom Routing Logic ===

# Test: verify_phase_07_exists
rg "### Phase 0\.7" .kiro/prompts/phantom.md

# Test: verify_three_tiers_defined
rg "0-2" .kiro/prompts/phantom.md && \
rg "3-5" .kiro/prompts/phantom.md && \
rg "6\+" .kiro/prompts/phantom.md

# Test: verify_no_plan_advises_wraith
rg -i "wraith.*ctrl\+e|ctrl\+e.*wraith" .kiro/prompts/phantom.md

# Test: verify_lightweight_skips_research
rg -i "skip.*phase 1|skip.*research" .kiro/prompts/phantom.md

# Test: verify_phase_05_transition_updated
rg "Phase 0\.7" .kiro/prompts/phantom.md

# Test: verify_phase_3_handles_tiers
rg -i "lightweight" .kiro/prompts/phantom.md

# Test: verify_complexity_in_status
rg "Complexity:" .kiro/prompts/phantom.md

# Test: verify_invocation_efficiency
rg "Invocation Efficiency" .kiro/prompts/phantom.md

# Test: verify_existing_phases_intact
rg "### Phase 0:" .kiro/prompts/phantom.md && \
rg "### Phase 0\.5:" .kiro/prompts/phantom.md && \
rg "### Phase 1:" .kiro/prompts/phantom.md && \
rg "### Phase 2:" .kiro/prompts/phantom.md && \
rg "### Phase 3:" .kiro/prompts/phantom.md && \
rg "### Phase 3\.5:" .kiro/prompts/phantom.md && \
rg "### Phase 4:" .kiro/prompts/phantom.md

# === Task 05: Revenant Phase-Level Validation ===

# Test: verify_phase_level_execution
rg "Phase-Level Execution" .kiro/prompts/revenant.md

# Test: verify_batch_delegate
rg -i "batch.delegate" .kiro/prompts/revenant.md

# Test: verify_phase_boundary_verification
rg "Phase Boundary Verification" .kiro/prompts/revenant.md

# Test: verify_backward_compat
rg "flat task list|single implicit phase" .kiro/prompts/revenant.md

# Test: verify_failure_analysis_mandatory
rg "Failure Analysis" .kiro/prompts/revenant.md | rg -i "mandatory"

# Test: verify_max_3_iterations
rg "3 iterations|3 fix" .kiro/prompts/revenant.md

# Test: verify_subagents_lie_preserved
rg -i "subagents lie" .kiro/prompts/revenant.md

# Test: verify_phase_detection
rg "phase.grouped|flat task" .kiro/prompts/revenant.md

# Test: verify_oracle_consultation
rg "ghost-oracle" .kiro/prompts/revenant.md

# Test: verify_existing_phases_intact
rg "### Phase 0:" .kiro/prompts/revenant.md && \
rg "### Phase 1:" .kiro/prompts/revenant.md && \
rg "### Phase 3:" .kiro/prompts/revenant.md && \
rg "### Phase 4:" .kiro/prompts/revenant.md

# === Cross-file consistency ===

# Verify tier score ranges match between phantom.md and plan-format.md
rg "0-2" .kiro/prompts/phantom.md .kiro/steering/omk/plan-format.md
rg "3-5" .kiro/prompts/phantom.md .kiro/steering/omk/plan-format.md
rg "6\+" .kiro/prompts/phantom.md .kiro/steering/omk/plan-format.md
```

## Notes
- Cross-file consistency between phantom.md and plan-format.md is critical — tier definitions must match exactly
- The "subagents lie" check is a sentinel test — if this phrase is missing from revenant.md, the core principle was lost
- Phase detection backward compatibility is essential — existing plans without phase headers must still work
