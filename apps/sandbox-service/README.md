# Sandbox Service

The sandbox service is intended to run isolated execution workloads for Birthr. Based on its dependencies, it is positioned to coordinate E2B-powered execution environments, queue-backed jobs, PostgreSQL persistence, and object storage for generated artifacts.

The current code is still the Nest starter scaffold and only exposes `GET /`. The documentation below reflects the service boundary implied by its configuration and package dependencies.

## Responsibilities

- Isolated code or task execution
- Queue-backed sandbox job processing
- Persistence of run metadata and execution records
- Artifact upload to S3-compatible object storage

## Current Status

- Bootstrap status: starter NestJS application
- Default port: `3004`
- Current route: `GET /`
- Data dependencies: PostgreSQL and Redis
- External execution dependency: E2B
- Storage dependency: S3-compatible object storage

## Environment Variables

Create `apps/sandbox-service/.env` with the following values:

```env
NODE_ENV=development
PORT=3004
DATABASE_URL=postgresql://birthr:birthr_dev@localhost:5432/birthr
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=birthr_dev
R2_ACCOUNT_ID=placeholder
R2_ACCESS_KEY_ID=placeholder
R2_SECRET_ACCESS_KEY=placeholder
R2_BUCKET_NAME=birthr-dev
E2B_API_KEY=placeholder
SANDBOX_TIMEOUT_MS=600000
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
pnpm --filter sandbox-service start:dev
```

Build for production:

```bash
pnpm --filter sandbox-service build
pnpm --filter sandbox-service start:prod
```

## Scripts

- `pnpm --filter sandbox-service start`
- `pnpm --filter sandbox-service start:dev`
- `pnpm --filter sandbox-service start:debug`
- `pnpm --filter sandbox-service build`
- `pnpm --filter sandbox-service test`
- `pnpm --filter sandbox-service test:e2e`
- `pnpm --filter sandbox-service lint`

## Dependencies

- E2B for remote sandbox execution
- PostgreSQL for execution metadata
- Redis for background job orchestration
- Cloudflare R2 or another S3-compatible store for artifacts
- Gateway or AI workflows as likely upstream callers

## Notes

- `E2B_API_KEY` and `R2_*` values are placeholders and should be replaced before enabling real execution flows.
- `SANDBOX_TIMEOUT_MS` sets the expected upper bound for sandbox job duration in local development.
