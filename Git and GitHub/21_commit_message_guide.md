# 21 Commit Message Guide

## Simple Explanation

A commit message should answer one main question:

```text
What changed, and why does this commit exist?
```

A professional commit message is short, clear, searchable, and useful during review, debugging, release notes, and rollback.

Bad message:

```text
update
```

Better message:

```text
fix(auth): handle expired login token
```

## Recommended Standard

Use this convenient format for most projects:

```text
type(scope): short action-focused summary

Optional body explaining why, tradeoffs, or important details.

Optional footer with issue links or breaking-change notes.
```

Example:

```text
feat(auth): add password reset flow

Adds token generation, email delivery hook, and reset validation so users can recover locked accounts.

Fixes #42
```

This style is inspired by Conventional Commits, but you can use it even when a project does not strictly enforce Conventional Commits.

## Commit Message Anatomy

```text
feat(auth): add password reset flow
```

- `feat`: type of change.
- `auth`: scope or area changed.
- `add password reset flow`: clear summary in imperative style.

Imperative style means write like a command:

```text
add login validation
fix checkout crash
remove unused parser
```

Not:

```text
added login validation
fixed checkout crash
removing unused parser
```

## Common Types

Use these types as your default vocabulary:

```text
feat      New feature or capability
fix       Bug fix
docs      Documentation-only change
style     Formatting only, no behavior change
refactor  Code restructuring without changing behavior
perf      Performance improvement
test      Add or update tests
build     Build system or dependency change
ci        CI/CD workflow change
chore     Maintenance task
revert    Revert a previous commit
security  Security fix or hardening
```

## Scope Examples

The scope should name the area changed:

```text
auth
api
ui
db
docs
tests
deps
ci
config
parser
payment
```

If no scope feels useful, omit it:

```text
docs: update GitHub SSH setup notes
```

## Good Summary Rules

Keep the first line:

- Around 50 to 72 characters when possible.
- Specific enough to understand later.
- Written in imperative style.
- Without a period at the end.

Good:

```text
fix(api): return 404 for missing user profile
```

Weak:

```text
fix bugs
```

## When To Add a Body

Add a body when the commit needs context:

- Why the change was made.
- Important implementation decision.
- Risk, limitation, or migration note.
- Behavior that reviewers should notice.

Example:

```text
refactor(parser): split token normalization from validation

Separates normalization from validation so the parser can reuse normalized tokens in preview mode without running full validation.
```

## Footer Examples

Issue link:

```text
Fixes #42
```

Breaking change:

```text
BREAKING CHANGE: rename /users/:id/orders to /accounts/:id/orders
```

Co-authored commit:

```text
Co-authored-by: Name <name@example.com>
```

## Ready-To-Use Examples

Feature:

```text
feat(search): add filters for archived projects
```

Bug fix:

```text
fix(auth): prevent login with expired token
```

Documentation:

```text
docs(git): add commit message template guide
```

Refactor:

```text
refactor(api): extract response formatting helper
```

Tests:

```text
test(auth): cover password reset expiration
```

Dependency update:

```text
build(deps): upgrade fastapi to latest stable release
```

CI:

```text
ci(test): run unit tests on pull requests
```

Security:

```text
security(auth): reject weak reset tokens
```

Revert:

```text
revert: revert "feat(search): add archived project filters"
```

## File-Based Examples

If you changed `README.md` only:

```text
docs(readme): clarify setup instructions
```

If you changed `.gitignore`:

```text
chore(git): ignore local environment files
```

If you changed tests only:

```text
test(api): add coverage for missing user response
```

If you changed GitHub Actions:

```text
ci(actions): cache dependencies during test workflow
```

If you changed many files for one feature:

```text
feat(profile): add avatar upload workflow
```

If you changed many unrelated things, split them into multiple commits.

## Decision Guide

Use this quick decision path:

```text
Did it add user-visible capability?        -> feat
Did it fix broken behavior?                -> fix
Only docs changed?                         -> docs
Only tests changed?                        -> test
Only formatting changed?                   -> style
Code structure changed, behavior same?     -> refactor
Build/dependency changed?                  -> build
GitHub Actions or CI changed?              -> ci
Repo maintenance changed?                  -> chore
Security-related fix?                      -> security
```

## Avoid These Messages

Do not use:

```text
update
final
changes
fix
working
asdf
commit
latest
minor changes
```

They are not searchable and do not explain intent.

## Senior Developer Tips

- Make the commit message after reviewing `git diff --staged`.
- One commit should usually represent one logical idea.
- If the message needs "and", the commit may be too broad.
- Prefer clarity over cleverness.
- Follow the project's existing style if it already has one.
- Never hide risky behavior behind a vague message.

## Useful Git Workflow

Before committing:

```powershell
git status
git diff
git add <files>
git diff --staged
git commit
```

If you want to write a multi-line commit message:

```powershell
git commit
```

This opens your configured editor.

## Reusable Commit Template

Create a file named `.gitmessage` in your home directory:

```text
type(scope): short imperative summary

Why:
- 

What:
- 

Testing:
- 

Refs:
```

Configure Git to use it:

```powershell
git config --global commit.template "$HOME/.gitmessage"
```

Now `git commit` opens this template automatically.

## Compact Template For Daily Use

If the full template feels too much, use this mental template:

```text
type(scope): do something specific
```

Examples:

```text
feat(api): add document upload endpoint
fix(ui): keep sidebar state after refresh
docs(setup): explain local database config
test(parser): cover empty input handling
chore(git): add commit message guide
```

## Mini Exercise

Rewrite these weak messages:

```text
update files
fix bug
added stuff
changed docs
work in progress
```

Possible answers:

```text
docs(readme): add local setup steps
fix(auth): handle missing refresh token
feat(profile): add editable display name
docs(api): clarify pagination parameters
chore(wip): checkpoint profile form draft
```

Use `chore(wip)` only for private temporary commits. Clean it up before merging if the project expects polished history.

## Quick Reference

```text
feat(scope): add new capability
fix(scope): correct broken behavior
docs(scope): update documentation
refactor(scope): restructure without behavior change
test(scope): add or update tests
ci(scope): update automation
build(scope): update build or dependencies
chore(scope): maintain repo
security(scope): harden or fix security issue
```

