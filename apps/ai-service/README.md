# AI Service

The AI service is intended to host model-backed workflows for Birthr. Its dependency set indicates support for Anthropic models, PostgreSQL-backed persistence, and Redis/BullMQ job processing for asynchronous AI tasks.

The source currently remains on the Nest starter scaffold and only exposes `GET /`. This README documents the intended service boundary and the configuration required to run it locally.

## Responsibilities

- Prompt execution and model orchestration
- Asynchronous AI job handling
- Persistence of AI task metadata or generated results
- Internal APIs consumed by the gateway or project workflows

## Current Status

- Bootstrap status: starter NestJS application
- Default port: `3003`
- Current route: `GET /`
- Data dependencies: PostgreSQL and Redis
- Model provider configured: Anthropic

## Environment Variables

Create `apps/ai-service/.env` with the following values:

```env
NODE_ENV=development
PORT=3003
DATABASE_URL=postgresql://birthr:birthr_dev@localhost:5432/birthr
ANTHROPIC_API_KEY=sk-ant-placeholder
CLAUDE_MODEL=claude-sonnet-4-20250514
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=birthr_dev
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
pnpm --filter ai-service start:dev
```

Build for production:

```bash
pnpm --filter ai-service build
pnpm --filter ai-service start:prod
```

## Scripts

- `pnpm --filter ai-service start`
- `pnpm --filter ai-service start:dev`
- `pnpm --filter ai-service start:debug`
- `pnpm --filter ai-service build`
- `pnpm --filter ai-service test`
- `pnpm --filter ai-service test:e2e`
- `pnpm --filter ai-service lint`

## Dependencies

- Anthropic API access for model execution
- PostgreSQL for durable metadata
- Redis for queue-backed workloads
- Gateway and project service workflows as likely upstream consumers

## Notes

- `ANTHROPIC_API_KEY` is a placeholder in the checked-in `.env` and must be replaced with a valid secret for real requests.
- `CLAUDE_MODEL` is configurable; keep it aligned with the model support you intend to use in production.
