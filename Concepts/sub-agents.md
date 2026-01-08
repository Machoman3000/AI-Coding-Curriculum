# Sub-Agents

> Specialized Claude instances for specific tasks

## What It Is

Sub-agents = separate Claude instances spawned by the main agent.
Created via the `Task` tool internally.

## Built-in Types

| Agent | Purpose | Context |
|-------|---------|---------|
| `Explore` | Fast file search | Fresh (no inherit) |
| `Plan` | Architecture planning | Inherits full context |
| `general-purpose` | Multi-step tasks | Inherits full context |

## Why It Matters

- **Explore**: Parallel searches without bloating main context
- **Plan**: Dedicated planning without execution
- **Custom**: Automate repeated workflows

## Explore Agent

Read-only file specialist:
- Uses Glob, Grep, Read
- Returns summary to main agent
- Great for broad searches

**Tip**: After Explore, tell Claude to read key files itself.
> "The model should read relevant files itself so context can attend to each other."

## Custom Sub-Agents

Create at `.claude/agents/[name].md`:

```markdown
---
name: code-simplifier
model: sonnet
---

You simplify code after implementation.

Guidelines:
- Remove dead code
- Simplify conditionals
- Improve naming
```

## Boris's Examples

- `code-simplifier` - Post-implementation cleanup
- `verify-app` - E2E testing instructions

## Spawning

Claude auto-spawns based on task, or you can direct:
- "Launch Explore agent with Sonnet"
- "Use the code-simplifier agent"

## Background Agents

Run in background with `run_in_background: true`:
- Monitor logs
- Watch for errors
- Long-running processes

## Related
- [[context-engineering]]
- [[Resources/claude-code-setup]]

#concept #claude-code
