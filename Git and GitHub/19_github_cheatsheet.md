# 19 GitHub Cheatsheet

## Repository

- Code: browse files and commits.
- Issues: track bugs, tasks, and feature requests.
- Pull requests: review and merge changes.
- Actions: automation and CI/CD.
- Projects: planning board/table.
- Security: alerts, secret scanning, code scanning, Dependabot.
- Releases: publish versions.
- Settings: repository configuration.

## Create a Good Pull Request

```markdown
## What changed
Short summary.

## Why
Reason and issue link.

## Testing
- [ ] Tests pass
- [ ] Manual check done
```

## Useful PR Actions

- Convert to draft when not ready.
- Request reviewers.
- Link issue with `Fixes #123`.
- Resolve conversations after changes.
- Squash and merge for a clean single commit.
- Rebase and merge when linear history is required.

## Issue Reference Words

```text
Fixes #123
Closes #123
Resolves #123
Refs #123
```

## Branch Protection Ideas

- Require PR before merge.
- Require approvals.
- Require passing status checks.
- Require conversation resolution.
- Restrict who can push.

## Actions Basics

Workflow file location:

```text
.github/workflows/name.yml
```

Common triggers:

```yaml
on:
  push:
  pull_request:
  workflow_dispatch:
```

## Releases

Release checklist:

- Tests pass.
- Version is correct.
- Changelog/release notes are ready.
- Tag is created.
- GitHub Release is published.
- Deployment is monitored.

## Security

- Do not commit secrets.
- Use repository secrets for Actions.
- Enable Dependabot alerts.
- Review third-party actions.
- Use least privilege tokens.
- Protect main branches.

## GitHub CLI Optional Commands

If GitHub CLI is installed:

```powershell
gh auth login
gh repo clone OWNER/REPO
gh pr create
gh pr status
gh pr checkout <number>
gh issue list
```

