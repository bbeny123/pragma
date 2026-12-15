---
name: tests-first
description: Choose tests and verification steps for features, bug fixes, and refactors. Review test quality and coverage.
---

# Tests First

Inspect the affected behavior and existing coverage. **Each test should catch a meaningful regression or contract violation.** Coverage alone does not justify a test.

## Choose how to test

- **Prefer writing a complete behavior test before implementation.** Do not enforce a TDD cycle.
- When practical, reproduce the bug in a test before fixing it. Do not revert working code just to make a test fail.
- Choose the smallest test boundary that can expose the regression.
- Prefer classical testing with real dependencies.
- Use real infrastructure for SQL, transactions, wiring, and protocol contracts. Reserve end-to-end tests for risks spanning the whole flow.
- Use test doubles when a real dependency is impractical or the interaction itself is part of the contract. Never mock the behavior under test.

## Write useful tests

- Keep setup simple. Match fixtures and doubles to the real contract, including relevant errors and side effects.
- Avoid adding production APIs solely for tests.
- Derive expected values from contracts, worked examples, or known-good data. Keep them independent of production logic and its helpers.
- Assert observable results and side effects, including persisted state where relevant. Check calls, arguments, counts, or ordering only when the contract requires them.
- Trigger asynchronous operations once and await the observable outcome with a timeout. If polling, retry only the observation.
- Tests should survive refactors that preserve the contract.
- Avoid source-text assertions and trivial forwarding tests unless they protect an explicit contract.
- Remove redundant tests and those covering only discarded alternatives. Preserve meaningful coverage when simplifying brittle tests.

## Verify proportionately

- Choose checks based on affected contracts, risk, and repository requirements.
- Small changes do not automatically require the full suite.
- Check results and exit status. Confirm the intended tests ran, especially with filters, skipped tasks, or empty suites.
- Distinguish code failures from unavailable infrastructure before changing code or builds.
- Reuse evidence that still applies to the final code. Repeat or broaden checks when changes, failures, or unresolved risks warrant it.

Report what you verified, what failed, and any material gaps. Limit claims to what the evidence supports.
