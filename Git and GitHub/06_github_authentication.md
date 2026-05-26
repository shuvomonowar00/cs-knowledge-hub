# 06 GitHub Authentication

## Simple Explanation

Authentication proves to GitHub that you are allowed to read or write a repository. For Git operations, common choices are HTTPS with Git Credential Manager or SSH keys.

Official reference: https://docs.github.com/en/authentication

## HTTPS With Credential Manager

Git for Windows commonly uses Git Credential Manager. You sign in once, and Git stores credentials securely.

```powershell
git config --global credential.helper manager
git clone https://github.com/OWNER/REPO.git
```

## SSH Key Setup

Create a key:

```powershell
ssh-keygen -t ed25519 -C "you@example.com"
```

Start agent and add key:

```powershell
ssh-add ~/.ssh/id_ed25519
```

Copy the public key:

```powershell
Get-Content ~/.ssh/id_ed25519.pub
```

Add it in GitHub: Settings -> SSH and GPG keys.

Test:

```powershell
ssh -T git@github.com
```

## Personal Access Tokens

GitHub personal access tokens are used for API access and some HTTPS workflows. Use fine-grained tokens when possible and grant the minimum permissions needed.

## Commit Signing

Signed commits help prove a commit came from a trusted key.

GitHub supports GPG, SSH, and S/MIME commit signing.

Typical signing commands vary by key type, so follow GitHub's current signing docs when enabling it.

## Why This Matters In Real Projects

Authentication problems block pushing, cloning private repos, running automation, and proving code integrity.

## Common Mistakes

- Sharing private keys or tokens.
- Giving tokens too many permissions.
- Confusing SSH clone URLs with HTTPS clone URLs.
- Using expired tokens and thinking Git is broken.

## Senior Developer Tips

- Use SSH for frequent development if your team allows it.
- Use fine-grained tokens with short expiration.
- Never store tokens in repositories.
- Rotate credentials immediately if exposed.

## Mini Exercise

Set up SSH authentication, clone a test repository using SSH, and run `ssh -T git@github.com`.

## Quick Reference

```powershell
ssh-keygen -t ed25519 -C "you@example.com"
ssh-add ~/.ssh/id_ed25519
ssh -T git@github.com
git remote set-url origin git@github.com:OWNER/REPO.git
```

