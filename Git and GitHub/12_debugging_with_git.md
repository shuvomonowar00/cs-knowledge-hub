# 12 Debugging With Git

## Simple Explanation

Git can help you find when, why, and by whom a bug entered the project.

## Blame

```powershell
git blame file.py
git blame -L 10,30 file.py
```

`blame` shows the last commit that changed each line. Use it to find context, not to attack people.

## Grep

```powershell
git grep "function_name"
git grep -n "TODO"
```

## Log Search

```powershell
git log --oneline -- README.md
git log -S "oldFunctionName"
git log --grep "login"
```

`-S` searches for changes in the number of occurrences of a string.

## Bisect

`bisect` finds the commit that introduced a bug by binary search.

```powershell
git bisect start
git bisect bad
git bisect good <known-good-commit>
# test current commit
git bisect good
# or
git bisect bad
git bisect reset
```

Automated:

```powershell
git bisect run npm test
```

## Why This Matters In Real Projects

Senior developers do not only fix bugs. They trace root causes and understand history.

## Common Mistakes

- Treating `blame` as personal blame.
- Forgetting `git bisect reset`.
- Searching only the current code instead of history.

## Senior Developer Tips

- Use `git log -S` when a function or config disappeared.
- Use `bisect` when nobody knows when the bug started.
- Read the PR linked to the suspicious commit.

## Mini Exercise

Create a bug in one commit, fix or detect it with a simple test script, then use `git bisect` to find the bad commit.

## Quick Reference

```powershell
git blame <file>
git grep <text>
git log -S <text>
git log --grep <text>
git bisect start
```

