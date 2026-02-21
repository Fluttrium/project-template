---
name: db-manager
description: Branch-isolated PostgreSQL database management for parallel development without collisions
---

# Database Manager

CLI tool for managing branch-isolated PostgreSQL databases to eliminate developer collisions.

## Problem Solved

Multiple developers working on different branches with schema changes caused database collisions. This tool provides **isolated databases per branch** for independent parallel development.

## Quick Commands

```bash
npm run db:create          # Create DB for current branch
npm run db:switch          # Switch to current branch's DB
npm run db:list            # List all databases
npm run db:delete          # Delete current branch's DB
npm run db:cleanup         # Remove stale databases (>7 days)
npm run db:clone -- dev    # Clone 'dev' database to current branch
```

## Core Workflow

### Starting New Feature

```bash
git checkout -b feature/123-new-feature
npm run db:create
# → Creates <project_prefix>_feature_123_new_feature
# → Updates .env files
# → Runs migrations
# → Database ready
```

### Switching Branches

```bash
git checkout dev
npm run db:switch
# → Updates .env to use <project_prefix>_dev
# → Restart services to pick up new DATABASE_URL
```

### Cleaning Up

```bash
npm run db:cleanup
# → Lists databases unused for >7 days
# → Prompts for confirmation
# → Deletes selected databases
```

## Database Naming Convention

Branch names are sanitized for PostgreSQL:

| Branch | Database Name |
|--------|---------------|
| `dev` | `<prefix>_dev` |
| `feature/123-profile` | `<prefix>_feature_123_profile` |
| `fix/bug-456` | `<prefix>_fix_bug_456` |

**Rules:**
- Lowercase
- Special chars → `_`
- Prefix: configured in `db-manager.config.json`

## Command Reference

### `npm run db:create`

Creates database for current or specified branch.

```bash
# Current branch
npm run db:create

# Specific branch
npm run db:create -- --branch feature/456

# Skip migrations
npm run db:create -- --skip-migrations
```

**Steps:**
1. Sanitize branch name
2. Create PostgreSQL database
3. Update `.env` files (configured paths)
4. Run migrations
5. Track metadata

### `npm run db:switch`

Switch active database by updating `.env` files.

```bash
# Current branch
npm run db:switch

# Specific branch
npm run db:switch -- --branch dev
```

**Important:** Restart services after switching to pick up new `DATABASE_URL`.

### `npm run db:delete`

Delete a branch database.

```bash
# Current branch
npm run db:delete

# Specific branch
npm run db:delete -- --branch old-feature

# Force delete protected branch
npm run db:delete -- --branch dev --force
```

**Safety:**
- Confirmation prompt
- Protected branches (`main`, `dev`, `staging`) require `--force`
- System databases (`postgres`, `template0`, `template1`) cannot be deleted

### `npm run db:list`

List all project databases with metadata.

```bash
npm run db:list
```

**Shows:**
- Database name
- Size
- Associated branch
- Last used
- Active marker (→) for current database

### `npm run db:cleanup`

Remove stale databases.

```bash
# Default: 7+ days unused
npm run db:cleanup

# Custom threshold
npm run db:cleanup -- --days 14

# Preview only
npm run db:cleanup -- --dry-run

# Skip confirmation
npm run db:cleanup -- --force
```

### `npm run db:clone`

Clone existing database.

```bash
# Clone 'dev' to current branch
npm run db:clone -- dev

# Clone to specific target
npm run db:clone -- dev --target feature/123-test

# Skip migrations
npm run db:clone -- dev --skip-migrations
```

## Configuration

Edit `scripts/db-manager/config/db-manager.config.json`:

```json
{
  "postgres": {
    "host": "localhost",
    "port": 5432,
    "user": "postgres",
    "password": "<your-password>",
    "adminDb": "postgres",
    "docker": {
      "containerName": "database"
    }
  },
  "naming": {
    "prefix": "<your_project_prefix>",
    "separator": "_"
  },
  "envFiles": [
    ".env"
  ],
  "cleanup": {
    "staleAfterDays": 7,
    "protectedDatabases": ["postgres", "template0", "template1"],
    "protectedBranches": ["main", "dev", "staging"]
  },
  "migrations": {
    "autoRun": true,
    "command": "<your-migration-command>"
  }
}
```

## Docker Support

Automatically detects and supports Docker PostgreSQL:

1. Checks if Docker is available
2. Checks if configured container is running
3. Uses `docker exec` for operations when in Docker mode

**No extra configuration needed.**

## Best Practices

### DO

- Create new database when starting a feature branch
- Switch databases when switching branches
- Run `db:cleanup` regularly (weekly)
- Use `db:clone dev` to start with clean data
- Commit schema migrations, not .env changes

### DON'T

- Share databases between branches
- Commit `.env` files with DATABASE_URL
- Delete `dev` or `main` databases without good reason
- Forget to restart services after `db:switch`

## Common Scenarios

### Scenario 1: Starting New Feature

```bash
git checkout -b feature/123-new-page
npm run db:create
npm run dev  # Services use new isolated database
```

### Scenario 2: Testing Migration on Clean Data

```bash
npm run db:clone -- dev --target feature/123-test
npm run db:switch -- --branch feature/123-test
npm run dev
# Test migration, then delete test database
npm run db:delete -- --branch feature/123-test
```

### Scenario 3: Switching Context

```bash
# Working on feature A
git checkout feature/100
npm run db:switch

# Quick bug fix on dev
git checkout dev
npm run db:switch
# Fix bug, commit

# Back to feature A
git checkout feature/100
npm run db:switch
```

### Scenario 4: Weekly Cleanup

```bash
npm run db:cleanup
# Reviews list of stale databases
# Confirms deletion
# Frees up disk space
```

## Metadata Tracking

Database metadata is stored in `.db-manager-metadata.json` (gitignored):

```json
{
  "databases": [
    {
      "name": "<prefix>_feature_123",
      "branch": "feature/123-new-feature",
      "created": "2026-01-28T10:00:00Z",
      "lastUsed": "2026-01-29T14:30:00Z"
    }
  ]
}
```

**Updated by:**
- `db:create` - adds entry
- `db:switch` - updates lastUsed
- `db:delete` - removes entry
- `db:cleanup` - uses lastUsed for staleness check

## Git Integration

Auto-detects current branch via `git rev-parse --abbrev-ref HEAD`.

## Troubleshooting

### "Database already exists"

Database for this branch was already created.

**Fix:**
```bash
npm run db:switch  # Switch to it
# or
npm run db:delete  # Delete and recreate
npm run db:create
```

### "Connection refused"

PostgreSQL not running.

**Fix:**
```bash
docker compose up -d database
```

### "Permission denied"

Wrong credentials in config.

**Fix:** Update `scripts/db-manager/config/db-manager.config.json`

### Migrations fail after creation

Database created but migrations didn't run.

**Fix:** Run your migration command manually.

### Services still use old database after switch

Services need restart to pick up new `DATABASE_URL`.

**Fix:**
```bash
# Stop services (Ctrl+C or docker compose down)
# Start with new DATABASE_URL
npm run dev
```

## When to Use Each Command

| Situation | Command |
|-----------|---------|
| Started new branch | `db:create` |
| Switched branch | `db:switch` |
| Want clean data from dev | `db:clone -- dev` |
| Merged PR, branch deleted | `db:delete -- --branch old-feature` |
| Friday cleanup | `db:cleanup` |
| Check what databases exist | `db:list` |

## Files Modified

When using db-manager, these files change:

- `.env` files (configured paths) - DATABASE_URL updated
- `.db-manager-metadata.json` - Metadata tracked
- **Do NOT commit** these changes (they should be gitignored)
