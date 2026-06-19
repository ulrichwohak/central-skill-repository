---
name: tikz
description: General TikZ figure creation and revision workflow. Use when drawing, debugging, or polishing TikZ/PGF figures, mathematical diagrams, model schematics, graphs, timelines, flow diagrams, geometric figures, or publication-quality LaTeX illustrations.
---

# TikZ

## Core Principle

Build TikZ figures as precise diagrams, not decorative sketches. Define coordinates, styles, labels,
and geometry explicitly enough that the figure can be edited and reused.

## Workflow

1. Clarify the conceptual message of the figure.
2. Sketch the required objects: axes, nodes, edges, curves, regions, annotations, and labels.
3. Choose a coordinate system and name important points.
4. Define reusable styles for lines, nodes, fills, arrows, and labels.
5. Draw geometry in layers: background regions, primitives, connections, labels, annotations.
6. Compile a minimal example before embedding in a larger document.
7. Inspect output for overlaps, label legibility, line weights, and consistency with surrounding text.

## Best Practices

- Use named coordinates instead of repeated numeric literals.
- Keep style definitions near the top.
- Use relative positioning for diagrams that may change.
- Prefer semantic style names such as `main edge`, `constraint`, or `highlight`.
- Avoid manual spacing hacks until the geometry is correct.
- Keep text labels short and consistent with manuscript terminology.

## Debugging

- Compile the figure standalone when possible.
- Check package requirements such as `tikz`, `pgfplots`, or TikZ libraries.
- Reduce complex figures to a minimal failing example.
- Watch for unbalanced braces, math-mode errors, and unsupported commands in slide renderers.
- Verify that externalization or shell-escape requirements are documented if used.
