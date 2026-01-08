# Dev Docs Workflow

> Keep Claude on track during complex tasks

## What It Is

External files that preserve task state across sessions/compaction.

## Why It Matters

Claude has "amnesia" - complex tasks drift without external memory.
Dev docs = external brain for multi-session work.

## The Three Files

Create in `dev/active/[task-name]/`:

| File | Purpose |
|------|---------|
| `[task]-plan.md` | Approved implementation plan |
| `[task]-context.md` | Key files, decisions, learnings |
| `[task]-tasks.md` | Checklist of work items |

## Workflow

### Starting
1. Get plan approved (Plan mode)
2. Create task directory
3. Save plan to plan.md
4. Create initial tasks.md

### During Work
- Update tasks.md immediately when completing items
- Add decisions to context.md
- Note discovered files

### Before Compaction
1. Run `/update-dev-docs`
2. Ensure current state is saved
3. Then compact or start new session
4. Say "continue" - Claude reads dev docs

### Completing
1. Move to `dev/completed/[task-name]/`
2. Or delete if not needed for reference

## Example

```
dev/active/add-auth/
├── add-auth-plan.md
│   - Phase 1: User model
│   - Phase 2: JWT middleware
│   - Phase 3: Login/signup routes
│
├── add-auth-context.md
│   - Key files: src/models/user.ts
│   - Decision: Using bcrypt for passwords
│   - Last updated: 2025-01-07
│
└── add-auth-tasks.md
    - [x] Create User schema
    - [x] Add password hashing
    - [ ] Create login route
```

## When to Use

**Use for:**
- Multi-hour features
- Multi-file changes
- Work spanning sessions

**Skip for:**
- Quick fixes
- Single-file edits

## Related
- [[context-engineering]]
- [[Resources/dev-workflow]]

#concept #workflow
