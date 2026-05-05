# 10. Cross-File Consistency Verification and Fixes

## Meta
- **ID**: adaptive-10
- **Feature**: adaptive-planning-phase-validation
- **Phase**: 4
- **Priority**: P1
- **Depends On**: [adaptive-07]
- **Effort**: M (1-1.5h)
- **Tags**: [implementation, prompt-engineering, consistency, integration]
- **Requires UX/DX Review**: false

## Objective
Verify and fix cross-file references, terminology, and flow consistency across all 5 modified files, ensuring the adaptive planning and phase-level validation features work together coherently end-to-end.

## Context
Tasks 01, 02, 04, 05, and 07 each modified a different file independently. This task ensures all files use consistent terminology, reference each other correctly, and describe the same system behavior. Inconsistencies between prompt files can cause agents to behave unpredictably.

The 5 files to verify:
1. `.kiro/prompts/ghost-analyst.md` — Complexity scoring (producer)
2. `.kiro/steering/omk/plan-format.md` — Phase grouping structure (template)
3. `.kiro/prompts/phantom.md` — Routing logic (consumer of scoring, producer of plans)
4. `.kiro/prompts/revenant.md` — Phase-level execution (consumer of plans)
5. `.kiro/steering/omk/architecture.md` — Documentation (describes all of the above)

## Deliverables
- All 5 files verified for cross-file consistency
- Any inconsistencies fixed
- Consistency verification checklist completed

## Implementation Steps

### Step 1: Verify Terminology Consistency

Check that the following terms are used identically across all files:

| Term | Expected Usage | Files That Must Match |
|------|---------------|----------------------|
| Tier names | "No Plan", "Lightweight", "Full Plan" | ghost-analyst, phantom, plan-format, architecture |
| Score ranges | "0-2", "3-5", "6+" | ghost-analyst, phantom, plan-format, architecture |
| Max score | "16" or "0-16" | ghost-analyst, phantom, architecture |
| Dimension names | "File Count", "Component Count", "Requirement Clarity", "Risk Level", "New Patterns", "Dependencies" | ghost-analyst, architecture |
| Weight notation | "2x" for File Count and Risk Level | ghost-analyst, architecture |
| Phase grouping | "### Phase N: {Name}" format | plan-format, revenant |
| Milestone | "**Milestone**:" | plan-format, revenant |
| Phase Verification | "Phase {N} Verification" | plan-format, revenant |
| Backward compat | "flat task list" / "single implicit phase" | plan-format, revenant |
| Failure analysis | "Failure Analysis (MANDATORY)" | revenant, architecture |

### Step 2: Verify Flow Consistency

Trace the end-to-end flow and verify each handoff:

1. **ghost-analyst → Phantom**: Analyst writes complexity score to `.kiro/notepads/{plan-name}/pre-analysis.md`. Phantom reads it in Phase 0.7. Verify:
   - Analyst's output format includes `### Complexity Score` with Score, Tier, Breakdown, Justification
   - Phantom's Phase 0.7 reads from the same notepad path
   - Phantom extracts the same fields (Score and Tier)

2. **Phantom → plan-format**: Phantom generates plans using the template. Verify:
   - Phantom references plan-format.md for template
   - Lightweight plans use the Lightweight template from plan-format.md
   - Full plans use phase grouping from plan-format.md
   - Complexity score appears in the status line format

3. **plan-format → Revenant**: Revenant parses plans. Verify:
   - Revenant's Phase 1 detects `### Phase N:` headers (matching plan-format.md)
   - Revenant handles flat task lists (matching plan-format.md backward compat)
   - Revenant reads `Phase {N} Verification` commands (matching plan-format.md)
   - Revenant checks milestones (matching plan-format.md)

4. **architecture.md ↔ all files**: Architecture describes the system. Verify:
   - Flow diagrams match actual phase numbers in phantom.md and revenant.md
   - Agent descriptions match actual capabilities
   - Pattern descriptions match actual behavior

### Step 3: Verify No Broken Cross-References

Check that no file references a section, phase, or concept that doesn't exist in the target file:

```bash
# Check phantom.md references to plan-format.md
rg "plan-format" .kiro/prompts/phantom.md

# Check revenant.md references to plan structure
rg "Phase.*Verification|Milestone" .kiro/prompts/revenant.md

# Check architecture.md references to phases
rg "Phase 0\.7|Phase 0\.5" .kiro/steering/omk/architecture.md
```

### Step 4: Verify Backward Compatibility Consistency

Ensure all files agree on backward compatibility behavior:
- plan-format.md: "Plans without phase grouping (flat task lists) are still valid"
- revenant.md: "Flat task list → treat all tasks as a single implicit phase"
- architecture.md: "Backward compatible: flat task lists treated as single implicit phase"

### Step 5: Fix Any Inconsistencies Found

For each inconsistency found:
1. Determine the "source of truth" (usually the file that defines the concept)
2. Update the other files to match
3. Document the fix

**Source of truth hierarchy**:
- Scoring system: ghost-analyst.md (defines it)
- Plan format: plan-format.md (defines it)
- Routing logic: phantom.md (defines it)
- Execution logic: revenant.md (defines it)
- Documentation: architecture.md (describes all of the above — must match)

## Files to Change

| File | Action | Changes |
|------|--------|---------|
| `.kiro/prompts/ghost-analyst.md` | Verify (fix if needed) | Terminology, output format |
| `.kiro/steering/omk/plan-format.md` | Verify (fix if needed) | Tier names, score ranges, phase format |
| `.kiro/prompts/phantom.md` | Verify (fix if needed) | Tier names, score ranges, notepad paths, template references |
| `.kiro/prompts/revenant.md` | Verify (fix if needed) | Phase format parsing, milestone/verification references |
| `.kiro/steering/omk/architecture.md` | Verify (fix if needed) | All descriptions match actual behavior |

## Tests

### Terminology Consistency
- **Test**: Verify identical terminology across all files
- **Pattern**: rg for each term across all 5 files
- **Coverage**: Tier names, score ranges, dimension names

### Flow Consistency
- **Test**: Trace handoffs between files
- **Pattern**: Verify producer output format matches consumer input expectations
- **Coverage**: End-to-end data flow

## Acceptance Criteria
- [ ] Tier names ("No Plan", "Lightweight", "Full Plan") are identical across all files that reference them
- [ ] Score ranges ("0-2", "3-5", "6+") are identical across all files that reference them
- [ ] Max score "16" is consistent across ghost-analyst.md and architecture.md
- [ ] Dimension names and weights are consistent between ghost-analyst.md and architecture.md
- [ ] Phase grouping format (`### Phase N:`) is consistent between plan-format.md and revenant.md
- [ ] Milestone and Phase Verification terminology is consistent between plan-format.md and revenant.md
- [ ] Backward compatibility language is consistent across plan-format.md, revenant.md, and architecture.md
- [ ] Notepad paths for complexity score handoff are consistent between ghost-analyst.md and phantom.md
- [ ] Architecture flow diagrams match actual phase numbers in phantom.md and revenant.md
- [ ] No broken cross-references between files
- [ ] All validation commands pass

## Validation Commands

```bash
# === Terminology Consistency ===

# Tier names across all files
for term in "No Plan" "Lightweight" "Full Plan"; do
  echo "=== Checking: $term ==="
  rg "$term" .kiro/prompts/ghost-analyst.md .kiro/prompts/phantom.md .kiro/steering/omk/plan-format.md .kiro/steering/omk/architecture.md
done

# Score ranges across all files
for range in "0-2" "3-5"; do
  echo "=== Checking: $range ==="
  rg "$range" .kiro/prompts/ghost-analyst.md .kiro/prompts/phantom.md .kiro/steering/omk/plan-format.md .kiro/steering/omk/architecture.md
done

# Max score
rg "16" .kiro/prompts/ghost-analyst.md .kiro/steering/omk/architecture.md | rg -v "^Binary"

# === Flow Consistency ===

# Analyst output format matches Phantom's expected input
rg "### Complexity Score" .kiro/prompts/ghost-analyst.md
rg "Complexity Score" .kiro/prompts/phantom.md

# Phase format matches between plan-format and revenant
rg "### Phase" .kiro/steering/omk/plan-format.md
rg "Phase.*headers|### Phase" .kiro/prompts/revenant.md

# Milestone terminology
rg "Milestone" .kiro/steering/omk/plan-format.md .kiro/prompts/revenant.md

# Phase Verification terminology
rg "Phase.*Verification" .kiro/steering/omk/plan-format.md .kiro/prompts/revenant.md

# === Backward Compatibility ===

# All files agree on backward compat
rg -i "flat task|backward|implicit phase" .kiro/steering/omk/plan-format.md .kiro/prompts/revenant.md .kiro/steering/omk/architecture.md

# === Architecture Accuracy ===

# Phase 0.7 referenced in architecture
rg "Phase 0\.7|Routing" .kiro/steering/omk/architecture.md

# Phase-level execution referenced in architecture
rg "phase.level|phase boundary" .kiro/steering/omk/architecture.md
```

## Notes
- This is the integration task — it catches issues that individual task tests miss
- The source of truth hierarchy is important: if ghost-analyst.md says "0-16" and architecture.md says "0-15", ghost-analyst.md wins
- Terminology consistency is critical for prompt engineering — LLMs are sensitive to wording differences
- This task may result in zero changes if all previous tasks were implemented consistently, or it may require several small fixes
- Run this task AFTER Task 07 (architecture docs) since architecture.md is the most likely source of inconsistencies
