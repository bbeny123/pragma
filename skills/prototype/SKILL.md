---
name: prototype
description: Build requested prototypes, spikes, or proofs of concept. Run bounded experiments to resolve material questions about design, feasibility, or runtime behavior.
---

# Prototype

**Define the question and what you need to observe to answer it.**

- Reuse existing evidence. Experiment only when requested or to resolve remaining uncertainty.
- Use [design-grill](../design-grill/SKILL.md) for open decisions that materially affect the experiment.
- Set a practical time or resource limit for exploratory work.

## Build and run

- Build the smallest demo, probe, or benchmark that can answer the question. Skip unrelated polish and production hardening.
- Keep prototypes separate from production code by default. Make temporary changes and resources easy to identify and remove.
- Match the conditions that affect the result. Use real dependencies, persistence, network calls, or realistic load as needed.
- Compare alternatives under equivalent conditions.
- Make the prototype easy to run. Expose relevant state, outputs, or measurements.

## Evaluate the results

- Verify the behavior under investigation. Use assertions or tests when they strengthen the evidence.
- Stop exploring once you have an answer or reach the limit.
- Report observations, conditions, and conclusions. Flag material limitations and inconclusive results.
- Apply the findings to open design decisions before implementation.

## Cleanup and handoff

- Preserve user work and the evidence needed to support your findings.
- For unfinished experiments, retain the necessary artifacts and explain how to resume.
- Keep repeatable checks as tests or benchmarks only when they justify ongoing maintenance.
- Remove your temporary changes and resources when they are no longer needed.
- When delivering a prototype, **verify that it still works after cleanup** and explain how to try it.
- Promoting a prototype to production requires a separate decision.
