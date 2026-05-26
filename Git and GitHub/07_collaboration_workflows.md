# 07 Collaboration Workflows

## Simple Explanation

Collaboration is not only commands. It is a disciplined process for changing shared code safely.

## Feature Branch Workflow

```powershell
git switch main
git pull
git switch -c feature/search
# work, commit
git push -u origin feature/search
```

Then open a pull request on GitHub.

## Pull Request

A pull request asks the team to review and merge your branch.

Good PRs include:

- What changed.
- Why it changed.
- How it was tested.
- Screenshots or logs when useful.
- Linked issue.

## Fork Workflow

Open-source projects often use forks:

1. Fork the repository on GitHub.
2. Clone your fork.
3. Add original repo as `upstream`.
4. Create a branch.
5. Push to your fork.
6. Open PR to original repo.

```powershell
git remote add upstream https://github.com/ORIGINAL/REPO.git
git fetch upstream
git switch main
git merge upstream/main
```

## Code Review

Review for:

- Correctness.
- Simplicity.
- Tests.
- Security.
- Maintainability.
- Compatibility with existing style.

## Protected Branches

GitHub branch protection can require PRs, reviews, status checks, signed commits, and restricted pushes.

## Why This Matters In Real Projects

Teams move faster when changes are small, reviewed, tested, and traceable.

## Common Mistakes

- Huge PRs with unrelated changes.
- Force-pushing shared branches without warning.
- Ignoring failing checks.
- Treating review comments personally.

## Senior Developer Tips

- Keep PRs small enough to review well.
- Review your own diff before requesting review.
- Respond to comments with either a change or a clear explanation.
- Use draft PRs for early feedback.

## Mini Exercise

Create a branch, push it, open a PR, add a description, request review, then update the PR with another commit.

## Quick Reference

```powershell
git switch -c feature/name
git push -u origin feature/name
git fetch upstream
git merge upstream/main
```

