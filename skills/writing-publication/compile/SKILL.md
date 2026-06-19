---
name: compile
description: General document compilation workflow. Use when building, debugging, or validating manuscripts, reports, articles, books, PDFs, HTML documents, appendices, bibliographies, or reproducible document pipelines using LaTeX, Markdown, Quarto, R Markdown, Typst, Pandoc, Make, or similar tools.
---

# Compile

## Core Principle

Compilation is a verification step, not just file generation. Use the project canonical build path,
read logs carefully, and inspect the rendered artifact.

## Workflow

1. Identify the canonical source file, build command, and expected output.
2. Check whether generated inputs need to be rebuilt before the final document.
3. Verify bibliography, figures, tables, included files, fonts, and templates exist.
4. Run the documented build command from the intended working directory.
5. If the build fails, fix the first meaningful error before chasing cascading errors.
6. Rerun enough times for references, citations, indexes, and tables of contents to resolve.
7. Inspect the rendered output for layout, missing content, warnings, and stale artifacts.

## Debugging

- Missing file: confirm the include path relative to the build context.
- Undefined citation: check bibliography files, citation keys, and processor configuration.
- Undefined reference: rerun the build and verify labels exist.
- LaTeX error: inspect the line and the surrounding generated source if applicable.
- Stale output: clean intermediate files and rebuild.
- Tool missing: document the dependency rather than assuming local installation.

## Render Checks

Confirm:

- Output exists and is recently generated.
- Citations and references resolve.
- Figures and tables are present and legible.
- Math renders correctly.
- Page breaks and headings are acceptable.
- Warnings are either resolved or explicitly judged harmless.
