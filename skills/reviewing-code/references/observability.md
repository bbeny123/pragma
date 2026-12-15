# Observability

**Start with the operational question.** Check existing signals and add instrumentation only to fill a concrete gap.

- Trace what each signal measures and when it is recorded.
- Consider data volume and runtime overhead under expected load.
- Keep secrets out of telemetry.

## Instrumentation

- Distinguish attempts, including retries, from final outcomes.
- Record durable success only after the relevant commit.
- Distinguish queue time, execution time, and end-to-end latency.
- Check whether counts and latency measurements include failures and cancellations.
- Limit metric cardinality. Avoid unbounded label values such as request IDs and raw URLs.
- When cardinality may be high, estimate the number of time series from label combinations, instances, and classic histogram buckets.
- Match histogram bucket boundaries or resolution to the expected range and operational thresholds.
- Keep logs purposeful and traceable. Avoid redundant entries.
- Follow project logging conventions and preserve audit and correlation requirements.

## Queries and interpretation

- Build queries against fields and time series available in the target environment.
- Match the statistic, units, time window, and grouping to the operational question.
- Distinguish missing or stale data from zero.
- Account for sampling, filtering, and routing when investigating missing signals.
- Compute rates per counter series before aggregating so resets remain detectable.
- For overall ratios, sum numerators and denominators separately over the same scope and time window before dividing.
- Merge compatible distributions before calculating global percentiles. Do not average per-instance percentiles.
- Check observation counts before drawing conclusions from ratios or percentiles.

## Dashboards and alerts

- Valid dashboard JSON alone cannot confirm data availability or query correctness.
- Alert on conditions that warrant action. Assess impact, expected response, and noise.
- Automatic resolution alone does not make an alert a false positive.

## Verification

**Match the evidence to the claim.**

- Distinguish instrumentation in code, registered metrics, exported data, and live query results.
- Reuse valid evidence and follow [tests-first](../../tests-first/SKILL.md) to close specific verification gaps.
