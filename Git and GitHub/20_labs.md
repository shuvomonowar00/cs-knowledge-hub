# 20 Practical Labs

Use a safe practice folder, not an important project.

```powershell
mkdir git-practice
cd git-practice
```

## Lab 1: Create First Local Repository

Goal: understand `init`, `status`, and first commit.

```powershell
git init
"# Practice Project" | Set-Content README.md
git status
git add README.md
git commit -m "Add README"
git log --oneline
```

Success: you have one commit.

## Lab 2: Track, Stage, Commit, and Inspect

```powershell
"print('Hello Git')" | Set-Content app.py
git diff
git add app.py
git diff --staged
git commit -m "Add hello script"
git show --stat
```

Success: you can explain unstaged vs staged diff.

## Lab 3: Use `.gitignore`

```powershell
".env" | Set-Content .gitignore
"SECRET=demo" | Set-Content .env
"SECRET=" | Set-Content .env.example
git status
git add .gitignore .env.example
git commit -m "Add environment example and ignore real env"
```

Success: `.env` is not tracked.

## Lab 4: Create Branches and Merge

```powershell
git switch -c feature/about
"About page" | Set-Content about.md
git add about.md
git commit -m "Add about page"
git switch main
git merge feature/about
```

Success: `about.md` exists on `main`.

## Lab 5: Resolve a Merge Conflict

```powershell
git switch -c feature/title-a
"Title A" | Set-Content title.txt
git add title.txt
git commit -m "Add title A"
git switch main
"Title main" | Set-Content title.txt
git add title.txt
git commit -m "Add title main"
git merge feature/title-a
```

Resolve the file, then:

```powershell
git add title.txt
git commit
```

Success: conflict markers are gone.

## Lab 6: Connect Local Repo to GitHub

Create an empty GitHub repository, then:

```powershell
git remote add origin https://github.com/OWNER/REPO.git
git push -u origin main
git remote -v
```

Success: GitHub shows your files.

## Lab 7: Push, Pull, Fetch, and Upstream

```powershell
git switch -c feature/readme-note
"New note" | Set-Content note.md
git add note.md
git commit -m "Add note"
git push -u origin feature/readme-note
git branch -vv
git fetch origin
```

Success: you can identify the upstream branch.

## Lab 8: Create a Pull Request

On GitHub:

1. Open a PR from `feature/readme-note` to `main`.
2. Add a clear description.
3. Review the Files changed tab.
4. Merge the PR.
5. Delete the branch.

Locally:

```powershell
git switch main
git pull
git branch -d feature/readme-note
```

Success: local `main` includes the merged PR.

## Lab 9: Undo Mistakes Safely

```powershell
"mistake" | Set-Content mistake.txt
git add mistake.txt
git commit -m "Add mistaken file"
git reset --soft HEAD~1
git status
git commit -m "Add corrected file"
git revert HEAD
```

Success: you understand reset vs revert.

## Lab 10: Rebase and Squash

```powershell
git switch -c feature/messy
"one" | Set-Content messy.txt
git add messy.txt
git commit -m "wip one"
"two" | Add-Content messy.txt
git add messy.txt
git commit -m "wip two"
"three" | Add-Content messy.txt
git add messy.txt
git commit -m "wip three"
git rebase -i HEAD~3
```

Squash into one clean commit.

Success: history has one clear feature commit.

## Lab 11: Use Stash

```powershell
"unfinished" | Set-Content unfinished.txt
git stash push -m "WIP unfinished lab"
git stash list
git stash pop
```

Success: unfinished work disappears and returns.

## Lab 12: Tag a Release

```powershell
git tag -a v0.1.0 -m "Release v0.1.0"
git tag
git show v0.1.0
```

Optional:

```powershell
git push origin v0.1.0
```

Success: tag points to the release commit.

## Lab 13: Use Bisect

Create a simple script or file where one commit introduces a bug. Then:

```powershell
git bisect start
git bisect bad
git bisect good <old-good-commit>
```

Test each selected commit and mark:

```powershell
git bisect good
git bisect bad
git bisect reset
```

Success: Git identifies the bad commit.

## Lab 14: Build Simple GitHub Actions CI

Create:

```text
.github/workflows/ci.yml
```

Example:

```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "CI is working"
```

Push and check the Actions tab.

Success: workflow completes successfully.

## Lab 15: Senior Team Workflow Simulation

Goal: practice issue to release.

1. Create a GitHub issue.
2. Create a branch named from the issue.
3. Make two focused commits.
4. Push branch.
5. Open PR with `Fixes #issue-number`.
6. Confirm CI passes.
7. Merge PR.
8. Pull latest `main`.
9. Tag release.
10. Create GitHub Release.

Success: you can explain every step and why it exists.
