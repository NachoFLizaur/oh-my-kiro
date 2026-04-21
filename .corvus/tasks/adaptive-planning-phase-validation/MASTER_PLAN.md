# Adaptive Planning Depth + Phase-Level Validation - Master Plan

**Objective**: Add complexity-based plan routing and phase-level validation to oh-my-kiro, reducing subagent invocations by ~70% while maintaining quality gates.
**Status**: [ ] Planning | [ ] In Progress | [x] Complete
**Created**: 2026-04-21
**Last Updated**: 2026-04-21
**Total Tasks**: 11
**Estimated Effort**: 12-16 hours
**Test Preference**: `tests_enabled: true, tests_deferred: true`

> **Test Mode**: Tests are deferred. Phase 4 quality gates run in acceptance-only mode (verify criteria without executing tests). Phase 5 final validation runs the full test suite for the first time. Since this is a prompt-engineering project, "tests" means structured manual verification via `rg`/`cat` shell commands.

---

## Progress Summary

| Phase | Status | Tasks | Effort | Notes |
|-------|--------|-------|--------|-------|
| Phase 1: Foundation | [x] | 3 | 3-4h | Complexity scoring + plan format phase grouping + tests |
| Phase 2: Routing & Execution | [x] | 3 | 4-6h | Phantom routing + Revenant phase-level validation + tests |
| Phase 3: Documentation & Version | [x] | 3 | 3-4h | Architecture docs + version bump + tests |
| Phase 4: Integration Verification | [x] | 2 | 2-3h | Cross-file consistency + tests |

---

## Execution Strategy

Two interconnected improvements are implemented bottom-up: first the building blocks (complexity scoring in ghost-analyst, phase grouping in plan-format), then the consumers (routing in Phantom, phase-level execution in Revenant), then documentation and version bump, and finally cross-file consistency verification. Each phase builds on the previous -- complexity scores drive routing decisions, and phase-grouped plans enable phase-level validation.

### Parallel Opportunities
- Tasks 01 and 02 can run in parallel (no dependencies -- ghost-analyst scoring and plan-format are independent files)
- Task 07 (architecture docs) and Task 08 (version bump) can run in parallel

### Critical Path
01 (scoring) -> 04 (phantom routing) -> 05 (revenant phase-level) -> 07 (architecture docs) -> 10 (cross-file consistency)

---

## Phase 1: Foundation (3-4h)

| Order | Task ID | File | Description | Type | Status |
|-------|---------|------|-------------|------|--------|
| 1 | adaptive-01 | `01-complexity-scoring.md` | Add 6-dimension complexity scoring to ghost-analyst | impl | [x] |
| 2 | adaptive-02 | `02-plan-format-phases.md` | Add phase grouping structure to plan-format.md | impl | [x] |
| 3 | adaptive-03 | `03-phase-1-tests.md` | Phase 1 tests -- verify scoring and format changes | **test** | [x] |

**Milestone**: ghost-analyst produces a complexity score (0-16) with every analysis, and plan-format.md supports optional phase grouping with backward-compatible task structure.
**Test Coverage**: Tasks 01, 02

**Files Created/Modified**:
- `.kiro/prompts/ghost-analyst.md` -- Add "6. Complexity Score" analysis category with 6-dimension heuristic
- `.kiro/steering/omk/plan-format.md` -- Add phase grouping structure to Tasks section template

---

## Phase 2: Routing & Execution (4-6h)

| Order | Task ID | File | Description | Type | Status |
|-------|---------|------|-------------|------|--------|
| 4 | adaptive-04 | `04-phantom-routing.md` | Add complexity-based routing logic to Phantom | impl | [x] |
| 5 | adaptive-05 | `05-revenant-phase-validation.md` | Replace per-task execution with phase-level validation in Revenant | impl | [x] |
| 6 | adaptive-06 | `06-phase-2-tests.md` | Phase 2 tests -- verify routing and phase-level execution | **test** | [x] |

**Milestone**: Phantom reads ghost-analyst's complexity score and routes to appropriate plan depth (No Plan/Lightweight/Full). Revenant executes tasks in phase batches with a single quality gate per phase boundary.
**Test Coverage**: Tasks 04, 05

**Files Created/Modified**:
- `.kiro/prompts/phantom.md` -- Add routing decision after Phase 0.5, modify Phase 3 for plan depth tiers
- `.kiro/prompts/revenant.md` -- Rewrite Phase 2 execution loop for phase-level batching and validation

---

## Phase 3: Documentation & Version (3-4h)

| Order | Task ID | File | Description | Type | Status |
|-------|---------|------|-------------|------|--------|
| 7 | adaptive-07 | `07-architecture-docs.md` | Update architecture.md with adaptive planning and phase-level validation patterns | impl | [x] |
| 8 | adaptive-08 | `08-version-bump.md` | Bump package.json version to 0.5.0 | impl | [x] |
| 9 | adaptive-09 | `09-phase-3-tests.md` | Phase 3 tests -- verify documentation accuracy and version bump | **test** | [x] |

**Milestone**: Architecture documentation accurately describes the new adaptive planning and phase-level validation patterns. Package version is 0.5.0.
**Test Coverage**: Tasks 07, 08

**Files Created/Modified**:
- `.kiro/steering/omk/architecture.md` -- Add Adaptive Planning + Phase-Level Validation sections
- `package.json` -- Bump version from 0.4.0 to 0.5.0

---

## Phase 4: Integration Verification (2-3h)

| Order | Task ID | File | Description | Type | Status |
|-------|---------|------|-------------|------|--------|
| 10 | adaptive-10 | `10-cross-file-consistency.md` | Verify and fix cross-file references, terminology, and flow consistency | impl | [x] |
| 11 | adaptive-11 | `11-phase-4-tests.md` | Phase 4 tests -- verify cross-file consistency across all modified files | **test** | [x] |

**Milestone**: All six modified files use consistent terminology, reference each other correctly, and the system flows coherently end-to-end. Tier definitions, score ranges, and phase-level concepts are aligned across ghost-analyst, phantom, revenant, plan-format, and architecture.
**Test Coverage**: Tasks 10

**Files Created/Modified**:
- `.kiro/prompts/ghost-analyst.md` -- Cross-reference verification
- `.kiro/prompts/phantom.md` -- Terminology alignment
- `.kiro/prompts/revenant.md` -- Terminology alignment
- `.kiro/steering/omk/plan-format.md` -- Cross-reference verification
- `.kiro/steering/omk/architecture.md` -- Cross-reference verification

---

## Dependencies

```
Phase 1 (Foundation):
  01, 02 (parallel) -> 03 (tests)

Phase 2 (Routing & Execution):
  01 -> 04 (phantom needs scoring output format)
  02 -> 05 (revenant needs phase grouping format)
  04, 05 -> 06 (tests)

Phase 3 (Documentation & Version):
  04, 05 -> 07 (architecture needs to document new patterns)
  07, 08 (parallel) -> 09 (tests)

Phase 4 (Integration Verification):
  07 -> 10 (consistency check needs all content finalized)
  10 -> 11 (tests)
```

---

## Exit Criteria

- [x] All tasks marked complete
- [x] All acceptance criteria verified
- [x] ghost-analyst produces a complexity score (0-16) in its output
- [x] Phantom routes to 3 tiers based on complexity score: No Plan (0-2), Lightweight (3-5), Full Plan (6+)
- [x] plan-format.md supports phase grouping with backward compatibility
- [x] Revenant executes tasks in phase batches with one quality gate per phase boundary
- [x] architecture.md documents both new patterns
- [x] All modified files use consistent terminology and cross-references
- [x] Existing plans without phase grouping still work (backward compatibility)
- [x] package.json version is 0.5.0

---

## Files Summary

### Files to Create
_None -- all changes modify existing files._

### Files to Modify
| File | Tasks | Changes |
|------|-------|---------|
| `.kiro/prompts/ghost-analyst.md` | 01, 10 | Add 6th analysis category: Complexity Score with 6-dimension heuristic |
| `.kiro/steering/omk/plan-format.md` | 02, 10 | Add phase grouping structure to Tasks section, maintain backward compat |
| `.kiro/prompts/phantom.md` | 04, 10 | Add routing decision after pre-analysis, modify plan generation for 3 tiers |
| `.kiro/prompts/revenant.md` | 05, 10 | Rewrite Phase 2 for phase-level batching and validation |
| `.kiro/steering/omk/architecture.md` | 07, 10 | Add Adaptive Planning + Phase-Level Validation sections |
| `package.json` | 08 | Bump version from 0.4.0 to 0.5.0 |

---

## Quick Reference

```
 1. adaptive-01  Complexity scoring in ghost-analyst       [x]
 2. adaptive-02  Phase grouping in plan-format             [x]
 3. adaptive-03  Phase 1 tests                             [x]
 4. adaptive-04  Phantom routing logic                     [x]
 5. adaptive-05  Revenant phase-level validation            [x]
 6. adaptive-06  Phase 2 tests                             [x]
 7. adaptive-07  Architecture documentation                [x]
 8. adaptive-08  Version bump to 0.5.0                     [x]
 9. adaptive-09  Phase 3 tests                             [x]
10. adaptive-10  Cross-file consistency                    [x]
11. adaptive-11  Phase 4 tests                             [x]
```

**Progress**: 11/11 tasks complete (100%)

---

## Risk Assessment

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| Breaking existing plans without phase grouping | High | Medium | Backward-compatible design: phase grouping is optional in plan-format, Revenant detects and handles both formats |
| Phantom can't programmatically switch to Wraith | Medium | High | Routing is advisory: Phantom tells user to use Wraith for score 0-2, or generates different plan depths structurally |
| ghost-analyst has no `use_subagent` tool | Low | Low | Complexity scoring is self-contained -- analyst assesses from its own analysis, no external tools needed |
| Revenant's "subagents lie" pattern lost in rewrite | High | Medium | Explicitly preserve verification at phase boundary -- verify ALL tasks in the phase, not just the last one |
| Inconsistent terminology across 6 files | Medium | Medium | Task 10 is dedicated to cross-file consistency verification as a separate phase |
| Complexity score gaming (always high/low) | Low | Low | Scoring rubric has clear dimension definitions with examples; analyst prompt enforces honest assessment |

---

## References

- Corvus-AI v0.7.2 complexity scoring: 6-dimension heuristic (File Count 2x, Component Count, Requirement Clarity, Risk Level 2x, New Patterns, Dependencies), max 16
- Corvus-AI phase-level validation: batch tasks per phase, one quality gate at boundary, FAILURE_ANALYSIS before fixes, max 3 iterations
- Oh-my-openagent IntentGate: classifies user intent before every action (similar routing concept)
- Current oh-my-kiro files: ghost-analyst.md (133 lines), phantom.md (327 lines), revenant.md (378 lines), plan-format.md (146 lines), architecture.md (234 lines)
- ghost-analyst.json resources: currently `conventions.md` and `plan-format.md` (may benefit from `architecture.md` for better complexity assessment -- noted in Task 10)

---

## Learnings Log

### Feature Summary
**Date**: 2026-04-21
**Effort**: ~12-16h estimated, executed within range with 0 fix iterations
**Iterations**: 0 across all 4 phases (all passed on first attempt)
**Files Modified**: 6 (ghost-analyst.md, plan-format.md, phantom.md, revenant.md, architecture.md, package.json)
**Files Created**: 0

### Key Learnings

#### 1. Detailed Implementation Steps Eliminate Fix Iterations
Providing exact markdown content blocks with line number references in task files resulted in zero fix iterations across 11 tasks. For prompt-engineering projects, the implementer benefits from copy-paste-ready content more than abstract instructions.

#### 2. Cross-File Consistency Deserves Its Own Phase
Task 10 (cross-file consistency) was the most valuable integration task. In multi-file prompt-engineering projects, terminology drift and broken handoffs between files are the most common failure mode. A dedicated consistency phase with a source-of-truth hierarchy prevents this systematically.

#### 3. Source-of-Truth Hierarchy Resolves Conflicts
Explicitly defining which file is authoritative for each concept (ghost-analyst owns scoring, phantom owns routing, plan-format owns template structure, revenant owns execution logic, architecture describes all) eliminated ambiguity during cross-file verification.

#### 4. Shell-Based Content Tests Work Well for Prompt Engineering
Using `rg` (ripgrep) commands organized in named test specification tables provided structured, repeatable verification for markdown files. The pattern of `verify_{concept}_{aspect}` naming made tests traceable to acceptance criteria.

#### 5. Bottom-Up Implementation Order Prevents Circular Dependencies
Building blocks first (scoring heuristic, plan format), then consumers (routing logic, execution loop), then documentation, then integration verification — each phase had stable inputs from the previous phase.

#### 6. Immutable User Requirements as Anchors Prevent Scope Drift
Every task file included a "User Requirements (immutable)" section. The three-tier routing (0-2, 3-5, 6+) was consistent across all 6 files because it was anchored to an immutable requirement repeated in every task.

#### 7. Backward Compatibility Must Be Designed, Not Assumed
Explicitly designing backward compatibility (flat task lists as "single implicit phase") and documenting it in multiple files prevented breaking existing plans. The backward compatibility note appeared in plan-format.md, revenant.md, and architecture.md.

### Reusable Patterns

| Pattern | Location | Purpose | When to Reuse |
|---------|----------|---------|---------------|
| 6-Dimension Scoring Heuristic | `.kiro/prompts/ghost-analyst.md` §6 | Weighted multi-dimension complexity scoring (0-16) | Any system needing tiered routing based on request complexity |
| Phase-Grouped Plan Format | `.kiro/steering/omk/plan-format.md` Tasks section | Optional phase grouping with milestones and phase verification | Plans with 4+ tasks that benefit from batch execution |
| Routing Decision Phase | `.kiro/prompts/phantom.md` Phase 0.7 | Lightweight decision phase that routes to different workflow depths | Multi-step workflows where early classification skips expensive phases |
| Cross-File Consistency Checklist | Task 10 template | Terminology matrix + flow tracing + source-of-truth hierarchy | Any multi-file prompt-engineering or documentation project |
| Shell-Based Content Test Suite | Phase test tasks (03, 06, 09, 11) | Named `rg` commands in test specification tables | Prompt-engineering projects without traditional test frameworks |

### Estimate Accuracy
- **Estimated**: 12-16h
- **Actual**: Within range (likely ~12h given zero rework)
- **Variance**: Accurate — prompt-engineering tasks are faster than code tasks due to no compilation/runtime errors
- **Recommendation**: For future pure prompt-engineering features of similar scope (6 files, 11 tasks), estimate 10-14h

### Improvement Opportunities
1. **Add negative tests** — Verify removed content is actually gone (e.g., "five categories" should NOT appear after update to "six categories")
2. **Tighter effort estimates for prompt-engineering** — No compilation/runtime means faster execution; narrow the range
3. **Don't mix trivial tasks with substantial tasks in the same phase** — Version bump (15min) alongside architecture docs (1.5h) inflated Phase 3's apparent complexity
4. **Flag advisory-only routing as a UX risk** — The "No Plan" tier can only advise users to switch agents, not do it programmatically; this should be a prominent risk, not a footnote
