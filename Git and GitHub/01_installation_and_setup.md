# 01 Installation and Setup

## Simple Explanation

Before using Git professionally, configure your identity, editor, default branch behavior, line endings, and credentials. Setup matters because every commit records your name and email.

## Install and Check Git

Download Git from https://git-scm.com/downloads or use a package manager.

```powershell
git --version
git help
git help config
```

## Config Levels

Git has multiple configuration levels:

- System: for all users on the machine.
- Global: for your user account.
- Local: for one repository.

Local overrides global. Global overrides system.

```powershell
git config --list --show-origin
git config --global --list
git config --local --list
```

## Identity Setup

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

For a work repo, use local config:

```powershell
git config --local user.email "you@company.com"
```

## Default Branch

```powershell
git config --global init.defaultBranch main
```

## Editor

```powershell
git config --global core.editor "code --wait"
```

## Windows Line Endings

On Windows, a common setup is:

```powershell
git config --global core.autocrlf true
```

Teams often also use `.gitattributes` for stricter consistency.

## Useful Aliases

```powershell
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --decorate --all"
```

## Credential Helpers

Git Credential Manager is commonly used with Git for Windows and GitHub authentication.

```powershell
git config --global credential.helper manager
```

## Why This Matters In Real Projects

Bad setup causes confusing commits, wrong email identity, repeated login prompts, and line-ending noise in diffs.

## Common Mistakes

- Using personal email in company repositories.
- Forgetting local config for special projects.
- Not checking config origin.
- Copying aliases without understanding them.

## Senior Developer Tips

- Always run `git config --list --show-origin` when debugging setup.
- Use local identity for client/company repositories.
- Keep aliases helpful but not mysterious.

## Mini Exercise

Set your global name and email, then create a test repo and override only the local email.

## Quick Reference

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --local user.email "project@example.com"
git config --list --show-origin
```

