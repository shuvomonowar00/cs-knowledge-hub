# 04 Branching and Merging

## Simple Explanation

A branch is a separate line of work. You use branches to build features, fix bugs, or experiment without disturbing the stable main branch.

## Branch Commands

```powershell
git branch
git branch feature/login
git switch feature/login
git switch -c feature/login
```

Older command still seen often:

```powershell
git checkout feature/login
git checkout -b feature/login
```

Prefer `git switch` for branch movement in modern workflows.

## Merge

```powershell
git switch main
git merge feature/login
```

Fast-forward merge means Git simply moves the branch pointer forward. Three-way merge means Git creates a merge commit because both branches changed.

## Merge Conflict

A conflict happens when Git cannot safely combine changes.

Conflict workflow:

```powershell
git status
# Open conflicted files and choose correct content
git add <resolved-file>
git commit
```

## Why This Matters In Real Projects

Branches let teams work in parallel. Merging is where separate work becomes shared work.

## Practical Scenario

```powershell
git switch -c feature/profile-page
# edit files
git add .
git commit -m "Add profile page"
git switch main
git merge feature/profile-page
```

## Common Mistakes

- Forgetting which branch you are on.
- Merging without updating local `main`.
- Resolving conflicts by blindly keeping one side.

## Senior Developer Tips

- Name branches clearly: `feature/login`, `fix/payment-timeout`, `docs/api-guide`.
- Before merging, run tests and inspect the diff.
- Delete merged branches to keep the repo clean.

## Mini Exercise

Create two branches that edit the same line, merge them, resolve the conflict, and inspect the final history.

## Quick Reference

```powershell
git branch
git switch <branch>
git switch -c <branch>
git merge <branch>
git branch -d <branch>
```

