# 05 Remote Repositories and GitHub

## Simple Explanation

A remote is another copy of your repository. GitHub hosts the remote so you can back up code, collaborate, review changes, and run automation.

## Check Remotes

```powershell
git remote -v
```

Common remote name:

```text
origin
```

`origin` is not magic. It is just the default name Git gives the remote you cloned from.

## Add a Remote

```powershell
git remote add origin https://github.com/OWNER/REPO.git
```

## Fetch, Pull, Push

```powershell
git fetch origin
git pull
git push
```

- `fetch`: download remote commits and refs, but do not change your branch.
- `pull`: fetch and integrate into your current branch.
- `push`: upload your local commits.

## Upstream Branch

The upstream branch is the remote branch your local branch tracks.

```powershell
git push -u origin main
git branch -vv
```

After `-u`, future `git push` and `git pull` know the default remote branch.

## HTTPS vs SSH

HTTPS:

```text
https://github.com/OWNER/REPO.git
```

SSH:

```text
git@github.com:OWNER/REPO.git
```

HTTPS is simple with credential manager. SSH is common for frequent developer use.

## Why This Matters In Real Projects

Remote commands are how your local work joins the team's shared work.

## Common Mistakes

- Using `pull` without understanding it may create unexpected merges.
- Pushing to the wrong remote.
- Forgetting `-u` on first push.

## Senior Developer Tips

- Use `git fetch` first when you want to inspect remote changes safely.
- Run `git branch -vv` to understand tracking.
- Prefer pull requests over direct pushes to protected branches.

## Mini Exercise

Create a GitHub repo, add it as `origin`, push `main`, then create and push a feature branch.

## Quick Reference

```powershell
git remote -v
git remote add origin <url>
git fetch origin
git pull
git push -u origin <branch>
git branch -vv
```

