# Project Service

The project service is intended to own Birthr project data, file metadata, and asset workflows. Its dependency set suggests it will manage persistence in PostgreSQL, queue-backed background processing, and object storage integration through an S3-compatible API.

The current implementation is still the Nest starter scaffold and only exposes `GET /`, but the configuration already defines the service contract for local development.

## Responsibilities

- Project and workspace lifecycle management
- File and asset metadata persistence
- Background job dispatch through Redis-backed queues
- Object storage interactions for uploads and retrieval

## Current Status

- Bootstrap status: starter NestJS application
- Default port: `3002`
- Current route: `GET /`
- Data dependencies: PostgreSQL and Redis
- Storage dependency: S3-compatible object storage

## Environment Variables

Create `apps/project-service/.env` with the following values:

```env
NODE_ENV=development
PORT=3002
DATABASE_URL=postgresql://birthr:birthr_dev@localhost:5432/birthr
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=birthr_dev
R2_ACCOUNT_ID=placeholder
R2_ACCESS_KEY_ID=placeholder
R2_SECRET_ACCESS_KEY=placeholder
R2_BUCKET_NAME=birthr-dev
```

## Local Development

Install workspace dependencies from the repository root:

```bash
pnpm install
```

Start local infrastructure:

```bash
docker compose up -d postgres redis adminer
```

Run the service:

```bash
pnpm --filter project-service start:dev
```

Build for production:

```bash
pnpm --filter project-service build
pnpm --filter project-service start:prod
```

## Scripts

- `pnpm --filter project-service start`
- `pnpm --filter project-service start:dev`
- `pnpm --filter project-service start:debug`
- `pnpm --filter project-service build`
- `pnpm --filter project-service test`
- `pnpm --filter project-service test:e2e`
- `pnpm --filter project-service lint`

## Dependencies

- PostgreSQL for project and asset metadata
- Redis for job queues
- Cloudflare R2 or another S3-compatible object store
- Gateway service as the primary upstream caller

## Notes

- The `R2_*` values are placeholders and should be replaced before storage features are enabled.
- Queue and storage packages are already present, so background asset processing is a likely next implementation step.
