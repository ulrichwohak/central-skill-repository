---
name: reproducible-pipeline
description: General reproducible research pipeline workflow. Use when organizing data, code, environments, build steps, generated outputs, metadata, run logs, or rebuild instructions so research artifacts can be recreated across machines and over time.
---

# Reproducible Pipeline

## Core Principle

Make every important artifact rebuildable from declared inputs using documented commands. Raw inputs
should remain immutable; generated outputs should be traceable.

## Project Organization

Adapt to the existing project, but keep these roles distinct:

- Raw inputs: original data or source artifacts.
- Derived data: cleaned or transformed intermediate artifacts.
- Source code: scripts, packages, notebooks, and analysis code.
- Outputs: figures, tables, models, reports, and documents.
- Metadata: schemas, run logs, parameters, software versions, and data provenance.

Do not reorganize a project solely to match a preferred template.

## Build Rules

For each generated artifact, record:

- Inputs.
- Command.
- Parameters.
- Environment.
- Output path.
- Expected checks or tests.

Use a build tool, scripts, or documented commands that can run from a clean checkout. Avoid manual
click paths for results that will be reported or reused.

## Reproducibility Checks

- Can a new agent or collaborator identify the source of each output?
- Are raw data and derived data clearly separated?
- Are random seeds and package versions controlled where needed?
- Are expensive or nondeterministic steps documented?
- Are intermediate files safe to delete and rebuild?
- Are credentials, private data, and local absolute paths excluded from tracked files?

## Handoff Standard

A reproducible result should include the command to rebuild it, the data version, the software
environment, the parameter values, validation checks, and known limitations.
