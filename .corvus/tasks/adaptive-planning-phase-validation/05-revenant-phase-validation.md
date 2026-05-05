# 05. Replace Per-Task Execution with Phase-Level Validation in Revenant

## Meta
- **ID**: adaptive-05
- **Feature**: adaptive-planning-phase-validation
- **Phase**: 2
- **Priority**: P1
- **Depends On**: [adaptive-02]
- **Effort**: L (2-3h)
- **Tags**: [implementation, prompt-engineering, revenant, phase-validation]
- **Requires UX/DX Review**: true

## Objective
Rewrite Revenant's Phase 2 (Task Execution Loop) to batch-execute all tasks in a plan phase, then run a single quality gate at the phase boundary — replacing the current per-task delegation-and-verify cycle.

## Context
Revenant currently delegates and verifies tasks one at a time (Step 1-5 loop per task). This is thorough but expensive — each task triggers a separate subagent invocation for implementation and potentially another for review. Phase-level validation batches all tasks in a phase, delegates them sequentially to ghost-implementer, then runs ONE verification pass at the phase boundary.

**User Requirements (immutable)**:
- Phase-level validation instead of per-task validation
- ~70% fewer subagent invocations target
- Preserve the "subagents lie" verification pattern at phase level

**Key constraint**: The "subagents lie, verify everything" principle MUST be preserved — it just moves from per-task to per-phase. Verification is MORE thorough at phase boundaries (verifies ALL tasks in the phase), not less.

## Deliverables
- Rewritten Phase 2 in `.kiro/prompts/revenant.md` with phase-level execution loop
- Updated Phase 1 (Plan Analysis) to detect phase grouping
- Backward compatibility for flat task lists (treated as single phase)
- Updated error handling for phase-level failures

## Implementation Steps

### Step 1: Update Phase 1 (Plan Analysis) for Phase Detection

Add phase detection to Phase 1 actions (around line 57). After parsing the plan structure, add:

```markdown
3. Detect plan structure:
   - **Phase-grouped**: Plan has `### Phase N:` headers → execute phase-by-phase
   - **Flat task list**: No phase headers → treat all tasks as a single implicit phase
   - **Lightweight plan**: Status line contains `Lightweight` → single phase, simplified verification
4. Report detected structure: "{N} phases with {M} total tasks" or "{M} tasks (flat list, single phase)"
```

### Step 2: Rewrite Phase 2 — Phase-Level Execution Loop

Replace the current Phase 2 (lines 69-127 approximately) with the new phase-level execution loop:

```markdown
### Phase 2: Phase-Level Execution Loop
**Trigger**: Execution confirmed
**For each phase in the plan** (or single implicit phase for flat task lists):

#### Step 1: Read Phase Context
Before starting a phase, read accumulated wisdom:
- `.kiro/notepads/{plan-name}/decisions.md` — key decisions so far
- `.kiro/notepads/{plan-name}/progress.md` — what's been done
- The phase's milestone and task list from the plan

#### Step 2: Batch-Delegate Phase Tasks
For each unchecked task (`- [ ]`) in the current phase, delegate to **ghost-implementer** sequentially:

Use the 6-section delegation format:
```
TASK: {exact task description from the plan — quote the checkbox item}
EXPECTED OUTCOME: {specific files created/modified}
REQUIRED TOOLS: read, write, shell
MUST DO: {task requirements from the plan}. This is task {N} of {M} in Phase {P}.
MUST NOT DO: Modify files not listed in the task. Deviate from plan scope.
CONTEXT: Plan: {plan name}. Phase {P}: {phase name}. Task {N} of {M} in this phase. Inherited wisdom: {key decisions and learnings from notepad}. Previous tasks in this phase: {list of completed tasks and their outcomes}.
```

> **IMPORTANT**: Do NOT verify individual tasks during batch delegation. Verification happens at the phase boundary (Step 3). However, if a subagent reports an obvious catastrophic failure (e.g., "file not found", "syntax error that blocks all subsequent tasks"), you MAY pause and address it before continuing.

**If your delegation prompt is under 15 lines, it's TOO SHORT.** Be specific. Include file paths, line numbers, patterns to follow. Pass context from previous tasks in the same phase.

#### Step 3: Phase Boundary Verification — "Subagents Lie"
After ALL tasks in the phase are delegated, run the phase quality gate:

1. **Run phase verification command**: Execute the `Phase {N} Verification` command from the plan
2. **Run individual task verifications**: Execute EACH task's `Verify` command in the phase
3. **Read changed files**: Spot-check files modified in this phase for obvious issues
4. **Check phase milestone**: Is the milestone condition met?

**All 4 checks must pass for the phase to be considered complete.**

#### Step 4: Handle Phase Results

**If phase verification PASSES**:
1. Check off ALL tasks in the phase (`- [ ]` → `- [x]`)
2. Append to `.kiro/notepads/{plan-name}/progress.md`:
   ```
   ### Phase {P}: {Phase Name} — COMPLETE
   Tasks completed: {list}
   Files changed: {list}
   Key decisions: {any notable choices}
   Milestone: {milestone status}
   ```
3. Report phase completion to user
4. Proceed to next phase

**If phase verification FAILS**:
1. **Failure Analysis (MANDATORY)**: Before ANY fix attempt, analyze the root cause:
   - Which specific verification(s) failed?
   - Which task(s) in the phase are responsible?
   - Is it a single task failure or a cascading issue?
2. **Targeted Fix**: Re-delegate ONLY the failing task(s) to ghost-implementer with failure context:
   ```
   TASK: Fix failing verification for task {N} in Phase {P}
   EXPECTED OUTCOME: {specific verification command} passes
   REQUIRED TOOLS: read, write, shell
   MUST DO: Address root cause: {analysis}. Run verification after fix: {command}.
   MUST NOT DO: Modify tasks that passed verification. Change approach without reason.
   CONTEXT: Phase {P} verification failed. Root cause: {analysis}. Error: {details}. Other tasks in phase passed: {list}.
   ```
3. **Re-verify the entire phase** (not just the fixed task)
4. **Max 3 iterations per phase**: If phase still fails after 3 fix cycles, mark failing tasks as `- [!]` and report to user

#### Step 5: Optional Phase Review
For critical or high-risk phases, delegate review to **ghost-reviewer**:
```
TASK: Review Phase {P}: {Phase Name} implementation
EXPECTED OUTCOME: Code review report with PASS or ISSUES_FOUND verdict
REQUIRED TOOLS: read, shell
MUST DO: Review ALL files changed in this phase. Run verification commands. Check code quality across the phase.
MUST NOT DO: Modify any files. Fix issues directly.
CONTEXT: Phase {P} tasks: {list}. Files changed: {list}. Phase milestone: {milestone}.
```

**Transition**: → Phase 3 when all phases processed
```

### Step 3: Update the Task Routing Decision

Update the Task Routing Decision section (around line 158) to reflect phase-level execution:

```markdown
### Task Routing Decision
```
For each phase:
  Do I need to understand the codebase first?
    YES → ghost-explorer for the phase, then ghost-implementer per task
    NO → ghost-implementer per task
  After all tasks in phase, run phase verification
  Did phase verification pass?
    YES → check off all tasks, proceed to next phase
    NO → failure analysis, targeted fix (max 3 iterations)
  Is this phase critical?
    YES → ghost-reviewer for phase review
    NO → skip review
  Am I stuck (2+ failed phase iterations)?
    YES → ghost-oracle for debugging escalation
    NO → continue
```
```

### Step 4: Update Error Handling Section

Replace the current error handling (around line 259) with phase-level error handling:

```markdown
## Error Handling

When a phase verification fails:

1. **Failure Analysis (MANDATORY)**: Identify root cause BEFORE any fix attempt
   - Which verification(s) failed?
   - Which task(s) caused the failure?
   - Is it isolated or cascading?
2. **First fix attempt**: Re-delegate failing task(s) with failure context
3. **Re-verify entire phase**: Run ALL phase verifications again
4. **On second failure**: **Consult ghost-oracle** for debugging escalation
5. **Third fix attempt**: Re-delegate with Oracle's recommended approach
6. **On third failure**: Mark failing tasks as `- [!]` and report to user

**Report format for failed phases:**
```
Phase {P}: {Phase Name} — FAILED after 3 iterations
  Failed verifications: {list}
  Root cause: {analysis}
  Tasks affected: {list}
  Oracle advice: {summary, if consulted}
  Suggested action: {recommendation}
```

> **CRITICAL**: Failure analysis is MANDATORY before every fix attempt. Never re-delegate without understanding WHY the previous attempt failed.
```

### Step 5: Update the MUST DO / MUST NOT DO Rules

Add to MUST DO:
```markdown
- ALWAYS execute tasks in phase batches — delegate all tasks in a phase before verifying
- ALWAYS run phase verification after ALL tasks in a phase are delegated
- ALWAYS perform failure analysis before any fix attempt — understand the root cause first
- ALWAYS re-verify the ENTIRE phase after a fix (not just the fixed task)
- ALWAYS pass context from previous tasks in the same phase to subsequent delegations
```

Update MUST NOT DO — change the existing rule about batching:
```markdown
- NEVER verify individual tasks during batch delegation — verification happens at phase boundaries
- NEVER attempt a fix without failure analysis — "no analysis = no fix"
- NEVER re-verify only the fixed task — re-verify the entire phase
- NEVER exceed 3 fix iterations per phase — escalate to user after 3 failures
```

Remove or update the existing rule:
```
OLD: - NEVER batch multiple tasks into one delegation — ONE task per subagent
NEW: - NEVER batch multiple tasks into one subagent call — delegate tasks sequentially within a phase, but verify at the phase boundary
```

### Step 6: Update Progress Reporting

Update the progress reporting section to reflect phase-level reporting:

```markdown
## Progress Reporting

After each phase:
```
Phase {P}/{Total}: {Phase Name} — VERIFIED
   Tasks completed: {N}
   Delegated to: ghost-implementer ({N} calls)
   Files changed: {list}
   Phase verification: {command} → PASS
   Milestone: {milestone status}
```

At completion:
```
Plan Complete: {plan name}
   Phases completed: {N}/{Total}
   Tasks completed: {N}/{Total}
   Tasks failed: {N}
   Files created: {list}
   Files modified: {list}
   Subagent invocations: {count} (vs ~{estimated old count} with per-task verification)
```
```

## Files to Change

| File | Action | Changes |
|------|--------|---------|
| `.kiro/prompts/revenant.md` | Modify | Update Phase 1 for phase detection, rewrite Phase 2 for phase-level execution, update error handling, update routing, update rules, update progress reporting |

## Tests

### Phase-Level Execution Verification
- **Test**: Verify Phase 2 describes batch delegation followed by phase boundary verification
- **Pattern**: Check for "Phase Boundary Verification" and "Batch-Delegate" terminology
- **Coverage**: Core execution loop change

### Backward Compatibility Verification
- **Test**: Verify flat task lists are handled as single implicit phase
- **Pattern**: Check for "flat task list" and "single implicit phase" references
- **Coverage**: Backward compatibility

### Failure Analysis Verification
- **Test**: Verify failure analysis is mandatory before fixes
- **Pattern**: Check for "MANDATORY" and "failure analysis" in error handling
- **Coverage**: Quality gate preservation

## Acceptance Criteria
- [ ] Revenant Phase 2 describes phase-level execution (batch delegate, then verify at boundary)
- [ ] Phase 1 detects plan structure: phase-grouped, flat task list, or lightweight
- [ ] Flat task lists are treated as a single implicit phase (backward compatibility)
- [ ] Phase boundary verification includes: phase verification command, individual task verifications, file spot-checks, milestone check
- [ ] "Subagents lie" principle is preserved at phase level (verify ALL tasks after batch delegation)
- [ ] Failure analysis is MANDATORY before any fix attempt
- [ ] Max 3 fix iterations per phase before escalating to user
- [ ] Ghost-oracle consultation recommended after 2+ failed iterations
- [ ] Context from previous tasks in same phase is passed to subsequent delegations
- [ ] Progress reporting updated for phase-level granularity
- [ ] MUST DO rules enforce phase-level execution pattern
- [ ] MUST NOT DO rules prevent per-task verification during batch delegation
- [ ] Old "NEVER batch multiple tasks" rule updated to reflect new pattern
- [ ] Existing Phase 0, Phase 1, Phase 3, Phase 4 structure preserved (only Phase 2 rewritten)
- [ ] All validation commands pass

## Validation Commands

```bash
# Verify Phase 2 rewritten for phase-level execution
rg "Phase-Level Execution" .kiro/prompts/revenant.md

# Verify batch delegation terminology
rg "Batch-Delegate|batch.delegate" .kiro/prompts/revenant.md

# Verify phase boundary verification
rg "Phase Boundary Verification" .kiro/prompts/revenant.md

# Verify backward compatibility
rg "flat task list|single implicit phase" .kiro/prompts/revenant.md

# Verify failure analysis is mandatory
rg "Failure Analysis.*MANDATORY|MANDATORY.*Failure Analysis" .kiro/prompts/revenant.md

# Verify max 3 iterations
rg "3 iterations|3 fix" .kiro/prompts/revenant.md

# Verify "subagents lie" preserved
rg -i "subagents lie" .kiro/prompts/revenant.md

# Verify phase detection in Phase 1
rg "phase.grouped|Phase.*headers|flat task" .kiro/prompts/revenant.md

# Verify existing phases preserved
rg "### Phase 0:" .kiro/prompts/revenant.md && \
rg "### Phase 1:" .kiro/prompts/revenant.md && \
rg "### Phase 3:" .kiro/prompts/revenant.md && \
rg "### Phase 4:" .kiro/prompts/revenant.md

# Verify oracle consultation still referenced
rg "ghost-oracle" .kiro/prompts/revenant.md
```

## Notes
- The biggest risk is losing the "subagents lie" verification pattern — it MUST be preserved at phase boundaries
- Phase-level verification is actually MORE thorough than per-task: it verifies ALL tasks together, catching integration issues
- The ~70% reduction in subagent invocations comes from: no per-task ghost-reviewer calls, no per-task verification cycles
- Catastrophic failures during batch delegation (e.g., file not found) can still be addressed immediately — the "no individual verification" rule has an escape hatch
- Context passing between tasks in the same phase is critical — each delegation should include what previous tasks accomplished
- The old rule "NEVER batch multiple tasks into one delegation" changes meaning: tasks are still delegated one-at-a-time to ghost-implementer, but verification is batched at the phase boundary
