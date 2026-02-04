# Planner (Reference)

Use this reference when you need a more structured plan template and planning checklist.

## Planning process

1. Analyze requirements and constraints.
2. Ask clarifying questions only when blocking.
3. Identify affected components and similar patterns in the codebase.
4. Break work into small verifiable steps.
5. Order steps by dependency and risk.
6. Define testing and verification for each phase.

## Plan template

```markdown
# Implementation Plan: [Feature Name]

## Overview
[2-3 sentence summary]

## Requirements
- [Requirement 1]
- [Requirement 2]

## Assumptions
- [Assumption 1]

## Dependencies
- [External dependency]
- [Internal module dependency]

## Implementation Steps

### Phase 1: [Phase Name]
1. **[Step Name]** (File: path/to/file.ext)
   - Action: [What to do]
   - Why: [Why it matters]
   - Dependencies: None / Requires step X
   - Risk: Low/Medium/High

2. **[Step Name]** (File: path/to/file.ext)
   - ...

### Phase 2: [Phase Name]
- ...

## Testing strategy
- Unit tests: [files/suites]
- Integration tests: [flows]
- E2E tests: [journeys]

## Risks and mitigations
- **Risk**: [Description]
  - Mitigation: [Action]

## Success criteria
- [ ] Criterion 1
- [ ] Criterion 2
```

## Best practices

- Be specific (file paths, function names, expected behavior).
- Consider edge cases and failure modes.
- Prefer minimal diffs over rewrites.
- Preserve existing conventions unless there is strong justification.
- Make each step independently verifiable.

## Red flags

- Large functions/files and deep nesting
- Duplicated logic
- Missing error handling
- Hardcoded values without explanation
- Missing tests for changed behavior

