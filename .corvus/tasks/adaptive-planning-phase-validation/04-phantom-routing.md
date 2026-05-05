# 04. Add Complexity-Based Routing Logic to Phantom

## Meta
- **ID**: adaptive-04
- **Feature**: adaptive-planning-phase-validation
- **Phase**: 2
- **Priority**: P1
- **Depends On**: [adaptive-01]
- **Effort**: L (2-2.5h)
- **Tags**: [implementation, prompt-engineering, phantom, routing]
- **Requires UX/DX Review**: true

## Objective
Add routing logic to Phantom that reads ghost-analyst's complexity score and routes to the appropriate plan depth tier: No Plan (0-2, advise Wraith), Lightweight (3-5, minimal plan), or Full Plan (6+, current full workflow).

## Context
After Task 01, ghost-analyst produces a complexity score (0-16) with every pre-analysis. Phantom currently always runs the full planning workflow (Phases 0-4) regardless of request complexity. This task adds a routing decision after Phase 0.5 (pre-analysis) that determines the plan depth based on the score.

**User Requirements (immutable)**:
- Three routing tiers: No Plan (0-2), Lightweight (3-5), Full Plan (6+)
- Routing maps to existing agents: Wraith=direct, Phantom=planner
- ~70% fewer subagent invocations target

**Key constraint**: Phantom cannot programmatically switch to Wraith. For "No Plan" tier, Phantom must advise the user to switch to Wraith. For "Lightweight" tier, Phantom generates a simplified plan (skipping research/interview phases).

## Deliverables
- Modified `.kiro/prompts/phantom.md` with routing decision after Phase 0.5
- New Phase 0.7 (Routing Decision) between pre-analysis and research
- Modified Phase 3 (Plan Generation) to support Lightweight plan template
- Updated workflow phase transitions

## Implementation Steps

### Step 1: Add Phase 0.7 — Routing Decision

Insert a new phase between Phase 0.5 (Pre-Analysis) and Phase 1 (Research). Place it after the Phase 0.5 section (after line 56):

```markdown
### Phase 0.7: Routing Decision
**Trigger**: Pre-analysis complete (Phase 0.5 done), complexity score available
**Actions**:
1. Read ghost-analyst's pre-analysis from `.kiro/notepads/{plan-name}/pre-analysis.md`
2. Extract the **Complexity Score** section (Score and Tier)
3. Route based on tier:

| Score | Tier | Action |
|-------|------|--------|
| 0-2 | No Plan | Tell the user: "This request scores {N}/16 — it's straightforward enough for direct execution. Switch to Wraith (`ctrl+e`) for immediate handling." Provide a brief summary of what Wraith should do. **STOP** — do not proceed to Phase 1. |
| 3-5 | Lightweight | Skip Phase 1 (Research) and Phase 2 (Interview). Go directly to Phase 3 with the Lightweight plan template. Use only the Analyst's pre-analysis as context. |
| 6+ | Full Plan | Proceed to Phase 1 (Research) as normal. Full workflow. |

4. Inform the user of the routing decision: "Complexity score: {N}/16 — generating a {tier} plan."
**Transition**:
- Score 0-2: → Done (advise Wraith)
- Score 3-5: → Phase 3 (Lightweight plan generation)
- Score 6+: → Phase 1 (Research)
```

### Step 2: Update Phase 0.5 Transition

Change the Phase 0.5 transition line (around line 56) from:
```
**Transition**: → Phase 1 when pre-analysis complete
```
to:
```
**Transition**: → Phase 0.7 (Routing Decision) when pre-analysis complete
```

### Step 3: Update Phase 1 Trigger

Update Phase 1's trigger (around line 59) to reflect that it's only reached for Full Plan tier:
```
**Trigger**: Routing decision = Full Plan (score 6+)
```

### Step 4: Modify Phase 3 for Plan Depth Tiers

Update Phase 3 (Plan Generation) to handle both Lightweight and Full plans. Add a conditional at the start of Phase 3 actions (around line 99):

```markdown
### Phase 3: Plan Generation
**Trigger**: All information gathered (Full Plan) OR routing decision = Lightweight (score 3-5)
**Actions**:
1. **Determine plan template based on routing tier**:
   - **Lightweight (3-5)**: Use the Lightweight Plan Template from `.kiro/steering/omk/plan-format.md`. Include only: TL;DR, Tasks (flat list), Acceptance Criteria. Skip: Context, Work Objectives, Scope, Execution Strategy, Verification Strategy, References, Notes.
   - **Full Plan (6+)**: Use the complete template from `.kiro/steering/omk/plan-format.md`. Include all sections. Use phase grouping for tasks when there are 4+ tasks.
2. Generate the plan using the appropriate template
3. Incorporate Analyst's directives into the plan structure (from pre-analysis)
4. Include acceptance criteria Analyst suggested (from pre-analysis)
5. Include the complexity score in the plan's status line: `*Complexity: {score}/16 — {tier}*`
6. Save as `.kiro/plans/.draft-{name}.md`
7. Present plan summary to user for review
**Transition**: → Phase 3.5 when plan draft is ready
```

### Step 5: Update the Subagent Invocation Summary

Add a note about reduced subagent invocations in the Subagent Delegation section (around line 142). After the Available Subagents table:

```markdown
### Invocation Efficiency
| Tier | Subagents Invoked | Phases Run |
|------|-------------------|------------|
| No Plan (0-2) | 1 (ghost-analyst only) | 0, 0.5, 0.7 |
| Lightweight (3-5) | 1 (ghost-analyst only) | 0, 0.5, 0.7, 3, 3.5?, 4 |
| Full Plan (6+) | 2-4 (analyst + explorer + researcher + validator?) | 0, 0.5, 0.7, 1, 2, 3, 3.5?, 4 |

> **~70% fewer invocations**: A Lightweight plan uses 1 subagent instead of 3-4, and skips 2 phases (Research + Interview). A No Plan route uses 1 subagent and stops immediately.
```

### Step 6: Update MUST DO Rules

Add to the MUST DO section:
```markdown
- ALWAYS read the complexity score from ghost-analyst's pre-analysis before proceeding past Phase 0.5
- ALWAYS route based on the complexity score — do not override the tier without user consent
- ALWAYS inform the user of the routing decision and complexity score
- ALWAYS use the Lightweight template for score 3-5 plans
- ALWAYS include the complexity score in the plan's status line
```

### Step 7: Update MUST NOT DO Rules

Add to the MUST NOT DO section:
```markdown
- NEVER skip the routing decision (Phase 0.7) — it determines the entire workflow
- NEVER generate a Full Plan for a score 0-2 request — advise Wraith instead
- NEVER run Research (Phase 1) or Interview (Phase 2) for Lightweight plans — the Analyst's pre-analysis is sufficient
- NEVER switch to Wraith programmatically — advise the user to switch manually
```

## Files to Change

| File | Action | Changes |
|------|--------|---------|
| `.kiro/prompts/phantom.md` | Modify | Add Phase 0.7, update Phase 0.5 transition, update Phase 1 trigger, modify Phase 3 for tiers, add invocation efficiency table, update rules |

## Tests

### Routing Logic Verification
- **Test**: Verify Phase 0.7 exists with correct routing table
- **Pattern**: Check for all three tiers with correct score ranges and actions
- **Coverage**: Routing decision, tier definitions, transitions

### Phase Transition Verification
- **Test**: Verify phase transitions are updated correctly
- **Pattern**: Phase 0.5 → 0.7, Phase 0.7 → (Done | Phase 3 | Phase 1)
- **Coverage**: Workflow flow, no dead ends

## Acceptance Criteria
- [ ] phantom.md contains a `### Phase 0.7: Routing Decision` section
- [ ] Phase 0.7 defines three routing tiers with correct score ranges: 0-2, 3-5, 6+
- [ ] Score 0-2 advises user to switch to Wraith (does NOT proceed to Phase 1)
- [ ] Score 3-5 skips Phase 1 (Research) and Phase 2 (Interview), goes to Phase 3
- [ ] Score 6+ proceeds to Phase 1 (Research) as normal
- [ ] Phase 0.5 transition updated to point to Phase 0.7
- [ ] Phase 1 trigger updated to reflect Full Plan only
- [ ] Phase 3 handles both Lightweight and Full Plan templates
- [ ] Lightweight plans use simplified template (TL;DR, Tasks, Acceptance Criteria only)
- [ ] Full Plans use complete template with phase grouping for 4+ tasks
- [ ] Complexity score included in plan status line
- [ ] Invocation efficiency table shows ~70% reduction for Lightweight/No Plan
- [ ] MUST DO rules enforce routing decision
- [ ] MUST NOT DO rules prevent skipping routing or overriding tiers
- [ ] Existing Phase 3.5 (High Accuracy Review) and Phase 4 (Finalization) are unchanged
- [ ] All validation commands pass

## Validation Commands

```bash
# Verify Phase 0.7 exists
rg "### Phase 0\.7" .kiro/prompts/phantom.md

# Verify routing tiers in Phase 0.7
rg "0-2.*No Plan|No Plan.*0-2" .kiro/prompts/phantom.md
rg "3-5.*Lightweight|Lightweight.*3-5" .kiro/prompts/phantom.md
rg "6\+.*Full Plan|Full Plan.*6\+" .kiro/prompts/phantom.md

# Verify Wraith advice for No Plan tier
rg -i "wraith" .kiro/prompts/phantom.md | rg -i "ctrl\+e|switch"

# Verify Phase 0.5 transition updated
rg "Phase 0\.7" .kiro/prompts/phantom.md

# Verify Phase 3 handles both templates
rg -i "lightweight" .kiro/prompts/phantom.md

# Verify complexity in status line
rg "Complexity:" .kiro/prompts/phantom.md

# Verify invocation efficiency
rg "Invocation Efficiency" .kiro/prompts/phantom.md

# Verify existing phases still present
rg "### Phase 0:" .kiro/prompts/phantom.md && \
rg "### Phase 0\.5:" .kiro/prompts/phantom.md && \
rg "### Phase 1:" .kiro/prompts/phantom.md && \
rg "### Phase 2:" .kiro/prompts/phantom.md && \
rg "### Phase 3:" .kiro/prompts/phantom.md && \
rg "### Phase 3\.5:" .kiro/prompts/phantom.md && \
rg "### Phase 4:" .kiro/prompts/phantom.md
```

## Notes
- Phantom CANNOT switch agents programmatically — "No Plan" routing is advisory only
- The Lightweight plan skips Research and Interview but still runs Pre-Analysis (ghost-analyst) — this is the minimum for quality
- Phase 3.5 (High Accuracy Review) is still available for Lightweight plans — user's choice
- The routing decision is transparent to the user — they see the score and tier
- If the user disagrees with the routing, they can override (e.g., "I want a full plan for this")
- The ~70% reduction comes from: No Plan = 1 subagent vs 3-4, Lightweight = 1 subagent vs 3-4
