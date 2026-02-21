---
name: branching
description: Git branching strategy and branch naming conventions
---

# Branching Strategy

Git branching conventions for consistent team collaboration.

## Branch Naming Convention

```
<type>/<issue-number>-<short-description>
```

### Types

| Type | When to Use | Example |
|------|------------|---------|
| `feature/` | New functionality | `feature/123-user-profiles` |
| `fix/` | Bug fixes | `fix/456-login-timeout` |
| `hotfix/` | Urgent production fixes | `hotfix/789-payment-crash` |
| `refactor/` | Code restructuring | `refactor/101-auth-module` |
| `docs/` | Documentation only | `docs/202-api-reference` |
| `chore/` | Maintenance tasks | `chore/303-update-deps` |
| `test/` | Test additions/fixes | `test/404-integration-coverage` |

### Naming Rules

- Lowercase only
- Use hyphens (`-`) to separate words
- Start with issue number when applicable
- Keep description short (2-4 words)
- No special characters except hyphens

### Examples

```
feature/123-user-profiles
feature/124-export-csv
fix/456-null-pointer-orders
fix/457-date-parsing
hotfix/789-payment-double-charge
refactor/101-extract-auth-service
chore/303-upgrade-node-22
```

## Main Branches

| Branch | Purpose | Protected |
|--------|---------|-----------|
| `main` | Production-ready code | Yes |
| `dev` | Development integration | Yes |
| `staging` | Pre-production testing | Optional |

## Workflow

### Starting New Work

```bash
# Always branch from dev (or main, depending on your flow)
git checkout dev
git pull origin dev
git checkout -b feature/123-user-profiles
```

### Keeping Branch Updated

```bash
# Rebase on dev to keep history clean
git fetch origin
git rebase origin/dev

# Or merge if team prefers
git merge origin/dev
```

### Finishing Work

```bash
# Push and create PR
git push -u origin feature/123-user-profiles
gh pr create --base dev --title "feat(users): add user profiles" --body "..."
```

### After PR Merged

```bash
# Clean up local branch
git checkout dev
git pull origin dev
git branch -d feature/123-user-profiles
```

## Hotfix Workflow

For urgent production fixes:

```bash
# Branch from main
git checkout main
git pull origin main
git checkout -b hotfix/789-payment-crash

# Fix, commit, push
git push -u origin hotfix/789-payment-crash

# Create PR to main AND dev
gh pr create --base main --title "fix(payments): resolve double charge"
# After merge to main, also merge/cherry-pick to dev
```

## Rules

- Never push directly to `main` or `dev`
- Always create a PR for code changes
- Delete branches after merge
- One logical change per branch
- Keep branches short-lived (ideally < 1 week)
- Rebase before creating PR to avoid merge conflicts

## Branch Protection (recommended)

Configure in GitHub Settings → Branches:

- `main`:
  - Require PR reviews (1+)
  - Require status checks to pass
  - No force pushes
  - No direct pushes

- `dev`:
  - Require PR reviews (1+)
  - Require status checks to pass
