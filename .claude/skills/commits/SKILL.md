---
name: commits
description: Git commit message guidelines and conventions for the project
---

# Git Commit Message Guidelines

Standards for commit messages to ensure consistency, clarity, and maintainability.

## Commit Message Format

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Structure Rules

- **Header**: `<type>(<scope>): <description>` (max 72 characters)
- **Body**: Detailed explanation (wrap at 72 characters)
- **Footer**: Breaking changes, issue references, co-authors

## Type Categories

| Type | Description | When to Use |
|------|-------------|-------------|
| `feat` | New feature | Adding new functionality |
| `fix` | Bug fix | Fixing existing functionality |
| `docs` | Documentation | README, API docs, comments |
| `style` | Code style | Formatting, linting (no logic change) |
| `refactor` | Code refactoring | Restructuring without changing behavior |
| `perf` | Performance improvement | Optimizations |
| `test` | Testing | Adding/updating tests |
| `build` | Build system | Dependencies, build scripts |
| `ci` | CI/CD changes | GitHub Actions, deployment |
| `chore` | Maintenance | Routine tasks, tooling |
| `revert` | Revert commit | Undoing previous changes |

## Scope Guidelines

Scopes should reflect the project's structure. Use the module or service name that best describes where the change was made.

### Examples of Scopes

- Service/app names (e.g., `api`, `frontend`, `auth`)
- Module names (e.g., `api/users`, `api/orders`)
- Shared packages (e.g., `common`, `shared`)
- Infrastructure (e.g., `docker`, `ci`)
- Documentation (e.g., `docs`)

### Multi-Service Scopes

- `*` - Changes affecting multiple services
- `root` - Root-level configuration changes

## Breaking Changes

### Marking Breaking Changes

Add `!` after the type/scope:

```
feat(api/users)!: restructure user response format
```

### Breaking Change Footer

Always include a footer explaining the breaking change:

```
BREAKING CHANGE: User responses now include additional fields.
Migration guide: Update clients to use response.newField instead of response.oldField
```

## Examples

### Good Commit Messages

```bash
feat(api/users): add user profile endpoint
fix(db): resolve foreign key constraint issue
docs(api): update OpenAPI specs
refactor(frontend/components): extract reusable form component
perf(api): optimize database query performance
```

### Bad Commit Messages

```bash
fix stuff                           # Too vague
Update files                        # No context
feat: new feature                   # Missing scope
WIP: working on something           # Not descriptive
Fixed bug in the thing              # Informal, unclear
```

## Detailed Commit Body Guidelines

### When to Include a Body

- The change is complex or non-obvious
- Multiple files/modules are affected
- Breaking changes need explanation
- Context is needed for future developers

### Body Format

```
feat(api/users): add role-based access control

- Add role field to user model
- Implement permission checking middleware
- Support admin and member roles
- Add utility functions for role validation

This enables fine-grained access control for different user types
and properly routes requests based on permissions.
```

## Footer Guidelines

### Issue References

```bash
Closes #123
Fixes #456, #789
Refs #101
```

### Co-authors

```bash
Co-authored-by: Name <email@example.com>
```

## Tips

- Keep description under 72 characters
- Use imperative mood ("add" not "added")
- No period at end of description
- Include body for complex changes
- Reference issues: `Closes #123`
