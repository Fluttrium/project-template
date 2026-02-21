---
name: git-commit-reference
description: Quick reference for git commit message format and setup
---

# Git Commit Quick Reference

## Format

```
<type>(<scope>): <description>
```

## Common Types

- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation
- `refactor` - Code restructuring
- `perf` - Performance improvement
- `test` - Testing
- `chore` - Maintenance

## Common Scopes

Use scopes that match your project structure. Examples:

- Service/app names (e.g., `api`, `frontend`, `auth`)
- Module paths (e.g., `api/users`, `api/orders`)
- Shared packages (e.g., `common`, `shared`)
- Infrastructure (e.g., `docker`, `ci`)

## Examples

### Good

```bash
feat(api/users): add user profile endpoint
fix(db): resolve foreign key constraint
docs(api): update OpenAPI specs
refactor(frontend/components): extract reusable component
perf(api): optimize database query
```

### Bad

```bash
fix stuff
Update files
new feature
WIP: something
Fixed the bug
```

## Breaking Changes

Add `!` after scope:

```bash
feat(api/users)!: restructure response format

BREAKING CHANGE: User responses now include new fields.
Migration: Use response.newField instead of response.oldField
```

## Multi-Service Changes

```bash
feat(*): implement unified error handling
refactor(api,frontend): standardize auth flow
```

## Tips

- Keep description under 72 characters
- Use imperative mood ("add" not "added")
- No period at end of description
- Include body for complex changes
- Reference issues: `Closes #123`
