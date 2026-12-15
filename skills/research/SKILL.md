---
name: research
description: Research a topic on request or when factual uncertainty could materially affect an answer or engineering decision.
---

# Research

**Define the question and any decision it informs.** Focus on what could change the answer.

- Reuse session findings that still apply. Investigate open questions and recheck facts that may have materially changed.
- When comparing alternatives, use the same criteria and constraints.

## Check the evidence

- **Trace key claims to primary sources.** Use secondary sources for discovery.
- Match the evidence to the claim.
  - Contracts — specifications and official documentation.
  - Implementation — source code and configuration.
  - Runtime behavior — direct observations and measurements.
- Verify that sources apply to the target version and environment.
- When sources disagree, compare their scope, dates, and assumptions.
- Stop when the evidence is sufficient or further research is unlikely to improve the answer.

## Report findings

- Distinguish documented claims, observations, and inferences.
- Cite sources alongside key claims. Verify that each source supports the claim as stated.
- Explain discrepancies, evidence gaps, and uncertainties that could affect the conclusion or confidence in it.
- Answer in chat by default. Save a report under `docs/pragma/` on request or when the scope or expected reuse warrants it.
