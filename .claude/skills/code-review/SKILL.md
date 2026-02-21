---
name: code-review
description: Code review guidelines and best practices
---

# Code Review Guidelines

Standards for conducting and receiving code reviews.

## Reviewer Checklist

### Correctness

- [ ] Does the code do what it's supposed to do?
- [ ] Are edge cases handled?
- [ ] Are error conditions handled properly?
- [ ] Is the logic correct and complete?

### Security

- [ ] No hardcoded secrets or credentials
- [ ] Input validation at system boundaries
- [ ] No SQL injection, XSS, or command injection vulnerabilities
- [ ] Proper authentication/authorization checks
- [ ] Sensitive data not logged or exposed

### Performance

- [ ] No N+1 query problems
- [ ] No unnecessary database calls in loops
- [ ] Appropriate use of caching (if applicable)
- [ ] No memory leaks or resource leaks
- [ ] Pagination for list endpoints

### Code Quality

- [ ] Clear naming (variables, functions, classes)
- [ ] No dead code or commented-out code
- [ ] DRY — no unnecessary duplication
- [ ] Functions are focused (single responsibility)
- [ ] Appropriate error messages

### Testing

- [ ] Tests cover the main functionality
- [ ] Tests cover error cases
- [ ] Tests are not flaky
- [ ] Test names clearly describe what they test

### Documentation

- [ ] Complex logic has comments explaining **why**
- [ ] Public APIs have documentation
- [ ] Breaking changes are documented
- [ ] README updated if needed

## Comment Format

### Prefixes

Use prefixes to indicate the nature of your comment:

| Prefix | Meaning |
|--------|---------|
| `nit:` | Minor style/preference suggestion, non-blocking |
| `suggestion:` | Alternative approach worth considering |
| `question:` | Seeking clarification, not necessarily a change request |
| `issue:` | Something that needs to be fixed before merging |
| `praise:` | Something done well, worth highlighting |

### Examples

```
nit: Could rename `data` to `userProfile` for clarity.

suggestion: Consider using a Map here instead of an object
for better performance with frequent lookups.

question: Is this timeout value configurable? What happens
if the external service takes longer?

issue: This SQL query is vulnerable to injection.
Use parameterized queries instead.

praise: Great use of the strategy pattern here —
makes it very easy to add new providers.
```

## Review Etiquette

### For Reviewers

- Review promptly (within 1 business day)
- Be constructive, not critical
- Suggest solutions, not just problems
- Approve if changes are minor (nits only)
- Distinguish between blocking and non-blocking comments
- Acknowledge good work

### For Authors

- Keep PRs small and focused
- Respond to all comments
- Don't take feedback personally
- Explain your reasoning when disagreeing
- Mark resolved conversations

## What to Focus On

### Always Review Carefully

- Business logic correctness
- Security implications
- Database migrations and schema changes
- API contract changes
- Error handling

### Quick Scan Is Usually Enough

- Formatting (should be handled by linters)
- Import ordering (should be handled by tooling)
- Simple refactors with good test coverage

## Auto-Review with AI

When using AI for code review, focus on:

1. **Security scan** — check for common vulnerabilities
2. **Logic review** — verify business logic correctness
3. **Test coverage** — ensure tests cover the changes
4. **Style consistency** — match project conventions

AI review supplements but doesn't replace human review for:
- Architecture decisions
- Business requirement alignment
- Team convention discussions
