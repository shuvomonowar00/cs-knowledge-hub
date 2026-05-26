# 18 Command Cheatsheet

## Setup

```powershell
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list --show-origin
```

## Create and Clone

```powershell
git init
git clone <url>
```

## Daily Status

```powershell
git status
git status --short
git diff
git diff --staged
```

## Stage and Commit

```powershell
git add <file>
git add .
git restore --staged <file>
git commit -m "Message"
git commit --amend
```

## History

```powershell
git log
git log --oneline
git log --oneline --graph --decorate --all
git show <commit>
```

## Branches

```powershell
git branch
git switch <branch>
git switch -c <branch>
git branch -d <branch>
git branch -D <branch>
```

## Merge

```powershell
git merge <branch>
git merge --abort
```

## Remote

```powershell
git remote -v
git remote add origin <url>
git fetch origin
git pull
git pull --rebase
git push
git push -u origin <branch>
```

## Undo

```powershell
git restore <file>
git restore --staged <file>
git revert <commit>
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git reflog
```

Warning: `reset --hard` can discard work.

## Rebase and Cherry-Pick

```powershell
git rebase origin/main
git rebase -i HEAD~3
git cherry-pick <commit>
git push --force-with-lease
```

## Stash

```powershell
git stash push -m "message"
git stash list
git stash show -p
git stash pop
git stash drop
```

## Tags

```powershell
git tag
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
git push origin --tags
```

## Debug

```powershell
git blame <file>
git grep <text>
git log -S <text>
git bisect start
git bisect reset
```

## Cleaning

Dry run first:

```powershell
git clean -fdn
```

Delete untracked files:

```powershell
git clean -fd
```

Warning: `git clean -fd` deletes untracked files.

