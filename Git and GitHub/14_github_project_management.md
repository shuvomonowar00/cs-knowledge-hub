# 14 GitHub Project Management

## Simple Explanation

GitHub is also a project management tool. Issues describe work, pull requests implement work, Projects organize work, and Releases publish work.

## Issues

Use issues for:

- Bugs.
- Features.
- Tasks.
- Research.
- Questions.

Good issue format:

```markdown
## Problem
What is wrong or needed?

## Expected result
What should happen?

## Notes
Screenshots, logs, links, or context.
```

## Labels and Milestones

Labels classify work:

- `bug`
- `feature`
- `documentation`
- `good first issue`
- `security`

Milestones group issues/PRs for a target release or phase.

## Projects

GitHub Projects can track tasks using boards, tables, fields, statuses, priorities, and iterations.

## Linking Work

Commit and PR messages can reference issues:

```text
Fixes #42
Closes #42
Refs #42
```

When merged, `Fixes #42` can close the issue automatically.

## Discussions

Use Discussions for broader questions or community conversation that is not ready as a task.

## Why This Matters In Real Projects

Good tracking prevents hidden work, unclear priorities, and lost decisions.

## Common Mistakes

- Using PRs without linked issues for larger work.
- Having too many unclear labels.
- Closing issues without explaining the resolution.

## Senior Developer Tips

- Keep issues outcome-focused.
- Use templates for bug reports and feature requests.
- Link PRs to issues for traceability.
- Write release notes from merged PRs.

## Mini Exercise

Create an issue, make a branch for it, open a PR with `Fixes #issue-number`, then merge and confirm the issue closes.

## Quick Reference

```text
Fixes #42
Closes #42
Refs #42
```

