---
name: check-figures
description: General figure-reference validation workflow. Use when checking or fixing missing, stale, broken, misresolved, or poorly documented image and figure references in manuscripts, slides, reports, notebooks, Markdown, LaTeX, Quarto, R Markdown, or HTML documents.
---

# Check Figures

## Core Principle

Figure references should resolve from the document build context, not just from the repository root
or the current shell directory. Always validate paths the way the renderer will see them.

## Workflow

1. Identify source documents that reference figures or images.
2. Determine the build context and relative-path base for each document.
3. Extract image paths from Markdown, LaTeX, HTML, or tool-specific syntax.
4. Resolve each reference to an actual file.
5. Check file existence, extension case, size, and whether the file is tracked or generated.
6. Fix broken references by updating paths or rebuilding missing figures.
7. Rebuild or render the document and confirm missing-resource warnings are gone.

## Checks

- Relative path base differs between source files, build directories, and included fragments.
- Case-sensitive filesystems may fail on paths that work locally.
- Generated figures may require upstream analysis commands.
- Duplicate filenames in different folders can hide wrong references.
- Vector and raster versions may both exist; choose the intended one.
- Captions and labels should match the actual figure content.

## Reporting

List missing references, resolved paths, source locations, and the action taken. If a figure cannot
be recovered, leave a clear placeholder task rather than silently deleting the reference.
