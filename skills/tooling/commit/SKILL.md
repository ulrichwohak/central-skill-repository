---
name: commit
description: General commit preparation workflow. Use when reviewing, staging, summarizing, or creating version-control commits for code, data, documentation, research artifacts, generated outputs, or configuration changes.
---

# Commit

## Core Principle

A commit should tell a coherent story: one logical change, reviewed diff, clear message, and no
accidental artifacts.

## Workflow

1. Inspect working tree status before staging.
2. Review diffs for every changed file, including generated files.
3. Separate unrelated changes into different commits when practical.
4. Run relevant tests, builds, formatters, or validation checks.
5. Stage only files that belong to the commit.
6. Write an imperative subject line that names the change.
7. Add a body when motivation, scope, validation, or caveats are not obvious.

## Review Checklist

- No secrets, credentials, local paths, or private data.
- No unrelated formatting churn.
- No generated artifacts unless intentionally versioned.
- No broken references, stale docs, or missing migrations.
- Tests or checks match the risk of the change.
- Commit message matches the actual diff.

## Message Shape

Use:

```text
verb concise object

Optional body explaining why, what changed, validation, and residual risk.
```

Prefer concrete verbs such as add, fix, update, remove, refactor, document, validate, or generalize.
