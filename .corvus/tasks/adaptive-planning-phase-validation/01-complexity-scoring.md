# 01. Add 6-Dimension Complexity Scoring to ghost-analyst

## Meta
- **ID**: adaptive-01
- **Feature**: adaptive-planning-phase-validation
- **Phase**: 1
- **Priority**: P1
- **Depends On**: []
- **Effort**: M (1.5-2h)
- **Tags**: [implementation, prompt-engineering, ghost-analyst]
- **Requires UX/DX Review**: true

## Objective
Add a 6th analysis category "Complexity Score" to ghost-analyst that produces a numeric score (0-16) using a 6-dimension heuristic, enabling downstream routing decisions by Phantom.

## Context
ghost-analyst currently has 5 analysis categories (Hidden Intentions, Ambiguities, Risks, Missing Acceptance Criteria, Directives for Plan Generation). This task adds a 6th category inspired by Corvus-AI's complexity scoring system. The score will be consumed by Phantom in Task 04 to route requests to the appropriate plan depth tier.

**User Requirements (immutable)**:
- Complexity scoring inspired by Corvus-AI 6-dimension heuristic (max 16)
- Three routing tiers: No Plan (0-2), Lightweight (3-5), Full Plan (6+)

## Deliverables
- Modified `.kiro/prompts/ghost-analyst.md` with new "6. Complexity Score" analysis category
- Updated output format template to include complexity score section
- Updated MUST DO/MUST NOT DO rules to enforce scoring

## Implementation Steps

### Step 1: Add the 6th Analysis Category

Insert a new `### 6. Complexity Score` section after the existing `### 5. Directives for Plan Generation` section (after line 68 in ghost-analyst.md). The section should define the 6-dimension heuristic:

```markdown
### 6. Complexity Score

Rate the request across 6 dimensions to produce a numeric complexity score. This score drives Phantom's routing decision — determining whether the request needs no plan, a lightweight plan, or a full plan.

#### Dimensions

| Dimension | Weight | 0 (Low) | 1 (Medium) | 2 (High) |
|-----------|--------|---------|------------|----------|
| File Count | 2x | 1-2 files | 3-5 files | 6+ files |
| Component Count | 1x | 1 component | 2-3 components | 4+ components |
| Requirement Clarity | 1x | Crystal clear | Some ambiguity | Vague or conflicting |
| Risk Level | 2x | No breaking changes | Minor risk | Breaking changes likely |
| New Patterns | 1x | Uses existing patterns | Minor adaptation | New pattern needed |
| Dependencies | 1x | No dependencies | Internal deps | External/cross-cutting deps |

**Scoring**: Sum all dimensions (weighted). Range: 0-16.
- **0-2**: No Plan needed — route to Wraith for direct execution
- **3-5**: Lightweight Plan — minimal research, focused task list
- **6+**: Full Plan — full research, interview, and structured plan

#### How to Score
1. Assess each dimension independently based on your analysis
2. Apply weights (File Count and Risk Level count double)
3. Sum the weighted scores
4. Report the total, the tier, and a one-line justification

**Be honest, not conservative.** A simple rename across 2 files is a 0-2, not a 6+. Score what the request IS, not what it COULD become.
```

### Step 2: Update the Output Format Template

In the output format section (starting around line 74), add the complexity score block to the template. Insert it after the `### Recommended Research Targets` section and before the closing triple backticks:

```markdown
### Complexity Score
- **Score**: {N}/16
- **Tier**: {No Plan (0-2) | Lightweight (3-5) | Full Plan (6+)}
- **Breakdown**:
  - File Count: {0|1|2} x2 = {0|2|4}
  - Component Count: {0|1|2} x1 = {0|1|2}
  - Requirement Clarity: {0|1|2} x1 = {0|1|2}
  - Risk Level: {0|1|2} x2 = {0|2|4}
  - New Patterns: {0|1|2} x1 = {0|1|2}
  - Dependencies: {0|1|2} x1 = {0|1|2}
- **Justification**: {One sentence explaining why this score is appropriate}
```

### Step 3: Update MUST DO Rules

Add to the MUST DO section (around line 118):
```markdown
- MUST score every request on all 6 complexity dimensions — no shortcuts
- MUST include the complexity score in the structured output format
- MUST be honest about complexity — don't inflate scores for simple requests
```

### Step 4: Update MUST NOT DO Rules

Add to the MUST NOT DO section (around line 128):
```markdown
- MUST NOT skip the complexity score — it drives Phantom's routing decision
- MUST NOT default to "Full Plan" tier — score each dimension independently
```

### Step 5: Update the Category Count Reference

Update the introductory text that says "five categories" to "six categories":
- Line 23: Change "these five categories" to "these six categories"
- Line 130: Change "5 analysis categories" to "6 analysis categories" (if referenced)

## Files to Change

| File | Action | Changes |
|------|--------|---------|
| `.kiro/prompts/ghost-analyst.md` | Modify | Add 6th analysis category, update output format, update rules, update category count |

## Tests

### Manual Verification
- **Test**: Read the modified ghost-analyst.md and verify the scoring rubric is complete
- **Pattern**: Check all 6 dimensions are defined with 0/1/2 levels and correct weights
- **Coverage**: Scoring system, output format, rules

### Consistency Check
- **Scenario**: Verify the output format template includes the Complexity Score section
- **Validation**: The template should show Score, Tier, Breakdown, and Justification fields

## Acceptance Criteria
- [ ] ghost-analyst.md contains a `### 6. Complexity Score` section with 6 dimensions
- [ ] Each dimension has 3 levels (0, 1, 2) with clear descriptions
- [ ] File Count and Risk Level have 2x weight; others have 1x weight
- [ ] Maximum possible score is 16 (verified: 2x2 + 1x2 + 1x2 + 2x2 + 1x2 + 1x2 = 4+2+2+4+2+2 = 16)
- [ ] Three routing tiers are defined: No Plan (0-2), Lightweight (3-5), Full Plan (6+)
- [ ] Output format template includes Complexity Score section with Score, Tier, Breakdown, Justification
- [ ] MUST DO rules include scoring enforcement
- [ ] MUST NOT DO rules prevent skipping or inflating scores
- [ ] Category count reference updated from "five" to "six"
- [ ] Existing 5 categories are unchanged (no regressions)
- [ ] All validation commands pass

## Validation Commands

```bash
# Verify the file exists and has the new section
rg "### 6\. Complexity Score" .kiro/prompts/ghost-analyst.md

# Verify all 6 dimensions are present
rg "File Count|Component Count|Requirement Clarity|Risk Level|New Patterns|Dependencies" .kiro/prompts/ghost-analyst.md

# Verify the three routing tiers
rg "No Plan.*0-2|Lightweight.*3-5|Full Plan.*6\+" .kiro/prompts/ghost-analyst.md

# Verify output format includes complexity score
rg "### Complexity Score" .kiro/prompts/ghost-analyst.md

# Verify category count updated
rg "six categories" .kiro/prompts/ghost-analyst.md

# Verify max score is 16
rg "0-16|max.*16|16" .kiro/prompts/ghost-analyst.md

# Verify existing categories still present
rg "### 1\. Hidden Intentions|### 2\. Ambiguities|### 3\. Risks|### 4\. Missing Acceptance|### 5\. Directives" .kiro/prompts/ghost-analyst.md
```

## Notes
- The scoring system is self-contained — ghost-analyst doesn't need external tools or subagents to compute it
- ghost-analyst only has access to `conventions.md` and `plan-format.md` as resources; the scoring is based on the analyst's own assessment of the user request
- The score is advisory — Phantom will read it from the notepad and make the routing decision
- Corvus-AI uses 4 tiers (No Plan, Lightweight, Standard, Spec-Driven) but user requirement specifies 3 tiers mapping to existing agents
- Weight distribution: 2x for File Count and Risk Level because these are the strongest predictors of plan complexity
