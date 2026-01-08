# Dev Docs Workflow

> Prevent Claude from losing the plot during complex tasks

Source: [Claude Code is a Beast](https://www.reddit.com/r/ClaudeCode/comments/1oivs81/claude_code_is_a_beast_tips_from_6_months_of/)

## The Problem
Claude is like an extremely confident junior dev with amnesia. For large features, it can lose track of the plan mid-implementation.

## The Solution: Dev Docs

### Starting Large Tasks

After exiting plan mode with an approved plan:

1. **Create Task Directory**
```bash
mkdir -p ~/project/dev/active/[task-name]/
```

2. **Create Three Documents**

| File | Purpose |
|------|---------|
| `[task-name]-plan.md` | The accepted plan |
| `[task-name]-context.md` | Key files, decisions, learnings |
| `[task-name]-tasks.md` | Checklist of work items |

3. **Update Regularly**
- Mark tasks complete immediately
- Add context as you discover it
- Note decisions and why they were made

### Continuing Tasks

When resuming work:
1. Check `/dev/active/` for existing tasks
2. Read all three files before proceeding
3. Update "Last Updated" timestamps

### Before Compaction

Run `/update-dev-docs` or manually:
1. Note relevant context with next steps
2. Mark completed tasks
3. Add any new tasks discovered
4. Then compact or start new session
5. Just say "continue" in new session

---

## Slash Commands

### /dev-docs
Creates strategic plan with three files:
- Gathers context efficiently
- Analyzes project structure
- Creates comprehensive structured plan
- Generates plan, context, and tasks files

### /update-dev-docs
Updates before compaction:
- Notes relevant context
- Marks completed tasks
- Adds new tasks
- Records next steps

### /handoff
For ending sessions cleanly:
- Summarize what happened
- Note key decisions
- List next steps
- Ready for pickup later

---

## Example Task Structure

```
dev/active/add-user-auth/
├── add-user-auth-plan.md
│   ├── Executive Summary
│   ├── Phase 1: Database schema
│   ├── Phase 2: API endpoints
│   ├── Phase 3: Frontend forms
│   └── Success Metrics
│
├── add-user-auth-context.md
│   ├── Key Files
│   │   ├── src/models/user.ts
│   │   └── src/routes/auth.ts
│   ├── Decisions Made
│   │   └── Using JWT over sessions because...
│   └── Last Updated: 2025-01-07
│
└── add-user-auth-tasks.md
    ├── [x] Create User model
    ├── [x] Add password hashing
    ├── [ ] Create login endpoint
    └── [ ] Add JWT middleware
```

---

## When to Use Dev Docs

**Use for:**
- Features taking > 1 hour
- Multi-file changes
- Anything you might need to pause and resume
- Complex refactoring

**Skip for:**
- Quick fixes
- Single-file changes
- Tasks completable in one session

---

## Related
- [[claude-code-setup]]
- [[Concepts/context-engineering]]
- [[Concepts/dev-docs-workflow]]

#workflow #claude-code #planning
