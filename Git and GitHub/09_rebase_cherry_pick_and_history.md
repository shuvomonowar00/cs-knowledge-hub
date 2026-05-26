# 09 Rebase, Cherry-Pick, and History

## Simple Explanation

Rebase rewrites your branch so it appears to start from a newer commit. Cherry-pick copies a specific commit onto your current branch.

## Rebase

```powershell
git switch feature/login
git fetch origin
git rebase origin/main
```

This replays your feature commits on top of the latest `origin/main`.

## Interactive Rebase

```powershell
git rebase -i HEAD~3
```

Common actions:

- `pick`: keep commit.
- `reword`: change commit message.
- `squash`: combine with previous commit.
- `fixup`: combine and discard this message.
- `drop`: remove commit.

## Cherry-Pick

```powershell
git cherry-pick <commit>
```

Use it when one commit is needed on another branch, such as applying a hotfix to release and main.

## Range Diff

```powershell
git range-diff main..feature-old main..feature-new
```

Useful for reviewing how a rebased patch series changed.

## Why This Matters In Real Projects

Clean history makes reviews easier and helps future debugging. But rewriting shared history can disrupt teammates.

## Common Mistakes

- Rebasing branches other people are using.
- Squashing away useful context.
- Cherry-picking a commit without its dependencies.

## Senior Developer Tips

- Rebase your own private feature branch freely.
- Avoid rebasing shared branches unless agreed.
- After rebase, use:

```powershell
git push --force-with-lease
```

Prefer `--force-with-lease` over `--force` because it protects against overwriting others' new work.

## Mini Exercise

Create three messy commits, use interactive rebase to squash them into one clear commit, then inspect `git log`.

## Quick Reference

```powershell
git rebase origin/main
git rebase -i HEAD~3
git cherry-pick <commit>
git range-diff <old-range> <new-range>
git push --force-with-lease
```

