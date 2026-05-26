# 11 Advanced Git Internals

## Simple Explanation

Git stores content as objects. Understanding objects makes advanced Git less mysterious.

## Main Object Types

- Blob: file content.
- Tree: directory listing pointing to blobs and trees.
- Commit: metadata plus pointer to a tree and parent commit.
- Tag: named pointer, usually to a commit.

## Important References

- `HEAD`: where you currently are.
- Branch ref: a name pointing to a commit, such as `refs/heads/main`.
- Remote-tracking ref: your local view of remote branches, such as `origin/main`.
- Index: staging area.

## Inspect Internals

```powershell
git cat-file -t HEAD
git cat-file -p HEAD
git ls-tree HEAD
git rev-parse HEAD
```

## Packfiles and Garbage Collection

Git compresses objects into packfiles for efficiency.

```powershell
git gc
git count-objects -v
```

## Shallow Clone

```powershell
git clone --depth 1 https://github.com/OWNER/REPO.git
```

Useful for CI or large repos, but limited history can affect some commands.

## Bare Repository

A bare repo has no working directory. Servers commonly use bare-style storage.

```powershell
git init --bare repo.git
```

## Worktrees

Worktrees let one repo have multiple working directories.

```powershell
git worktree add ../project-hotfix hotfix/login
git worktree list
```

## Submodules

Submodules embed another Git repo at a specific commit.

```powershell
git submodule add <url> vendor/library
git submodule update --init --recursive
```

Use submodules carefully because they add workflow complexity.

## Why This Matters In Real Projects

Internals help you debug detached HEAD, refs, corrupted repos, large history, submodules, and CI clone behavior.

## Common Mistakes

- Editing `.git` manually.
- Assuming `origin/main` is live remote state before running `fetch`.
- Using submodules when a package manager would be simpler.

## Senior Developer Tips

- Learn refs and HEAD deeply.
- Prefer simple dependency management before submodules.
- Use worktrees for hotfixes and parallel tasks.

## Mini Exercise

Create a repo, make a commit, inspect the commit, tree, and blob objects with `git cat-file`.

## Quick Reference

```powershell
git cat-file -p HEAD
git ls-tree HEAD
git rev-parse --show-toplevel
git worktree list
git submodule update --init --recursive
```

