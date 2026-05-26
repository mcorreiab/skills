---
name: update-claude-md
description: Captures project conventions, patterns, and mistakes from the current session into CLAUDE.md to prevent recurrence in future sessions. Use when user says "update claude.md", "save what we learned", "document mistakes", "capture learnings", "update project memory", or wants to persist session knowledge.
allowed-tools: Read Write
---

Analyze this session and update CLAUDE.md with project-relevant knowledge.

## Steps

1. Read `CLAUDE.md` if it exists — note what's already there to avoid duplication
2. From the current session, identify:
   - Mistakes made and corrected (highest value)
   - Conventions discovered that aren't obvious from code
   - Project gotchas or non-obvious constraints
   - Architectural decisions with reasoning
4. Draft the additions and show the user before writing
5. Write to `CLAUDE.md` only after user approves

## What to capture

**Include:**
- "Don't do X" — recurrent mistakes with the reason why
- Non-obvious conventions (naming, patterns, file locations)
- Project-specific constraints (dependencies, team ownership, tooling quirks)
- Commands or workflows not in README

**Exclude:**
- Things obvious from reading the code
- Time-sensitive info (deadlines, WIP state, current bugs)
- Anything already covered in existing docs or comments

## Output format

Append new learnings under a `## Project conventions` section:

```markdown
## Project conventions

### Mistakes to avoid
- **[mistake]**: [what to do instead and why]

### Conventions
- **[convention]**: [rationale]
```

One line per entry. Specific and actionable beats general.
