# 00 Mental Model

## Simple Explanation

Git is a timeline system for your project. Every important saved state is a commit. A commit is like a permanent checkpoint containing what changed, who changed it, when, and why.

GitHub is an online collaboration home for Git repositories. Git works locally on your computer; GitHub stores a shared remote copy and adds teamwork tools.

## Core Ideas

- Repository: a project tracked by Git.
- Working directory: files you are editing right now.
- Staging area: a preparation area for the next commit.
- Commit: a saved snapshot of staged changes.
- Branch: a movable name pointing to a line of work.
- Merge: combining work from one branch into another.
- Remote: another copy of the repository, usually on GitHub.
- History: the chain of commits that tells the story of the project.

## Local vs Remote

Your local repo lives on your computer. The remote repo lives on a server like GitHub.

```powershell
git status       # Check local state
git fetch        # Download remote information
git push         # Send your commits to remote
git pull         # Fetch then integrate remote changes
```

## Why This Matters In Real Projects

Without a mental model, Git feels like memorizing random commands. With the model, commands become logical:

- `git add` moves changes into the staging area.
- `git commit` records staged changes.
- `git push` sends commits to GitHub.
- `git pull` brings others' commits to you.

## Practical Scenario

You edit `app.py`, stage it, commit it, and push it.

```powershell
git status
git add app.py
git commit -m "Add login validation"
git push
```

This means: "I changed a file, selected it for the next checkpoint, saved the checkpoint, and shared it."

## Common Mistakes

- Thinking GitHub and Git are the same thing.
- Committing huge unrelated changes together.
- Pulling or pushing without checking `git status`.
- Working directly on `main` when the team expects feature branches.

## Senior Developer Tips

- Treat commits like clean story chapters.
- Run `git status` often. It is your dashboard.
- Prefer small commits that explain one idea.
- Understand before using destructive commands.

## Mini Exercise

Explain these in your own words: repository, commit, branch, remote, staging area.

## Quick Reference

```powershell
git status
git log --oneline --graph --decorate
git branch
git remote -v
```

