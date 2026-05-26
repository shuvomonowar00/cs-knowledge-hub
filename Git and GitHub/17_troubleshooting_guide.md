# 17 Troubleshooting Guide

## First Rule

Before fixing Git problems, inspect.

```powershell
git status
git branch -vv
git remote -v
git log --oneline --graph --decorate --all -n 20
```

## Push Rejected

Problem: remote has commits you do not have.

```powershell
git fetch origin
git log --oneline --graph --decorate --all
git pull --rebase
git push
```

## Detached HEAD

Problem: you checked out a commit directly, not a branch.

If you made work you want to keep:

```powershell
git switch -c save-my-work
```

## Wrong Branch Commit

You committed on the wrong branch.

```powershell
git branch correct-branch
git reset --hard HEAD~1
git switch correct-branch
```

Warning: only use `reset --hard` when you understand what will be discarded. Create a backup branch first if unsure.

## Merge Conflict

```powershell
git status
# edit conflicted files
git add <file>
git commit
```

Abort merge if needed:

```powershell
git merge --abort
```

## Undo Last Local Commit But Keep Changes

```powershell
git reset --soft HEAD~1
```

## Undo Public Commit

```powershell
git revert <commit>
git push
```

## Authentication Failure

Check:

```powershell
git remote -v
ssh -T git@github.com
git config --global credential.helper
```

For HTTPS, refresh Git Credential Manager login. For SSH, confirm the public key is added to GitHub.

## Line Ending Noise

Check config and `.gitattributes`.

```powershell
git config --global core.autocrlf
git diff --check
```

## Untracked Files Blocking Checkout

Either move them, commit them, ignore them, or clean them.

Dangerous:

```powershell
git clean -fd
```

Warning: `git clean -fd` deletes untracked files. Use dry run first:

```powershell
git clean -fdn
```

## Senior Debugging Checklist

- What branch am I on?
- What changed locally?
- What commits exist locally but not remotely?
- What commits exist remotely but not locally?
- Is this history shared with other people?
- Can I make a backup branch before risky cleanup?

