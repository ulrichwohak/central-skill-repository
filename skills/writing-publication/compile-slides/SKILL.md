---
name: compile-slides
description: General slide compilation workflow. Use when building, debugging, or validating presentation outputs from Markdown, Quarto, R Markdown, LaTeX Beamer, reveal.js, Typst, PowerPoint sources, or other slide-generation pipelines.
---

# Compile Slides

## Core Principle

Build slides with the same command and environment that collaborators or CI will use, then inspect
the rendered output for both build correctness and presentation usability.

## Workflow

1. Identify the slide source format and intended output format.
2. Locate the canonical build command from project documentation, build files, or prior outputs.
3. Verify required tools, themes, fonts, bibliography files, and figure paths.
4. Run the build from a clean shell with explicit working directory.
5. Read warnings and logs, not just the exit code.
6. Inspect the rendered slides for missing figures, overfull text, broken math, bad line breaks, and unresolved citations.
7. Record the command used and any non-obvious dependencies.

## Common Build Issues

- Missing renderer such as Pandoc, Quarto, LaTeX, Typst, or browser tooling.
- Figure paths resolved relative to the wrong directory.
- Fonts or themes unavailable on another machine.
- Raw LaTeX or HTML unsupported by the chosen renderer.
- Bibliography or citation processor not configured.
- Wide equations, tables, or code blocks overflowing slide bounds.

## Quality Checks

- Title, section, and backup slides render in order.
- Figures are legible at presentation size.
- Text does not overflow.
- Speaker notes or hidden content are handled intentionally.
- Links, citations, and cross-references resolve.
- The output filename and location are stable enough for downstream use.
