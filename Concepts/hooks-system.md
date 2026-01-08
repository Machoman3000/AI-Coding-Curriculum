# Hooks System

> Run scripts at key moments in Claude's workflow

## What It Is

Hooks = shell commands that run before/after Claude actions.

Location: `.claude/settings.json` or global `~/.claude/settings.json`

## Hook Types

| Hook | When It Runs |
|------|--------------|
| `UserPromptSubmit` | User sends a message |
| `Stop` | Claude finishes responding |
| `PreToolUse` | Before a tool runs |
| `PostToolUse` | After a tool runs |

## Why It Matters

- Auto-format code after edits
- Play notification sounds
- Inject reminders
- Validate changes
- Trigger skill activation

## Examples

### Format Code After Edit
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "command": "prettier --write $FILE"
    }]
  }
}
```

### Notification When Done
```json
{
  "hooks": {
    "Stop": [{
      "command": "afplay /System/Library/Sounds/Glass.aiff"
    }]
  }
}
```

### Remind About Skills
```json
{
  "hooks": {
    "UserPromptSubmit": [{
      "matcher": "component|page|ui",
      "command": "echo '<system-reminder>Consider /frontend-design</system-reminder>'"
    }]
  }
}
```

## Matcher Patterns

- File patterns: `\\.(tsx|jsx)$`
- Tool names: `Edit|Write|Bash`
- Keywords in prompt: `component|page`

## Best Practices

1. **Keep fast** - Slow hooks hurt flow
2. **Use matchers** - Don't run on everything
3. **Team-share** - Check into `.claude/settings.json`
4. **Combine with skills** - Hook triggers skill reminder

## Related
- [[skills-system]]
- [[Resources/claude-code-setup]]

#concept #claude-code
