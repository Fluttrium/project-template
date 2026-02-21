---
name: env-management
description: Environment variables and secrets management guidelines
---

# Environment Management

Guidelines for managing `.env` files, secrets, and configuration across environments.

## File Structure

```
project/
├── .env                 # Local development (GITIGNORED)
├── .env.example         # Template with all variables (COMMITTED)
├── .env.test            # Test environment (GITIGNORED)
└── .gitignore           # Must include .env*
```

## .env.example

Always maintain an up-to-date `.env.example` with all required variables:

```bash
# ===================
# Application
# ===================
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000

# ===================
# Database
# ===================
DATABASE_URL=postgresql://user:password@localhost:5432/your_db

# ===================
# Authentication
# ===================
JWT_SECRET=your-jwt-secret-here
JWT_EXPIRATION=3600

# ===================
# External Services
# ===================
# REDIS_URL=redis://localhost:6379
# SMTP_HOST=smtp.example.com
# SMTP_PORT=587
# S3_BUCKET=your-bucket
# S3_ACCESS_KEY=your-key
# S3_SECRET_KEY=your-secret
```

### Rules for .env.example

- Include ALL variables needed to run the project
- Use placeholder values (never real secrets)
- Group variables by category with comments
- Comment out optional variables
- Add descriptions for non-obvious variables

## .gitignore

Always include these patterns:

```gitignore
# Environment files
.env
.env.local
.env.*.local
.env.test
.env.production

# Keep the example
!.env.example
```

## Secret Management

### Never Commit Secrets

These should NEVER be in git:
- API keys and tokens
- Database passwords
- JWT secrets
- Encryption keys
- OAuth client secrets
- Private keys

### How to Handle Secrets

| Environment | Method |
|-------------|--------|
| Local dev | `.env` file (gitignored) |
| CI/CD | GitHub Secrets / pipeline variables |
| Staging/Prod | Server env vars, Docker secrets, or vault |

### If You Accidentally Commit a Secret

```bash
# 1. Immediately rotate the compromised secret
# 2. Remove from history (if not pushed)
git reset --soft HEAD~1

# 3. If already pushed, consider the secret compromised
#    Rotate it immediately regardless of cleanup
```

## Adding a New Variable

When adding a new environment variable:

1. Add it to `.env.example` with a placeholder value
2. Add it to your local `.env` with the real value
3. Document it in the relevant README or docs
4. Update deployment configs (docker-compose, CI/CD)
5. Notify the team

```bash
# .env.example
NEW_SERVICE_API_KEY=your-api-key-here

# .env (local)
NEW_SERVICE_API_KEY=sk_live_abc123...
```

## Validation

Validate environment variables at startup to fail fast:

```typescript
// Example: validate required vars at app start
const required = ['DATABASE_URL', 'JWT_SECRET', 'PORT'];
for (const key of required) {
  if (!process.env[key]) {
    throw new Error(`Missing required environment variable: ${key}`);
  }
}
```

## Docker / Docker Compose

```yaml
# docker-compose.yml
services:
  app:
    env_file:
      - .env
    environment:
      # Override or add specific vars
      NODE_ENV: production
```

## Multiple Environments

### Convention

```
.env              → local development
.env.test         → test environment
.env.staging      → staging (if needed locally)
```

### Loading Priority

Most frameworks load in this order (later overrides earlier):
1. `.env`
2. `.env.local`
3. `.env.{NODE_ENV}`
4. `.env.{NODE_ENV}.local`
5. Actual OS environment variables (highest priority)

## Checklist

- [ ] `.env` is in `.gitignore`
- [ ] `.env.example` exists and is up to date
- [ ] No real secrets in `.env.example`
- [ ] All required variables are documented
- [ ] Startup validation for critical variables
- [ ] Team notified when new variables are added
- [ ] CI/CD secrets configured for all environments
