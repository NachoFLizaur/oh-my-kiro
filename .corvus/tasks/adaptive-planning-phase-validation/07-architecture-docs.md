# 07. Update Architecture Documentation

## Meta
- **ID**: adaptive-07
- **Feature**: adaptive-planning-phase-validation
- **Phase**: 3
- **Priority**: P2
- **Depends On**: [adaptive-04, adaptive-05]
- **Effort**: M (1-1.5h)
- **Tags**: [implementation, prompt-engineering, documentation, architecture]
- **Requires UX/DX Review**: true

## Objective
Update architecture.md to document the new Adaptive Planning (complexity-based routing) and Phase-Level Validation patterns, ensuring the architecture document accurately reflects the system's current behavior.

## Context
architecture.md is the central reference for oh-my-kiro's design. After Tasks 01, 02, 04, and 05, the system has two new architectural patterns that need documentation: (1) complexity-based routing in the planning flow, and (2) phase-level validation in the execution flow. The architecture doc must be updated to reflect these changes accurately.

**User Requirements (immutable)**:
- Complexity scoring inspired by Corvus-AI 6-dimension heuristic (max 16)
- Three routing tiers: No Plan (0-2), Lightweight (3-5), Full Plan (6+)
- Phase-level validation instead of per-task
- ~70% fewer subagent invocations target

## Deliverables
- Modified `.kiro/steering/omk/architecture.md` with two new Architectural Patterns sections
- Updated Planning Flow diagram to show routing decision
- Updated Plan Execution Flow diagram to show phase-level execution

## Implementation Steps

### Step 1: Add Adaptive Planning Pattern

Add a new subsection under `## Architectural Patterns` (after the existing patterns, around line 233). Insert before or after the Oracle Consultation Pattern:

```markdown
### Adaptive Planning (Complexity-Based Routing)
Ghost-analyst scores every request on 6 dimensions (File Count 2x, Component Count, Requirement Clarity, Risk Level 2x, New Patterns, Dependencies) producing a score from 0-16. Phantom reads this score and routes to the appropriate plan depth:

| Score | Tier | Workflow | Subagents Used |
|-------|------|----------|----------------|
| 0-2 | No Plan | Phantom advises user to switch to Wraith for direct execution | 1 (ghost-analyst) |
| 3-5 | Lightweight | Phantom generates minimal plan (TL;DR + Tasks + Acceptance Criteria), skipping Research and Interview phases | 1 (ghost-analyst) |
| 6+ | Full Plan | Full planning workflow: Research, Interview, Plan Generation with phase grouping | 2-4 (analyst + explorer + researcher + validator) |

**Key design decisions**:
- Scoring is self-contained in ghost-analyst (no external tools needed)
- Routing is advisory for "No Plan" tier (Phantom can't switch agents programmatically)
- User can override the routing decision
- ~70% fewer subagent invocations for Lightweight and No Plan tiers
```

### Step 2: Add Phase-Level Validation Pattern

Add another subsection under `## Architectural Patterns`:

```markdown
### Phase-Level Validation
Revenant executes plan tasks in phase batches rather than one-at-a-time. All tasks in a phase are delegated sequentially to ghost-implementer, then ONE quality gate runs at the phase boundary.

**Execution flow per phase**:
1. Read phase context (accumulated wisdom from notepad)
2. Delegate each task in the phase to ghost-implementer (sequentially, with context passing)
3. Run phase boundary verification (phase verification command + all task verifications + file spot-checks + milestone check)
4. If pass: check off all tasks, proceed to next phase
5. If fail: mandatory failure analysis → targeted fix → re-verify entire phase (max 3 iterations)

**Key design decisions**:
- "Subagents lie" principle preserved at phase level (verify ALL tasks after batch delegation)
- Failure analysis is MANDATORY before any fix attempt
- Backward compatible: flat task lists (no phase headers) treated as single implicit phase
- Phase-level verification is more thorough than per-task (catches integration issues between tasks)
- Ghost-oracle consulted after 2+ failed iterations for debugging escalation
```

### Step 3: Update Planning Flow Diagram

Update the Planning Flow diagram (around line 128) to show the routing decision:

```markdown
### Planning Flow (Phantom)
```
User Request → Phantom
    ├── Phase 0: Read steering files
    ├── Phase 0.5: ghost-analyst (pre-plan analysis + complexity scoring) ← MANDATORY
    ├── Phase 0.7: Routing Decision (based on complexity score)
    │   ├── Score 0-2: → Advise Wraith (STOP)
    │   ├── Score 3-5: → Phase 3 (Lightweight plan)
    │   └── Score 6+: → Phase 1 (Full workflow)
    ├── Phase 1: ghost-explorer + ghost-researcher (research)
    ├── Phase 2: User interview
    ├── Phase 3: Plan generation (Lightweight or Full)
    ├── Phase 3.5: ghost-validator (optional validation)
    └── Phase 4: Finalization
         ↓
    Plan File (.kiro/plans/{name}.md)
```
```

### Step 4: Update Plan Execution Flow Diagram

Update the Plan Execution Flow diagram (around line 139) to show phase-level execution:

```markdown
### Plan Execution Flow (Revenant)
```
Plan File → Revenant
    ├── Phase 0: Plan selection
    ├── Phase 1: Plan analysis (detect phase grouping)
    ├── Phase 2: Phase-level execution loop
    │   For each phase:
    │   ├── Delegate tasks sequentially to ghost-implementer
    │   ├── Phase boundary verification (all tasks + milestone)
    │   ├── On failure: analysis → fix → re-verify (max 3)
    │   └── ghost-reviewer (optional phase review)
    ├── Phase 3: Plan verification (all acceptance criteria)
    └── Phase 4: Completion report
         ↓
    Completed Implementation
```
```

### Step 5: Update ghost-analyst Description

Update the ghost-analyst subagent description (around line 76) to mention complexity scoring:

```markdown
### ghost-analyst
**Specialization**: Pre-plan analysis, request assessment, and complexity scoring
- Analyzes user requests BEFORE plan generation
- Identifies hidden intentions, ambiguities, and risks
- **Scores request complexity on 6 dimensions (0-16) to drive routing decisions**
- Provides directives for plan generation
- Suggests acceptance criteria
- **Write restriction**: `.kiro/notepads/**` only
```

### Step 6: Update Phantom Description

Update the Phantom description (around line 14) to mention adaptive planning:

```markdown
### Phantom (The Planner)
**Role**: Interviews users, researches codebases, and generates detailed execution plans. **Routes requests to appropriate plan depth based on complexity scoring.**

**When to use**: 
- Complex features requiring research and planning
- When you want structured, reviewable plans before execution
- Multi-step workflows that benefit from upfront analysis
- **Any request that needs assessment** — Phantom will route simple requests to Wraith

**Key capabilities**:
- Pre-plan analysis via ghost-analyst (mandatory before every plan)
- **Complexity-based routing: No Plan (0-2), Lightweight (3-5), Full Plan (6+)**
- User requirement gathering through interactive interviews
- Codebase exploration via ghost-explorer delegation
- Research delegation to ghost-researcher for technical decisions
- Optional high-accuracy plan validation via ghost-validator
- Generates structured plan files at `.kiro/plans/{name}.md`
```

### Step 7: Update Revenant Description

Update the Revenant description (around line 31) to mention phase-level execution:

```markdown
### Revenant (The Plan Executor)
**Role**: Reads existing plans from disk and autonomously executes them through subagent delegation. **Executes tasks in phase batches with quality gates at phase boundaries.**

**Key capabilities**:
- Reads and parses plan files from `.kiro/plans/`
- **Detects plan structure: phase-grouped, flat task list, or lightweight**
- **Executes tasks in phase batches with phase boundary verification**
- Delegates implementation tasks to ghost-implementer
- Coordinates code reviews via ghost-reviewer
- Strategic consultation via ghost-oracle for architecture advice and debugging escalation
- Verifies completion and updates plan status
- **Never writes code directly** (restricted to `.kiro/` paths only)
```

## Files to Change

| File | Action | Changes |
|------|--------|---------|
| `.kiro/steering/omk/architecture.md` | Modify | Add 2 new Architectural Patterns, update 2 flow diagrams, update 3 agent descriptions |

## Tests

### Documentation Accuracy
- **Test**: Verify new patterns are documented with correct details
- **Pattern**: Check for Adaptive Planning and Phase-Level Validation sections
- **Coverage**: New architectural patterns

### Flow Diagram Accuracy
- **Test**: Verify flow diagrams reflect the new routing and execution patterns
- **Pattern**: Check for Phase 0.7, routing decision, phase-level execution in diagrams
- **Coverage**: Visual documentation

## Acceptance Criteria
- [ ] architecture.md contains "Adaptive Planning" pattern section with 6-dimension scoring description
- [ ] architecture.md contains "Phase-Level Validation" pattern section with execution flow
- [ ] Planning Flow diagram shows Phase 0.7 routing decision with 3 branches
- [ ] Plan Execution Flow diagram shows phase-level execution loop
- [ ] ghost-analyst description mentions complexity scoring
- [ ] Phantom description mentions complexity-based routing and 3 tiers
- [ ] Revenant description mentions phase-level execution
- [ ] Score ranges (0-2, 3-5, 6+) match those in phantom.md and plan-format.md
- [ ] ~70% fewer invocations claim is documented
- [ ] Existing architectural patterns (Notepad System, Write Restrictions, Oracle Consultation, Trusted Agents, MCP Integration) are unchanged
- [ ] All validation commands pass

## Validation Commands

```bash
# Verify Adaptive Planning pattern
rg "Adaptive Planning" .kiro/steering/omk/architecture.md

# Verify Phase-Level Validation pattern
rg "Phase-Level Validation" .kiro/steering/omk/architecture.md

# Verify routing decision in flow diagram
rg "Phase 0\.7|Routing Decision" .kiro/steering/omk/architecture.md

# Verify complexity scoring mentioned
rg "complexity scor" .kiro/steering/omk/architecture.md

# Verify three tiers
rg "No Plan|Lightweight|Full Plan" .kiro/steering/omk/architecture.md

# Verify phase-level execution in flow
rg "phase.level execution|Phase.*execution loop" .kiro/steering/omk/architecture.md

# Verify existing patterns preserved
rg "Notepad System" .kiro/steering/omk/architecture.md && \
rg "Write Restrictions" .kiro/steering/omk/architecture.md && \
rg "Oracle Consultation" .kiro/steering/omk/architecture.md && \
rg "Trusted Agents" .kiro/steering/omk/architecture.md && \
rg "MCP Integration" .kiro/steering/omk/architecture.md
```

## Notes
- architecture.md is a steering file read by agents on startup — accuracy is critical
- The flow diagrams use ASCII art — maintain the existing style
- Keep descriptions concise — architecture.md is a reference, not a tutorial
- The "~70% fewer invocations" claim should be qualified (applies to Lightweight and No Plan tiers)
