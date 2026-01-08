# AI Workflow

> Map of Content for AI-assisted development practices.

## Tools
- [[Concepts/antigravity]]
- [[Concepts/claude-code]]
- [[Concepts/claude-md]]

## PRD (Product Requirements)
- [[Concepts/prd-basics]]
- [[Concepts/user-stories]]
- [[Concepts/success-metrics]]
- [[Templates/prd-template]]

## TDD (Test-Driven Development)
- [[Concepts/tdd-cycle]]
- [[Concepts/red-green-refactor]]
- [[Concepts/jest-basics]]
- [[Concepts/vitest-basics]]

## AI Best Practices
- [[Concepts/prompting-for-code]]
- [[Concepts/ai-code-review]]
- [[Concepts/iterative-development]]
- [[Concepts/context-management]]

## Claude Code Deep Dive
- [[Concepts/context-engineering]]
- [[Concepts/skills-system]]
- [[Concepts/hooks-system]]
- [[Concepts/dev-docs-workflow]]
- [[Concepts/sub-agents]]

## Workflow Patterns
- [[Concepts/prd-to-code]]
- [[Concepts/tdd-with-claude]]
- [[Concepts/ai-pair-programming]]

## Reference Guides
- [[Resources/claude-code-setup]] - Boris's optimal setup
- [[Resources/dev-workflow]] - Dev docs system

---

## Claude Code TDD Config

Add to your `CLAUDE.md`:

```markdown
When I ask you to implement a feature:
1. Write tests first
2. Show me failing tests
3. Implement minimal code to pass
4. Refactor while keeping tests green
```

---

## Resources
- [Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Antigravity](https://antigravity.google)
