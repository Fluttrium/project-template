---
name: postgres
description: PostgreSQL database access, schema discovery, and query workflow
---

# PostgreSQL Skill

Use **psql** or **database MCP tools** to query the database, inspect schema, analyze plans, and check health.

## When to Use

- Answering questions about data (counts, filters, aggregates)
- Inspecting table structure, columns, indexes, foreign keys
- Checking query performance or suggesting indexes
- Validating migrations or writing SQL for reports
- Database health (vacuum, connections, cache)

## psql Usage

### Running Queries

```bash
# Basic query
psql "$DATABASE_URL" -c "SELECT * FROM users LIMIT 10;"

# Compact output (no headers, unaligned)
psql "$DATABASE_URL" -t -A -c "SELECT id, email FROM users WHERE status = 'active' LIMIT 50;"

# Table-like output
psql "$DATABASE_URL" -c "SELECT id, email, created_at FROM users ORDER BY created_at DESC LIMIT 20;"
```

### Flags

- `-t` — no headers
- `-A` — unaligned output (tab-separated)
- `-c "..."` — execute a single command

### Connection

Use `DATABASE_URL` environment variable. If unset, configure it in your `.env` file:

```bash
DATABASE_URL=postgresql://user:password@localhost:5432/your_database
```

## MCP Tools (if available)

| Tool | Use |
|------|-----|
| `list_schemas` | List schemas (default: `public`) |
| `list_objects` | Tables, views, sequences in a schema |
| `get_object_details` | Columns, constraints, indexes, FKs for a table |
| `execute_sql` | Run SELECT/INSERT/UPDATE/DELETE |
| `explain_query` | EXPLAIN plan, optional hypothetical indexes |
| `analyze_db_health` | Health check (index, vacuum, buffer, etc.) |
| `analyze_query_indexes` | Index recommendations for given queries |
| `get_top_queries` | Slowest queries (needs `pg_stat_statements`) |

## Discovery Workflow

1. **List tables:** `\dt` in psql or `list_objects("public")` via MCP
2. **Table structure:** `\d table_name` in psql or `get_object_details("public", "table_name")` via MCP
3. **Query data:** Write and execute SELECT queries
4. **Performance:** Use `EXPLAIN ANALYZE` for query plans
5. **Health:** Check index usage, vacuum status, buffer cache

## Common Queries

### Schema Discovery

```sql
-- List all tables
SELECT tablename FROM pg_tables WHERE schemaname = 'public' ORDER BY tablename;

-- Table structure
\d table_name

-- Foreign keys for a table
SELECT
  tc.constraint_name,
  tc.table_name,
  kcu.column_name,
  ccu.table_name AS foreign_table,
  ccu.column_name AS foreign_column
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu ON tc.constraint_name = kcu.constraint_name
JOIN information_schema.constraint_column_usage ccu ON tc.constraint_name = ccu.constraint_name
WHERE tc.constraint_type = 'FOREIGN KEY' AND tc.table_name = 'your_table';

-- Indexes on a table
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'your_table';
```

### Health Checks

```sql
-- Active connections
SELECT count(*) FROM pg_stat_activity;

-- Table sizes
SELECT relname, pg_size_pretty(pg_total_relation_size(relid))
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 20;

-- Unused indexes
SELECT indexrelname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0 AND indexrelname NOT LIKE '%_pkey'
ORDER BY pg_relation_size(indexrelid) DESC;
```

## Conventions

- Prefer **read-only** checks (SELECT, EXPLAIN) unless explicitly asked to change data
- Use **schema `public`** unless you have a reason to use another
- Table and column names in SQL must match the actual database names (usually snake_case)
- For migrations or schema changes, use your project's migration tool (Prisma, Knex, TypeORM, etc.)

## Docker Usage

If PostgreSQL runs in Docker:

```bash
# Connect to DB inside Docker
docker exec -it <container-name> psql -U postgres -d <database-name>

# Or from host with exposed port
psql postgresql://postgres:password@localhost:5432/<database-name>
```

## Related

- Branch-isolated databases: see `db-manager` skill
- Migration management: use your project's ORM migration tool
