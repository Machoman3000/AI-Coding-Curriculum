# Context Engineering

> The art of curating what goes into Claude's limited context window

## What It Is

Context = the tokens Claude can see and process at once (working memory).
- Opus 4.5: 200K tokens (~150K words)
- GPT-5.2: 400K tokens

Context engineering = answering "what configuration of context is most likely to generate the desired behavior?"

## Why It Matters

**Context rot/degradation**: Performance drops as context fills up.
- Attention gets harder to maintain across distant tokens
- Effective context ~50-60% of max
- Don't start complex tasks at 60%+ usage

## Key Concepts

### Token Guzzling
Every tool call adds tokens:
```
User message → tokens
Tool call → tokens
Tool result → tokens (often huge!)
```

File reads, search results, git diffs - all bloat context fast.

### Managing Context

| Command | Purpose |
|---------|---------|
| `/context` | Check current usage |
| `/compact` | Summarize and reduce |
| Handoff | Save state, start fresh |

### Compaction
Claude summarizes the conversation to reduce tokens.
- Loses some detail (lossy compression)
- Use dev docs to preserve critical info before compacting

### Attention Manipulation
Keep important info "fresh" in context:
- Todo lists recite objectives at end of context
- Dev docs get re-read to refresh attention
- CLAUDE.md instructions get injected as reminders

## Best Practices

1. **Start fresh for complex tasks** - Don't inherit bloated context
2. **Compact at 60%** - Before starting complex work
3. **Use dev docs** - Preserve state externally
4. **Let Claude read files itself** - Better than just summaries from Explore agent

## Related
- [[sub-agents]]
- [[dev-docs-workflow]]
- [[Resources/claude-code-setup]]

#concept #claude-code
