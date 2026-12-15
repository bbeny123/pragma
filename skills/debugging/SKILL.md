---
name: debugging
description: Diagnose bugs, unexpected behavior, build or test failures, and performance regressions.
---

# Debugging

**Establish the cause before proposing a fix.**

## Understand the failure

- Compare expected and observed behavior for the affected inputs, configuration, and environment.
- Inspect the error and trace the failing code path. Check recent changes or compare with a working case when useful.
- Use test results, logs, traces, or other evidence from the affected path, even without a reproducer.
- Prefer the smallest repeatable check that captures the failure. Improve its speed or reliability only as needed.
- Collect only the evidence you need. Keep secrets out of diagnostics and reports.
- Consult [observability](../reviewing-code/references/observability.md) when the diagnosis depends on interpreting metrics, logs, dashboards, or alerts.

## Isolate the cause

- Distinguish application defects from environmental or dependency failures.
- Never change code or weaken verification to make a blocked check appear to pass.
- Trace invalid data or state back to its source through callers and across component boundaries.
- Separate observations from hypotheses.
- Choose a check where competing hypotheses predict different outcomes. Vary one factor at a time when practical.
- If an experiment or fix fails, reassess your assumptions. Do not stack speculative fixes.
- For intermittent failures, account for timing, ordering, and shared state. Find a reliable trigger or compare failure rates under equivalent conditions. One successful retry cannot confirm a fix.
- For performance regressions, compare measurements against a representative baseline under equivalent conditions. Use profiles or query plans when needed to explain differences.
- Stop expanding the investigation once the evidence supports the diagnosis and any proposed fix.

## Fix and verify

- Apply [tests-first](../tests-first/SKILL.md) before implementing a fix. Address the root cause without unrelated cleanup.
- Remove your temporary diagnostics and discarded experiments before final verification or handoff. Preserve and identify artifacts needed for follow-up.
- **Verify the expected outcome in the original scenario**, including relevant conditions omitted from a reduced test case.
- Report the diagnosis, supporting evidence, and verified behavior. Flag material uncertainties and verification gaps.
