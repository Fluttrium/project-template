---
name: general
description: General project rules that apply across the entire codebase
---

# General Project Rules

Essential rules that apply across the entire codebase.

## Package Manager

> **Configure this section for your project.** Choose one package manager and stick to it.

- **Default:** `npm` (or `yarn` / `pnpm` / `bun` — pick one, never mix)
- Install dependencies: `npm install`
- Run development: `npm run dev`
- Run tests: `npm test`

## Common Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Run tests
npm test

# Run linter
npm run lint

# Run type checking
npm run typecheck

# Seed database (if applicable)
npm run db:seed
```

## Development Environment

- Configure your dev server setup (single service, monorepo with turborepo, etc.)
- Document how services are started (auto-running, manual start, docker compose)
- Keep this section updated as the project evolves

## Monorepo Commands (if applicable)

```bash
# Example for turborepo
turbo dev                    # Run all services
turbo build                  # Build all packages
turbo test                   # Run all tests

# Example for workspaces
npm -w @your/package run dev   # Run specific workspace
npm -w @your/package run test  # Test specific workspace
```

## Rules

- Always use the same package manager across the team
- Never commit `node_modules/`
- Keep dependencies up to date (run audits regularly)
- Follow the project's coding style and linting rules
