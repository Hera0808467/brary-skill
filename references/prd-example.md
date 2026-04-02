# PRD Style Reference — Brary

## Structure Template

```
# [Feature Name] SPEC

## CONTACTS
| # | Role | Names |
|---|------|-------|
| 1 | PM | [names] |
| 2 | DEV | [names] |
| 3 | DESIGN | [names] |

## STATUS / CHANGELOG
| Date | Changed content | Editor |
|------|----------------|--------|
| ... | ... | ... |

## FEATURE OVERVIEW
[1-2 paragraph summary of what this feature does and why it matters]

## PRIORITIES
| # | Priority | Feature |
|---|----------|---------|
| 1 | P0 | ... |
| 2 | P0 | ... |
| 3 | P1 | ... |
| 4 | P2 | ... |

## FEATURE REQUIREMENTS

### Requirement 1: [Name]
[Definition first, then behavior, then edge cases]

### Requirement 2: [Name]
...

## OPEN ITEMS / TODO
- [ ] [item] — owner
```

## Key Principles

1. **Define before describe**: "New User Definition: Based on the existing system standard—users who first come to Office Agent for the past 7 days."
2. **Embed tech in product**: Don't separate "product spec" and "tech spec". Write "this Prompt will auto-append 'in Word' suffix" directly in the requirement.
3. **Ruthless P0**: If you have more than 6 P0 items, re-evaluate. P0 means "we don't ship without this."
4. **TODO with context**: Not just "TODO: fix this" but "TODO: detailed prompts for each capability (5 per each) — Huan"
5. **Changelog is mandatory**: Every edit gets a row. Future-you will thank past-you.
