# Implementation plans

**Plan around verifiable outcomes.** Leave routine choices to the implementer.

- State the goal, scope, constraints, and agreed exclusions.
- Preserve exact identifiers and values where they matter.
- Separate open decisions from tasks. State what each blocker prevents and defer details that depend on it.

## Break down the work

- Prefer independently verifiable slices of behavior. A mechanical cross-cutting change can be one task.
- For each task, define the outcome and how to verify it. Identify actual dependencies and relevant components or contracts.
- Include setup and cleanup in the tasks that need them.
- Describe significant failure cases and the expected behavior.
- If consumers migrate independently or rollout order matters, specify how each stage preserves compatibility and when the old contract can be retired.
- Check the plan against the agreed design and current code.
- Ensure tasks cover all agreed requirements and use shared contracts consistently.
- Identify any checks needed beyond individual tasks.

## Save and hand off

- When a lasting record is useful, save the plan to `docs/pragma/plans/YYYY-MM-DD-<topic>.md`. Use the creation date and keep the filename on updates.
- Keep the task breakdown in the plan and link to supporting details.
- Use [session-notes](../../session-notes/SKILL.md) to track progress for handoffs or when important context could be lost during long tasks or between sessions. Link to the saved plan when available.

## Execute the plan

- A plan alone does not authorize implementation, commits, publication, or integration.
- Correct routine plan errors within scope. If a decision needs user input, use [design-grill](../SKILL.md) before proceeding with the affected work.
- Read [delegating](../../delegating/SKILL.md) when delegation is available and could materially help.
- Work in dependency order. Revise the plan when assumptions or dependencies change.
- Reuse completed work and valid evidence. Run the remaining planned checks.
- Verify the combined result against the agreed requirements.
