---
name: design-grill
description: Clarify requirements and scope, brainstorm, or challenge a design or plan. Use for consequential decisions and explicit grilling requests.
---

# Design Grill

Establish the goal, motivation, and criteria for success or failure. **Look up facts before asking the user.**

- Check the proposal against existing code and prior decisions. Investigate contradictions.
- Clarify ambiguous terms using the project's vocabulary.
- Read [architecture](references/architecture.md) for material decisions about interfaces, boundaries, or structure.
- Challenge key assumptions with concrete scenarios, failure cases, and alternatives.

## Resolve open decisions

Make routine and delegated choices independently. Label consequential assumptions as your own.

**Ask one question at a time by default.** Group only simple, independent questions that require little deliberation.

- Respect settled decisions. Ask only about choices that affect the current task, starting with prerequisites.
- For each decision, explain what the answer changes, recommend an option, and state the main tradeoff. Prefer the host's choice selector when suitable.
- Wait for answers before asking more questions. Drop questions they rule out and follow up on decisions they unlock.
- Use a diagram or mockup when it clarifies a choice.
- Use [prototype](../prototype/SKILL.md) when a bounded experiment can settle what discussion cannot. Bring the evidence back.
- If a new decision needs user input during implementation, pause only the affected work and repeat the process.

## Finish the design

**Before implementation, settle all material decisions the user can make now.**

- The design is ready when the implementer knows what to build and only routine or delegated choices remain.
- After discussing several material design decisions, have the user confirm a brief summary before implementation. Reuse an approved summary if it still applies.
  - Cover the agreed scope, choices, and key assumptions in a few bullets.
  - For substantial designs, close the summary with a recommendation to plan or proceed directly unless already decided.

## Documentation and planning

Design documents and implementation plans are independently optional.

- Write a design document when long-lived contracts, hard-to-reverse decisions, or a handoff justify it.
  - Capture intent, constraints, agreed behavior, test boundaries, exclusions, and choices left to the implementer.
  - Save it to `docs/pragma/designs/YYYY-MM-DD-<topic>.md`. Use the creation date and keep the filename on updates.
- Read [planning](references/planning.md) when dependencies, migrations, uncertain scope, or a handoff warrant a plan.
- Read [delegating](../delegating/SKILL.md) when delegation is available and could materially help.

## Questions for someone else

- Identify who can supply the missing facts or make the decision. Ask the user only for context they can provide.
- Draft a few self-contained questions that unblock the decision. Present them in chat, most important first. Allow partial or uncertain answers.
- Drafting does not authorize contacting the recipient.
