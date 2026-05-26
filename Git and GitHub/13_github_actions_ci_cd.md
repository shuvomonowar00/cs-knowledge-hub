# 13 GitHub Actions CI/CD

## Simple Explanation

GitHub Actions runs automated workflows from your repository. It is commonly used for tests, linting, builds, deployments, release automation, and scheduled tasks.

Official reference: https://docs.github.com/en/actions

## Core Terms

- Workflow: automation file in `.github/workflows/`.
- Event: trigger, such as `push` or `pull_request`.
- Job: group of steps running on a runner.
- Step: one command or action.
- Runner: machine that executes the job.
- Secret: encrypted sensitive value.

## Basic CI Workflow

```yaml
name: CI

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm test
```

## Secrets

Use repository or organization secrets for sensitive values.

```yaml
env:
  API_TOKEN: ${{ secrets.API_TOKEN }}
```

Never print secrets intentionally.

## Why This Matters In Real Projects

CI catches problems before merge. It gives reviewers confidence and protects main branches.

## Common Mistakes

- Putting secrets directly in workflow files.
- Running deployment on every pull request from forks.
- Not pinning or reviewing third-party actions.
- Ignoring failing checks.

## Senior Developer Tips

- Start with test and lint workflows.
- Use required status checks on protected branches.
- Keep workflows fast and deterministic.
- Use environments and approvals for production deploys.

## Mini Exercise

Create `.github/workflows/ci.yml` for a small project and make it run tests on PRs.

## Quick Reference

```yaml
on: [push, pull_request]
runs-on: ubuntu-latest
steps:
  - uses: actions/checkout@v4
  - run: echo "Hello CI"
```

