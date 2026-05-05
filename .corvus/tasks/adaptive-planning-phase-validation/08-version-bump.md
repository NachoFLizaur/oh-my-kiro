# 08. Bump Package Version to 0.5.0

## Meta
- **ID**: adaptive-08
- **Feature**: adaptive-planning-phase-validation
- **Phase**: 3
- **Priority**: P2
- **Depends On**: []
- **Effort**: S (15min)
- **Tags**: [implementation, version, package]
- **Requires UX/DX Review**: false

## Objective
Bump the package.json version from 0.4.0 to 0.5.0 to reflect the addition of adaptive planning depth and phase-level validation features.

## Context
The user requirement specifies bumping the package version to 0.5.0. This is a minor version bump (0.4.0 -> 0.5.0) appropriate for feature additions that don't break backward compatibility. The adaptive planning and phase-level validation features are significant enough to warrant a minor version increment.

**User Requirements (immutable)**:
- Bump package version to 0.5.0

## Deliverables
- Modified `package.json` with version field updated to `0.5.0`

## Implementation Steps

### Step 1: Update version field in package.json

Change the `"version"` field in `package.json` from `"0.4.0"` to `"0.5.0"`:

```json
{
  "name": "oh-my-kiro",
  "version": "0.5.0",
  ...
}
```

This is a single-line change. Do NOT modify any other fields in package.json.

## Files to Change

| File | Action | Changes |
|------|--------|---------|
| `package.json` | Modify | Change `"version": "0.4.0"` to `"version": "0.5.0"` |

## Acceptance Criteria
- [ ] package.json `version` field is `"0.5.0"`
- [ ] No other fields in package.json are modified
- [ ] package.json is valid JSON
- [ ] All validation commands pass

## Validation Commands

```bash
# Verify version is 0.5.0
rg '"version": "0.5.0"' package.json

# Verify package.json is valid JSON
cat package.json | python3 -c "import sys, json; json.load(sys.stdin); print('Valid JSON')"

# Verify name is still correct (no other changes)
rg '"name": "oh-my-kiro"' package.json
```

## Notes
- This is a trivial change but is tracked as a separate task per user requirement
- Minor version bump (0.4.0 -> 0.5.0) follows semver conventions for feature additions
- No other package.json fields should change
