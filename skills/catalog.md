# Skill Catalog

This catalog groups reusable best-practice skills by the stage of work they support. The skills are
intended to be project-neutral: they should not require a specific repository layout, task system,
paper pipeline, dataset, or local workflow.

## Literature

- `literature/citation-data`: Choose, ingest, validate, and document scholarly or document citation data.
- `literature/literature`: Search, verify, cite, and synthesize sources.
- `literature/process-literature`: Triage and summarize newly added literature artifacts.

## Research Workflow

- `research-workflow/research-design`: Shape research questions, proof-of-concept scope, hypotheses, and defensible claims.
- `research-workflow/task-creation`: Convert loose notes or feedback into clear executable tasks.
- `research-workflow/extract-tasks`: Extract inline annotations or comments into structured task lists.
- `research-workflow/reproducible-pipeline`: Organize data, scripts, environments, outputs, and run metadata for reproducible work.

## Writing And Publication

- `writing-publication/writing`: Draft, revise, expand, shorten, and integrate research or technical prose.
- `writing-publication/editing`: Improve structure, clarity, flow, and argument presentation.
- `writing-publication/terminology`: Keep technical terms consistent across drafts.
- `writing-publication/paper-production`: Coordinate manuscript, citation, figure, table, appendix, slide, and reproducibility artifacts.
- `writing-publication/compile`: Compile documents and diagnose build failures.
- `writing-publication/compile-slides`: Build and validate slide decks.
- `writing-publication/check-figures`: Validate and repair figure references.
- `writing-publication/tikz`: Create TikZ figures and diagrams for papers or slides.

## Analysis And Modeling

- `analysis-modeling/empirics`: Design, run, validate, and report empirical analyses.
- `analysis-modeling/model`: Define, derive, prove, and interpret theoretical models.
- `analysis-modeling/network-modeling`: Construct, validate, analyze, model, and report general network and graph data.

## Tooling

- `tooling/makefile`: Maintain Makefile dependency graphs and pattern rules.
- `tooling/julia`: Apply general Julia coding and review practices.
- `tooling/testing`: Design, run, and review tests.
- `tooling/commit`: Format and create project commits.
- `tooling/git-github-workflow`: Run issue-first GitHub branch, commit, push, and PR workflows.

## Source Scan Provenance

The initial inventory came from scanning neighboring projects for useful agent guidance. The current
skills have been generalized and should not preserve source-project assumptions.

Primary scanned source: `../dynamics-of-innovation/.agents/skills`.

Additional scanned sources:

- `../ai-learning/.agents/skills`: mostly duplicate research-task skills.
- `../choo-siow-calvo/.agents/skills`: duplicate Julia, Makefile, and testing variants.
- `../couple/.agents/skills`: web-app and database skills, not imported in this research-process pass.
- `.claude/skills` mirrors were skipped when equivalent `.agents/skills` files were available.

Skipped candidates:

- `impeccable`: frontend UX/design skill from a product app, not a research-process skill.
- `neon-postgres`: app database integration skill, useful for web infrastructure but outside the research workflow bank.
