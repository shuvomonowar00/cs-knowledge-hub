# 08 Undoing and Recovery

## Simple Explanation

Git is powerful because it records history. Most mistakes are recoverable if you pause, inspect state, and choose the right undo command.

## Safe First Steps

```powershell
git status
git log --oneline --graph --decorate --all
git reflog
```

## Restore Files

Discard unstaged file changes:

```powershell
git restore file.txt
```

Unstage a file:

```powershell
git restore --staged file.txt
```

Restore from a commit:

```powershell
git restore --source=HEAD~1 file.txt
```

## Revert

`revert` creates a new commit that undoes an old commit. It is safe for shared branches.

```powershell
git revert <commit>
```

## Reset

`reset` moves branch history. Be careful on shared branches.

```powershell
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

Warning: `git reset --hard` can discard uncommitted work.

## Reflog

`reflog` records where your branch and HEAD recently pointed.

```powershell
git reflog
git switch -c recovery <commit-from-reflog>
```

## Why This Matters In Real Projects

Senior developers recover mistakes calmly. They avoid rewriting shared history unless the team agrees.

## Common Mistakes

- Using `reset --hard` before checking status.
- Rewriting commits already pushed to a shared branch.
- Panicking after detached HEAD.

## Senior Developer Tips

- For public history, prefer `revert`.
- For private local cleanup, `reset` and rebase are fine.
- Before risky commands, create a backup branch:

```powershell
git branch backup-before-reset
```

## Mini Exercise

Make three commits. Undo the last one with `reset --soft`, recommit it, then undo it with `revert`.

## Quick Reference

```powershell
git restore <file>
git restore --staged <file>
git revert <commit>
git reset --soft HEAD~1
git reset --hard HEAD~1
git reflog
```

