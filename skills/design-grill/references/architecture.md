# Architecture decisions

**Judge a boundary by what callers must know and what must change together.**

- Preserve established domain language and prior decisions unless new evidence justifies revisiting them.
- For consequential decisions, compare designs using the same realistic scenarios.

## Evaluate interfaces

- The contract covers everything callers need for correct use, including invariants, ordering constraints, side effects, errors, configuration, lifecycle, and significant runtime costs.
- What does the implementation handle, and what must callers do on success or failure?
- When simplifying an interface, keep behavior and significant costs clear to callers.
- Verify the contract from the caller's perspective, including transaction and lifecycle semantics where relevant.

## Assign responsibilities

- Encapsulate behavior and knowledge to simplify callers and keep changes local.
- Distinguish domain logic, application coordination, and external integration within the project's structure. Check that dependencies follow the intended direction.
- **Apply the deletion test.** An abstraction may be unnecessary if removing it eliminates complexity. If removal spreads complexity across callers, preserve or improve the boundary.
- A thin adapter or an abstraction with a single implementation can still enforce a contract or isolate a dependency.

## Assess restructuring

- Base restructuring on concrete problems such as repeated scattered edits, tight coupling, hard-to-test behavior, lifecycle constraints, or demonstrated runtime costs.
- Framework use or directory layout alone does not establish a design flaw.
- Weigh the benefits against migration effort, regression risk, and ongoing maintenance costs.
