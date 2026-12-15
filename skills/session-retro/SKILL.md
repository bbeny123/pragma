---
name: session-retro
description: Review agent sessions for poor results, repeated work, ignored decisions, missed skill activation, and unexplained costs or delays.
---

# Session Retro

**Establish what happened before explaining why.**

- Default to the current session. Clarify only ambiguities that affect the diagnosis.
- Read [session history](references/session-history.md) when locating or interpreting session records.
- Compare expected and actual behavior at key decision points.

## Assess the evidence

- Reconstruct decisions from recorded instructions, tool calls, and results. Current files, settings, and versions alone cannot establish past conditions.
- Verify which instructions and tools were available and actually used.
- Check whether relevant skills were available and loaded. Judge adherence by the agent's actions.
- Look for missing context, conflicting instructions, and inefficient tool use.
- Distinguish navigation problems from access limitations.
- Verify whether relevant checks covered the issue, ran, and worked as intended.
- Quantify repeated work, token usage, cost, and time only when supported by the records. Label estimates and disclose measurement limits.
- Distinguish verified events, causal hypotheses, and unknowns. Explain how evidence gaps limit conclusions.

## Report findings

- Prioritize findings by impact. Cite the relevant events and explain their consequences.
- Recommend the smallest change that addresses the finding. Prefer improving existing tools, checks, or instructions.
- Say when no change is warranted.
- Omit secrets and unrelated personal data.
- Report in chat by default. Save requested reports under `docs/pragma/`.
- Compare sessions, export data, publish findings, or implement recommendations only when authorized.
