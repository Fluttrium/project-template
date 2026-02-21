---
name: pr-template
description: Pull request creation guidelines and template
---

# Pull Request Template

Standards for creating consistent, reviewable pull requests.

## PR Title Format

```
<type>(<scope>): <short description>
```

Keep under 70 characters. Same conventions as commit messages.

**Examples:**
```
feat(api/users): add user profile endpoint
fix(auth): resolve token refresh race condition
refactor(frontend): migrate to new routing library
```

## PR Description Template

```markdown
## Summary

Brief description of what this PR does and why.

- Bullet point of key change 1
- Bullet point of key change 2
- Bullet point of key change 3

## Related Issues

Closes #123
Refs #456

## Changes

### Added
- New endpoint `POST /api/users/profile`
- Profile validation schema

### Changed
- Updated user model to include profile fields

### Removed
- Deprecated `/api/users/info` endpoint

## Screenshots (if UI changes)

| Before | After |
|--------|-------|
| screenshot | screenshot |

## Test Plan

- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Edge cases covered

## Checklist

- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Documentation updated (if needed)
- [ ] No breaking changes (or documented in description)
- [ ] Database migrations included (if needed)
```

## Guidelines

### Size

- Keep PRs small and focused (under 400 lines of changes ideally)
- One logical change per PR
- If a PR is too large, break it into smaller PRs

### Description Quality

- Explain **why**, not just **what**
- Link to relevant issues or discussions
- Include context for reviewers who may not know the background
- Add screenshots for UI changes

### Draft PRs

Use draft PRs for:
- Work in progress that needs early feedback
- Changes that depend on other PRs
- Experimental approaches you want to discuss

```bash
gh pr create --draft --title "feat(api): add user profiles" --body "..."
```

### Labels

Use labels to categorize PRs:
- `bug`, `feature`, `refactor`, `docs`, `chore`
- `breaking-change` for breaking changes
- `needs-review`, `ready-to-merge`

## Creating a PR via CLI

```bash
gh pr create \
  --title "feat(api/users): add user profile endpoint" \
  --body "$(cat <<'EOF'
## Summary

Add user profile management endpoint.

- New `POST /api/users/profile` endpoint
- Profile validation with zod schema
- Integration tests for all CRUD operations

Closes #123

## Test Plan

- [x] Integration tests added
- [x] Manual testing completed
EOF
)"
```
