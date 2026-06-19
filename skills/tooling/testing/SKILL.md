---
name: testing
description: General testing workflow. Use when designing, adding, reviewing, running, or debugging tests for code, data transformations, numerical routines, statistical estimators, document builds, command-line tools, or research pipelines.
---

# Testing

## Core Principle

Tests should protect behavior that matters. Match test depth to risk, and prefer small deterministic
fixtures before broad integration checks.

## Workflow

1. Identify the behavior, contract, or failure mode under test.
2. Choose the smallest fixture that exercises it.
3. Write the expected result explicitly.
4. Cover normal cases, edge cases, and invalid inputs.
5. Run the focused test first, then the broader suite affected by the change.
6. Make failures readable enough to diagnose quickly.

## Test Types

- Unit tests for pure functions and small transformations.
- Regression tests for fixed bugs.
- Integration tests for workflows, file I/O, or external tools.
- Property or invariant tests for broad input spaces.
- Golden-output tests for stable rendered artifacts or serialized results.
- Smoke tests for expensive pipelines.

## Research-Code Checks

- Use deterministic seeds for stochastic code.
- Compare numerical routines against small analytical or brute-force references when possible.
- Use tolerances that reflect numerical precision and stochastic variability.
- Test missing data, empty inputs, duplicate keys, and boundary parameter values.
- Keep large or slow tests separate from quick local checks when necessary.

## Handoff

Report what was tested, what was not tested, and why the remaining risk is acceptable.
