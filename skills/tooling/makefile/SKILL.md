---
name: makefile
description: General Makefile and build-rule workflow. Use when writing, reviewing, debugging, or refactoring Make targets, dependency graphs, pattern rules, generated artifacts, reproducible pipelines, automatic variables, phony targets, or build commands.
---

# Makefile

## Core Principle

Make should describe artifacts and dependencies, not hide an undocumented sequence of manual
commands. Targets should rebuild when inputs change and do nothing when outputs are current.

## Rule Design

- Use file targets for generated files.
- Use `.PHONY` only for commands that do not create the target file.
- Declare all real inputs as prerequisites.
- Keep recipes deterministic and non-interactive.
- Prefer variables for tools and repeated paths.
- Avoid `touch` as a substitute for real output generation.
- Keep shell assumptions explicit when recipes need them.

## Pattern Rules

- Use `%` stems when a family of artifacts follows the same rule.
- Use automatic variables such as `$@`, `$<`, and `$^` to reduce duplicated paths.
- Use secondary expansion only when the dependency truly depends on the stem.
- Document non-obvious stem parsing near the rule.

## Debugging

- Run `make -n target` to inspect commands without executing.
- Run `make --debug=b target` or equivalent when dependency reasoning is unclear.
- Delete a generated output and rebuild it to test the rule.
- Check whether missing prerequisites, stale intermediates, or timestamp issues explain failures.

## Hygiene

Keep clean targets conservative. They should remove generated artifacts, not raw data, source files,
configuration, or user-created work.
