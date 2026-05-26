# 15 Security and Best Practices

## Simple Explanation

Git and GitHub security means protecting code, secrets, identities, dependencies, and the main branch.

Official reference: https://docs.github.com/en/code-security

## Never Commit Secrets

Examples of secrets:

- API keys.
- Passwords.
- Private keys.
- Tokens.
- Production credentials.

Use `.env` locally and commit `.env.example` instead.

## If a Secret Is Committed

1. Rotate or revoke the secret immediately.
2. Remove it from the code.
3. Clean history only if needed and coordinated.
4. Notify the team.

Removing the file in a later commit does not make the old secret safe.

## Dependabot and Alerts

GitHub can alert you about vulnerable dependencies and create update PRs.

## Branch Protection

Recommended protections for important branches:

- Require pull request reviews.
- Require status checks.
- Require conversation resolution.
- Restrict direct pushes.
- Require signed commits when appropriate.

## CODEOWNERS

`CODEOWNERS` automatically requests review from responsible people.

Example:

```text
/security/ @org/security-team
*.md @org/docs-team
```

## Least Privilege

Give tokens, apps, and collaborators only the permissions they need.

## Why This Matters In Real Projects

Security mistakes in Git history can become public, permanent, and expensive.

## Common Mistakes

- Putting secrets in Actions logs.
- Giving broad token permissions.
- Bypassing PR review for urgent work.
- Ignoring dependency alerts.

## Senior Developer Tips

- Treat history as potentially permanent.
- Protect `main`.
- Use short-lived or fine-grained credentials.
- Review CI permissions and third-party actions.

## Mini Exercise

Create a sample `.env.example`, add `.env` to `.gitignore`, and create a sample `CODEOWNERS` rule.

## Quick Reference

```text
.env
*.pem
id_rsa
```

Security response mindset: prevent, detect, rotate, clean, learn.
