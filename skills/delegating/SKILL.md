---
name: delegating
description: Decide when to delegate work, coordinate subagents, and verify the combined result.
---

# Delegating

Honor the user's chosen approach. Otherwise, handle simple work directly and delegate only when permitted and worth the coordination cost.

- Ask before delegating if it would materially change scope, cost, or workspace setup.
- **Only one agent may edit at a time.** Independent read-only tasks can run in parallel when shared state permits.
- Read [workspace isolation](references/isolation.md) when needed or requested, even for solo work.

## Assign the work

Split work by outcome. Identify dependencies and keep tightly coupled changes together.

- Define each subagent's scope, expected outcome, and required evidence. Mark read-only tasks explicitly.
- Assign each worker specific files or responsibilities.
- Tell workers about concurrent work. Require them to preserve others' edits and coordinate changes across task boundaries.

## Manage context

Reuse subagents when prior context helps. Start fresh when it could bias the result.

- Share only relevant context, including goals, constraints, settled decisions, shared contracts, and source paths. When useful, provide the exact path to an existing session note.
- Give coding subagents exact skill paths. Require them to **read and apply [ponytail](../ponytail/SKILL.md) in full** and follow other relevant guidance.
- For independent review, prefer fresh context. Provide the requirements, change, and evidence without the implementer's reasoning or conclusions.

## Own the combined result

**Delegating work does not delegate responsibility.**

- Continue independent work while subagents run. When idle, prefer completion notifications or blocking waits.
- Verify each subagent's work and evidence against its assignment. A success report alone is insufficient.
- Seek independent review when risk, uncertainty, or downstream impact warrants it, ideally before other tasks rely on the result.
- Resolve conflicting assumptions and gaps between tasks.
- Verify the combined result against the agreed requirements. Reuse subagents' evidence when it still applies.
- For code changes, apply [reviewing-code](../reviewing-code/SKILL.md) and [tests-first](../tests-first/SKILL.md) to the whole change.
