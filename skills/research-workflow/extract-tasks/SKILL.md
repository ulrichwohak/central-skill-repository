---
name: extract-tasks
description: General task-extraction workflow. Use when converting inline TODOs, comments, annotations, review notes, manuscript markers, code comments, meeting notes, or planning text into a structured task list while preserving source context and traceability.
---

# Extract Tasks

## Core Principle

Task extraction should reduce ambiguity without losing context. Each extracted task needs a source,
an action, an expected output, and enough surrounding context to be completed later.

## Workflow

1. Identify the source files or notes that may contain actionable annotations.
2. Search for local task markers and natural-language TODOs.
3. Group items by task type only if that helps execution.
4. Rewrite each item as a small action with a clear outcome.
5. Preserve the source location, nearby context, and any dependencies.
6. Replace or update inline markers only when doing so will not erase important context.
7. Report what was extracted, where it was recorded, and what remains ambiguous.

## Task Record

Use a structure like:

- ID or short label.
- Source location.
- Task type or owner, if useful.
- Action verb.
- Context or quoted prompt.
- Expected output.
- Dependencies or blockers.
- Completion criteria.

## Quality Checks

- Avoid duplicate tasks created from repeated markers.
- Keep tasks small enough to finish in one focused work session.
- Do not mix research questions, implementation steps, and editorial notes in one task.
- Preserve uncertainty; do not over-specify tasks when the source note is genuinely tentative.
- Keep task identifiers stable if other files reference them.
