# central-skill-repository

This repository is a collection of reusable agent skills for research and technical work. Skills should encode general best-practice procedure, not assumptions from one project, one folder layout, or one local workflow. Use them as starting points when setting up new projects, and adapt only the project harness around them.

## Harness Files

- `AGENTS.md`: local agent harness for using this repository as a reusable best-practice skill bank.
- `CLAUDE.md`: Claude/cloud-agent harness for using the same skills without assuming local paths or credentials.

## Skill Categories

Skills live under `skills/`, grouped by research function:

- `skills/literature`: citation data, literature search, source verification, and source intake.
- `skills/research-workflow`: research design, task creation, task extraction, and reproducible pipelines.
- `skills/writing-publication`: writing, editing, terminology, compilation, slides, figures, TikZ, and paper production.
- `skills/analysis-modeling`: empirical analysis, theoretical modeling, and general network data workflows.
- `skills/tooling`: Makefile, Julia, testing, commit, and Git/GitHub workflow conventions.

See `skills/catalog.md` for the full categorized inventory.

## Notable Workflow Skills

- `skills/research-workflow/reproducible-pipeline`: use for rebuildable research pipelines, data provenance, run metadata, and artifact handoff standards.
- `skills/tooling/git-github-workflow`: use for issue-first agent work with short-lived branches, scoped commits, pushes, and structured pull request descriptions.
