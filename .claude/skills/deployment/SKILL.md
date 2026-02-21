---
name: deployment
description: Deployment guide for Docker images to staging and production environments
disable-model-invocation: true
---

# Deployment Guide

How to deploy Docker images to staging and production environments.

## Overview

The deployment process uses:
- **Docker** for containerization
- **GitHub Actions** for automated image building and pushing
- **Watchtower** (optional) for automated image updates on target servers
- **Docker Compose** for service orchestration

## Environments

Configure your environments:
- **Staging**: for testing before production
- **Production**: live environment

## Image Registry

Configure your Docker registry:
```
# Examples:
# - Docker Hub: docker.io/your-org
# - GitHub Container Registry: ghcr.io/your-org
# - Self-hosted: registry.your-domain.com
```

## CI/CD Workflow

### Automated Builds

GitHub Actions automatically build and push images when code is pushed to specific branches:

```yaml
# Example branch → image mapping:
# staging/api      → your-api:staging
# staging/frontend → your-frontend:staging
# main             → your-api:latest, your-frontend:latest
```

Configure branch triggers in `.github/workflows/` to match your branching strategy.

## Deployment Methods

### Method 1: Automated via Watchtower

Watchtower monitors Docker registries and automatically deploys updated images.

Configure watchtower at `/apps/watchtower/config.json`:

```json
{
  "registry.example.com/your-app:staging": "cd /apps/staging && docker compose stop app && docker container prune -f && docker compose up -d app"
}
```

### Method 2: Manual Deployment

1. **Pull the latest image**:
```bash
docker pull <registry>/<image>:<tag>
```

2. **Stop the running container**:
```bash
cd /apps/<environment>
docker compose stop <service-name>
```

3. **Clean up stopped containers**:
```bash
docker container prune -f
```

4. **Start the new container**:
```bash
docker compose up -d <service-name>
```

5. **Verify deployment**:
```bash
docker compose ps
docker compose logs <service-name>
```

## Environment Variables

### Setting Environment Variables

For deployments, add variables to the Docker Compose files on target servers:
- Staging: `/apps/staging/docker-compose.yml`
- Production: `/apps/production/docker-compose.yml`

For local development, set variables in your `.env` file.

### Common Variables to Configure

```bash
# Database
DATABASE_URL=postgresql://user:pass@host:5432/dbname

# App
NODE_ENV=production
PORT=3000

# Object Storage (if needed)
BUCKET_ACCESS_KEY=<your-access-key>
BUCKET_SECRET_KEY=<your-secret-key>
BUCKET_URL=<your-s3-endpoint>
BUCKET_REGION=<region>
BUCKET_NAME=<bucket-name>

# Auth (if needed)
JWT_SECRET=<your-secret>
```

## Dockerfile Locations

Organize Dockerfiles in a consistent location:
```
docker/
├── api.Dockerfile
├── frontend.Dockerfile
└── worker.Dockerfile
```

Or use root-level `Dockerfile` for simple projects.

## Troubleshooting

### Image Pull Failures

```bash
docker login <registry>
docker pull <registry>/<image>:<tag>
```

### Container Not Starting

```bash
docker compose logs <service-name>
docker compose config
docker compose ps
```

### Watchtower Not Updating

```bash
docker logs watchtower
cat /apps/watchtower/config.json
```

### Health Checks

```bash
# Check if service is responding
curl -f http://localhost:<port>/health

# Check container resource usage
docker stats <container-name>
```
