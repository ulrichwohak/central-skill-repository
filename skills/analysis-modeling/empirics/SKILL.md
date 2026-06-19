---
name: empirics
description: General empirical analysis workflow. Use when designing, implementing, checking, documenting, or reporting data analysis, descriptive statistics, regressions, simulations, robustness checks, figures, tables, or empirical results in any research project.
---

# Empirics

## Core Principle

Treat empirical work as a reproducible chain from question to data to result to interpretation.
Every reported number, table, or figure should have a clear input, command, and interpretation
boundary.

## Workflow

1. Define the empirical question, estimand, population, unit of observation, and comparison.
2. Inventory raw inputs, licenses, access constraints, versions, and known data limitations.
3. Build a documented cleaning path that preserves raw data and records exclusions.
4. Validate intermediate data with counts, keys, ranges, missingness, duplicates, and joins.
5. Implement the analysis in scripts or notebooks that can be rerun from a clean checkout.
6. Save outputs with stable names and enough metadata to identify inputs and parameters.
7. Interpret results separately from mechanics: state what is estimated and what is not.

## Data Checks

Before trusting results, check:

- Row counts before and after filters.
- Primary-key uniqueness and merge cardinality.
- Missingness by variable, group, and time.
- Outliers, impossible values, units, and date ranges.
- Balance or coverage across relevant groups.
- Whether weights, clusters, panels, or repeated observations are handled consistently.

## Analysis Standards

- Prefer explicit data transformations over hidden notebook state.
- Keep random seeds, software versions, and parameters visible.
- Use small smoke tests or sampled runs before expensive full runs.
- Separate exploratory outputs from results intended for reporting.
- Use robust uncertainty estimates appropriate to the design.
- Run sensitivity checks for key filters, specifications, transformations, and samples.

## Reporting

For each figure or table, record:

- Source data and build command.
- Sample definition and exclusions.
- Variable definitions and units.
- Model or statistic specification.
- Uncertainty method.
- Interpretation and limitations.

Do not describe descriptive, correlational, or predictive evidence as causal unless the design
supports causal interpretation.
