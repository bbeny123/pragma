# Repository audits and documented debt

**Audit only on explicit request.** Stay within the requested scope. An audit alone does not authorize changes.

## Audit the code

- Map entry points, dependencies, and relevant build and deployment settings.
- Prioritize paths by failure impact and runtime cost under expected load. Trace critical data flows and lifecycle transitions end to end.
- Before recommending deletion, check callers, contracts, configuration, generated code, dynamic references, and external consumers. **A text search alone cannot prove code is unused.**

## Review documented debt

- When searching for deferred work, use the requested markers and filters. Default to `TODO` and `FIXME` comments.
- Skip generated files, build output, and third-party dependencies unless requested. Ignore incidental mentions.
- For an inventory, list every match with its `path:line` and a brief description.
- An empty marker search does not rule out technical debt.
- When asked for an assessment, trace affected code paths and check them against current contracts. Describe remaining limitations, flag obsolete comments, and note uncertainties.
- State any documented triggers for revisiting a decision. Label inferred triggers and cite the evidence.
- A missing trigger alone does not warrant a finding. Report contract violations even when documented.
- Do not infer current ownership from `git blame`.

## Report the results

- Number findings consecutively across sections.
- State any load assumptions that affect the assessment.
- Describe what you sampled, skipped, or left untested. Never claim exhaustive coverage based on a sample.
