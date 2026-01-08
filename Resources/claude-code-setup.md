# Claude Code Optimal Setup

> Based on Boris Cherny's workflow (creator of Claude Code) + community best practices

## Boris's Setup (Jan 2026)

Source: [Thread by @bcherny](https://x.com/bcherny/status/2007179832300581177)

### 1. Parallel Claudes
- Run 5 Claudes in parallel terminal tabs (numbered 1-5)
- Enable system notifications: [Terminal Config](https://code.claude.com/docs/en/terminal-config#iterm-2-system-notifications)
- Also run 5-10 on [claude.ai/code](https://claude.ai/code)
- Use `&` to hand off sessions to web
- Use `--teleport` to move between local/web

### 2. Model Choice
**Opus 4.5 with thinking for everything**
> "Even though it's bigger & slower than Sonnet, since you have to steer it less and it's better at tool use, it is almost always faster in the end."

### 3. CLAUDE.md Best Practices
- Keep under 200 lines (project-specific only)
- Check into git, team shares one file
- Update when Claude does something wrong
- Tag `@.claude` on PRs to add learnings

### 4. Plan Mode First
- Start most sessions with `shift+tab` twice
- Go back and forth until you like the plan
- Switch to auto-accept edits mode
- Good plan = 1-shot execution

### 5. Slash Commands
Location: `.claude/commands/`

Create commands for repeated "inner loop" workflows:
- Check into git so team can use them
- Claude can invoke them too

### 6. Custom Subagents
Location: `.claude/agents/`

Boris uses:
- `code-simplifier` - Simplify after Claude finishes
- `verify-app` - Detailed E2E testing instructions

### 7. Hooks
Boris uses a **PostToolUse hook** to format code:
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

### 8. Permissions (Not --dangerously-skip)
Use `/permissions` to pre-allow safe commands:
```
/permissions allow npm test
/permissions allow git status
```
Settings saved to `.claude/settings.json`

---

## Advanced Patterns (from Community)

### Dev Docs System
For large tasks, create a task directory:
```
dev/active/[task-name]/
├── [task-name]-plan.md     # Accepted plan
├── [task-name]-context.md  # Key files, decisions
└── [task-name]-tasks.md    # Checklist
```

See: [[dev-workflow]]

### Skills (Keep Under 500 Lines)
- Main SKILL.md under 500 lines
- Use resource files for detailed patterns
- Auto-activate via hooks

### Context Management
- Use `/context` to check usage
- Compact or handoff at 60% for complex tasks
- Update dev docs before compaction

---

## Quick Reference

| Action | Command/Shortcut |
|--------|-----------------|
| Plan mode | `shift+tab` × 2 |
| Check context | `/context` |
| Compact | `/compact` |
| Rewind | `Esc` × 2 or `/rewind` |
| Ultrathink | Type "ultrathink" in prompt |
| Background task | End prompt with `&` |

---

## Links
- [Claude Code Docs](https://code.claude.com/docs)
- [Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Context Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Example Repo](https://github.com/diet103/claude-code-infrastructure-showcase)

---

#claude-code #setup #reference
