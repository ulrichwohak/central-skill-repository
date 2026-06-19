---
name: git-github-workflow
description: Issue-first Git and GitHub workflow for agent-managed changes. Use when planning, executing, committing, pushing, or opening pull requests for repository work that should be tracked through GitHub issues, short-lived branches, structured commits, and consistently formatted PR descriptions.
---

# Git GitHub Workflow

## Core Principle

Use an issue-first, branch-based workflow so every agent-managed change has a visible request,
reviewable implementation, traceable commit, and structured pull request.

## Workflow

1. Create or identify a GitHub issue before implementation when the work is more than trivial.
2. Create a short-lived branch with a descriptive name tied to the issue or task.
3. Execute the task in a focused scope.
4. Review the diff and exclude unrelated, generated, secret, or machine-local files.
5. Stage the intended files.
6. Commit with a concise imperative message.
7. Push the branch to the remote.
8. Open a pull request that links the issue and summarizes implementation, validation, and risk.

## Issue Standard

The issue should state:

- Problem or requested change.
- Scope.
- Expected outcome.
- Acceptance criteria.
- Known constraints or exclusions.

## Branch And Commit Standard

- Use a descriptive branch name such as `codex/issue-12-generalize-skills`.
- Keep commits logically scoped.
- Mention the issue number in the commit or PR when useful.
- Do not stage unrelated local files.
- Run validation before committing when validation is available.

## Pull Request Body Standard

Start the PR body with a bullet list titled `Workflow` that gives the high-level workflow of the new
implementation on the branch.

Then include, in order:

- `Detailed Technical Summary`: concrete implementation details and important design choices.
- `Results`: validation, tests, manual checks, and user-visible outcomes.
- `Technical Summary`: concise final technical recap, including files touched and residual risk.

Use Markdown headings. Link the issue with `Closes #<number>` when the PR should close it.
