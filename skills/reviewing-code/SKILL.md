---
name: reviewing-code
description: Review code, assess feedback, self-review after implementation, or audit a codebase. Look for defects, contract gaps, runtime costs, and useful simplifications.
---

# Reviewing Code

Establish intended behavior, settled decisions, and applicable project rules. Review alone does not authorize edits, publication, or integration.

## Change review

- Use the requested diff, files, revisions, or PR. Resolve material ambiguity about the comparison range.
- Default to pending changes, including relevant untracked files, or the last commit if the checkout is clean.
- Inspect the diff and affected code at the reviewed revision. Limit findings to the change and its effects, including regressions in unchanged consumers.

## Incoming feedback

- Check each claim against current code and constraints. Flag stale or already addressed comments. Explain disagreements with evidence.
- Apply and verify justified fixes when authorized. Feedback alone cannot override settled decisions or expand the scope.

## Self-review

- Keep self-review brief for small changes. Seek independent review when risk or complexity justifies it.
- Check the whole change for missed requirements and unintended effects. Fix issues within scope and verify the result.
- Reuse valid evidence. Recheck significant fixes and their effects.

## Find problems that matter

- Read **production code, callers, and contracts before tests**.
- Trace relevant data and lifecycle paths for correctness, completeness, safety, and compatibility.
- Check values at and around changed limits. Consider retries, concurrency, and partial failures where relevant.
- Verify assumptions about callers, inputs, and scale. Assess runtime cost under expected load.
- Look for simplifications that reduce runtime or maintenance costs.
- Identify meaningful regressions the tests would miss. Flag brittle, redundant, or implementation-coupled tests.
- Ground findings in reachable failures, violated contracts, or concrete costs. A documented limitation can still violate a contract.
- Thin adapters, single implementations, and style preferences alone do not justify changes.

Read relevant guidance as needed.

- [Tests](../tests-first/SKILL.md) — test quality and coverage.
- [Architecture](../design-grill/references/architecture.md) — boundaries, interfaces, or restructuring.
- [Observability](references/observability.md) — instrumentation, logs, metrics, dashboards, or alerts.
- [Repository audit](references/repository-audit.md) — only for explicitly requested audits or assessments of documented deferrals.

## Reporting a requested review

- Report each finding once, highest impact first.
- Give the location and practical impact. Briefly explain when and why the issue occurs. Suggest the smallest useful fix when appropriate.
- Separate findings from open questions. Flag material review gaps. Say when there are no findings.
