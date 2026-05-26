# 10 Stashing, Tags, and Releases

## Simple Explanation

Stash temporarily shelves unfinished work. Tags name important commits. Releases package a version for users.

## Stash

```powershell
git stash push -m "WIP profile form"
git stash list
git stash show -p stash@{0}
git stash pop
```

Use stash when you need to switch tasks but your work is not ready to commit.

## Tags

Lightweight tag:

```powershell
git tag v1.0.0
```

Annotated tag:

```powershell
git tag -a v1.0.0 -m "Release v1.0.0"
```

Push tags:

```powershell
git push origin v1.0.0
git push origin --tags
```

Prefer annotated tags for releases.

## Semantic Versioning Basics

Common format:

```text
MAJOR.MINOR.PATCH
```

- Major: breaking changes.
- Minor: backward-compatible features.
- Patch: backward-compatible fixes.

## GitHub Releases

A GitHub Release is built around a tag and can include notes, binaries, installers, archives, and changelog details.

## Why This Matters In Real Projects

Stash protects interrupted work. Tags and releases make production versions traceable.

## Common Mistakes

- Forgetting stashed work exists.
- Moving release tags after publishing.
- Tagging untested commits.

## Senior Developer Tips

- Prefer a temporary WIP commit on a private branch over long-term stash.
- Treat release tags as permanent.
- Generate release notes from PRs/issues when possible.

## Mini Exercise

Create unfinished work, stash it, switch branches, return, pop the stash, then create an annotated tag.

## Quick Reference

```powershell
git stash push -m "message"
git stash list
git stash pop
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

