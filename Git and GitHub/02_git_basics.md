# 02 Git Basics

## Simple Explanation

The daily Git loop is:

1. Edit files.
2. Check status.
3. Stage selected changes.
4. Commit a clear checkpoint.
5. Inspect history when needed.

## Create or Copy a Repository

```powershell
git init
git clone https://github.com/OWNER/REPO.git
```

`git init` starts tracking an existing folder. `git clone` downloads an existing repository.

## Working Directory, Staging Area, Repository

```text
Working files -> git add -> Staging area -> git commit -> Repository history
```

## Status

```powershell
git status
git status --short
```

`git status` tells you what changed and what Git expects next.

## Stage and Commit

```powershell
git add README.md
git add .
git commit -m "Add project README"
```

Command anatomy:

```powershell
git commit -m "Add project README"
```

- `git`: Git program.
- `commit`: create a commit from staged changes.
- `-m`: provide message inline.
- `"Add project README"`: commit message.

## Inspect Changes

```powershell
git diff
git diff --staged
git show
```

## Inspect History

```powershell
git log
git log --oneline
git log --oneline --graph --decorate --all
```

## Why This Matters In Real Projects

Good commits make debugging, reviewing, reverting, and onboarding easier.

## Practical Scenario

```powershell
git init
git status
git add README.md
git commit -m "Add README"
git log --oneline
```

## Common Mistakes

- Running `git commit` before `git add`.
- Using vague messages like `update`, `fix`, or `changes`.
- Staging everything without reviewing.

## Senior Developer Tips

- Use `git diff` before staging and `git diff --staged` before committing.
- Commit messages should explain intent, not only files changed.
- Keep each commit focused.

## Mini Exercise

Create a file, commit it, edit it again, then compare unstaged and staged diffs.

## Quick Reference

```powershell
git init
git clone <url>
git status
git add <file>
git commit -m "Message"
git diff
git log --oneline
```

