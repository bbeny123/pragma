---
name: agent-docs
description: Write, revise, or audit skills, AGENTS.md, and related agent guidance.
---

# Agent Docs

**Focus on instructions that change the agent's decisions.**

- Check instructions and configuration for conflicts, duplication, and outdated guidance.
- Check current specifications and official guidance when format or host behavior matters. Reuse findings that still apply.
- Distinguish requirements, recommendations, and host-specific behavior across versions and configurations.
- Writing or revising guidance does not authorize installation, publication, or unrelated changes.

## Organize the guidance

- Document non-obvious conventions and pitfalls. Leave readily discoverable values at their source.
- Keep persistent rules at the narrowest applicable scope. Use skills for recurring tasks.
- Keep essentials in the skill body. Link directly to conditional details and explain when to read them.
- Add supporting resources only for concrete needs.

## Write the instructions

- State what the agent should do, which constraints apply, and what counts as success.
- Explain the rationale when it helps the agent handle unfamiliar cases.
- Reserve prohibitions for concrete risks, contract requirements, scope limits, or explicit preferences.
- Match procedural detail to risk. Prescribe a sequence only when order matters.
- Prefer self-explanatory skill names. Lead descriptions with the task and trigger. Clarify boundaries where skills overlap.
- Omit repetition, generic advice, and what the agent already knows or does by default. Preserve user preferences and safeguards.

## Verify the guidance

Scale verification to risk.

- Validate structure and metadata. Resolve links as the host would.
- For scope changes, verify where instructions apply and which take precedence. Vary the working directory when relevant.
- For activation changes, verify the intended invocation mode. When automatic selection is enabled, test realistic matches and near misses.
- For consequential changes, **verify that the agent follows the loaded instructions.**
