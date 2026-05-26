# 16 Real World Workflows

## Simple Explanation

Real projects use Git differently depending on team size, release process, and risk. The best workflow is simple enough for the team and strict enough to protect production.

## Solo Project Workflow

```powershell
git switch main
git pull
git switch -c feature/new-page
# work and commit
git push -u origin feature/new-page
# open PR, review yourself, merge
```

Even solo, PRs help create review discipline.

## Team Feature Workflow

1. Create or pick an issue.
2. Create feature branch.
3. Commit focused changes.
4. Push branch.
5. Open PR.
6. CI runs.
7. Review and revise.
8. Merge.
9. Delete branch.

## Hotfix Workflow

```powershell
git switch main
git pull
git switch -c hotfix/payment-timeout
# fix, test, commit
git push -u origin hotfix/payment-timeout
```

If releases use a release branch, cherry-pick the hotfix there too.

## Release Workflow

1. Confirm tests pass.
2. Update version/changelog.
3. Tag release commit.
4. Push tag.
5. Create GitHub Release.
6. Deploy.
7. Monitor.

## Open Source Contribution

1. Read contributing guide.
2. Fork repo.
3. Create focused branch.
4. Follow style and tests.
5. Open PR with context.
6. Respond respectfully to review.

## Monorepo Considerations

Large repositories need clear ownership, fast partial tests, good CI caching, and disciplined PR size.

## Why This Matters In Real Projects

Commands are only part of the job. Professional Git use is about coordination, traceability, review, and risk control.

## Common Mistakes

- No branch strategy.
- Long-running branches that drift far from main.
- Big bang releases with unclear tags.
- Merging untested work.

## Senior Developer Tips

- Keep main releasable.
- Prefer short-lived branches.
- Automate checks.
- Write PRs for future readers, not only current reviewers.

## Mini Exercise

Simulate an issue-to-release flow using one small sample project and at least two branches.

## Quick Reference

```powershell
git switch main
git pull
git switch -c feature/name
git push -u origin feature/name
git tag -a v1.0.0 -m "Release v1.0.0"
```

