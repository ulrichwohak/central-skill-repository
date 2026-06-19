---
name: julia
description: General Julia coding workflow and style guidance. Use when writing, editing, reviewing, testing, or debugging Julia scripts, packages, notebooks, data pipelines, numerical code, command-line tools, or research software.
---

# Julia

## Core Principle

Write Julia that is clear, type-stable where performance matters, explicit about environments, and
easy to test on small inputs before scaling.

## Environment

- Use a project environment for reproducible dependencies.
- Keep package versions and compatibility bounds visible for packages.
- Avoid relying on global state from a previous REPL or notebook session.
- Prefer documented command-line entry points for scripts that others must rerun.

## Code Structure

- Put reusable logic in functions, not only top-level script code.
- Keep I/O, parsing, computation, and reporting separable.
- Pass file paths, parameters, and seeds explicitly.
- Return typed results or structured data instead of printing intermediate state.
- Use logging for progress and diagnostics; reserve printing for intentional CLI output.

## Style

- Prefer multiple dispatch and small composable functions.
- Use clear type annotations when they document an API, not to force performance everywhere.
- Avoid unnecessary abstractly typed containers in hot paths.
- Use broadcasting deliberately and check dimensions.
- Prefer `missing` semantics for data absence and handle `NaN` separately when relevant.
- Keep Unicode optional in public APIs unless the project already uses it consistently.

## Testing And Performance

- Start with tiny deterministic fixtures.
- Test edge cases, empty inputs, missing values, and invalid arguments.
- Benchmark after correctness, using representative inputs.
- Check allocations and type stability for performance-critical code.
- Avoid mutating global random state; pass an RNG or seed when reproducibility matters.
