# Skills System

> On-demand domain expertise that loads when needed

## What It Is

A skill = folder with SKILL.md + optional resource files.

Location: `.claude/skills/[skill-name]/SKILL.md`

Claude loads skill content only when relevant (not upfront like CLAUDE.md).

## Why It Matters

- Keeps context clean until needed
- Domain expertise without bloating system prompt
- Can include code scripts as tools

## Structure

```
.claude/skills/frontend-design/
├── SKILL.md              # Main instructions (< 500 lines)
├── component-patterns.md  # Reference file
└── styling-guide.md       # Reference file
```

### SKILL.md Format

```markdown
---
name: frontend-design
description: Create distinctive frontend interfaces
---

[Instructions for when skill is activated]
```

## Auto-Activation

Combine with hooks to activate skills based on context:

```json
{
  "hooks": {
    "UserPromptSubmit": [{
      "matcher": "\\.(tsx|jsx|css)$",
      "command": "echo 'Consider using /frontend-design skill'"
    }]
  }
}
```

## Best Practices

1. **Keep SKILL.md < 500 lines** - Split into resource files
2. **Clear descriptions** - Help Claude know when to use
3. **Focused scope** - One domain per skill
4. **Check into git** - Share with team

## Built-in Example

The `frontend-design` plugin is just a skill:
- Loaded when building UI
- Has typography, color, motion guidelines
- Avoids "AI slop" aesthetics

## Related
- [[hooks-system]]
- [[Resources/claude-code-setup]]

#concept #claude-code
