# 03 Tracking and Ignoring Files

## Simple Explanation

Git only records files you ask it to track. Some files should never be committed, such as secrets, build outputs, dependency folders, temporary files, and local editor settings.

## Tracked and Untracked

- Untracked: Git sees the file but is not recording it yet.
- Tracked: Git knows the file and can detect changes.
- Ignored: Git intentionally does not show or track the file.

```powershell
git status
git add app.py
git commit -m "Track app file"
```

## `.gitignore`

Example:

```gitignore
# Python
__pycache__/
*.pyc
.venv/

# Environment
.env

# Build output
dist/
build/

# OS/editor
.DS_Store
.vscode/
```

## Global Gitignore

Use this for personal machine files that should not appear in every project.

```powershell
git config --global core.excludesfile "$HOME/.gitignore_global"
```

## Stop Tracking a File But Keep It Locally

If a file is already tracked, adding it to `.gitignore` is not enough.

```powershell
git rm --cached .env
git commit -m "Stop tracking environment file"
```

## Rename or Move Files

```powershell
git mv old-name.md new-name.md
git commit -m "Rename documentation file"
```

## Why This Matters In Real Projects

Accidentally committing secrets or generated files creates security and maintenance problems.

## Common Mistakes

- Committing `.env` files.
- Adding `.gitignore` after secrets were already committed and thinking history is clean.
- Ignoring files that the project actually needs.

## Senior Developer Tips

- Add `.gitignore` at project start.
- Use language/framework templates from GitHub or official ecosystem examples.
- If a secret enters history, rotate the secret. Removing the file later is not enough.

## Mini Exercise

Create `.env`, ignore it, confirm `git status` does not show it, then create a tracked sample file like `.env.example`.

## Quick Reference

```powershell
git status --ignored
git rm --cached <file>
git mv <old> <new>
git check-ignore -v <file>
```

