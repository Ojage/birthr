# Gateway Service

The gateway service is the public-facing API entrypoint for Birthr. It is intended to handle request routing, cross-service orchestration, rate limiting, token-aware request forwarding, and real-time communication for frontend clients.

The current code is still the Nest starter scaffold and only exposes `GET /`. Even so, the environment configuration already defines this service as the edge layer in front of the internal services.

## Responsibilities

- Public API entrypoint for web clients
- Routing to internal services
- Authentication-aware request handling
- Rate limiting and transport concerns
- WebSocket or real-time event delivery

## Current Status

- Bootstrap status: starter NestJS application
- Default port: `3000`
- Current route: `GET /`
- Connectivity targets: auth, project, AI, and sandbox services
- Infrastructure dependency: Redis

## Environment Variables

Create `apps/gateway/.env` with the following values:

```env
NODE_ENV=development
PORT=3000
JWT_SECRET=birthr_super_secret_key_minimum_32_chars_here
JWT_EXPIRES_IN=7d
FRONTEND_URL=http://localhost:5173
AUTH_SERVICE_URL=http://localhost:3001
PROJECT_SERVICE_URL=http://localhost:3002
AI_SERVICE_URL=http://localhost:3003
SANDBOX_SERVICE_URL=http://localhost:3004
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=birthr_dev
```

## Local Development

Install workspace dependencies from the repository root:

```bash
pnpm install
```

Start required local services:

```bash
docker compose up -d redis
```

Run the gateway:

```bash
pnpm --filter gateway start:dev
```

Build for production:

```bash
pnpm --filter gateway build
pnpm --filter gateway start:prod
```

## Scripts

- `pnpm --filter gateway start`
- `pnpm --filter gateway start:dev`
- `pnpm --filter gateway start:debug`
- `pnpm --filter gateway build`
- `pnpm --filter gateway test`
- `pnpm --filter gateway test:e2e`
- `pnpm --filter gateway lint`

## Dependencies

- Redis for shared state, caching, or throttling support
- Auth service for identity operations
- Project service for project and asset operations
- AI service for model-backed workflows
- Sandbox service for isolated execution tasks

## Notes

- The gateway is the most likely place for API versioning, request validation, and service aggregation to land next.
- The service URLs are configured now, but forwarding logic has not yet been implemented in the source tree.
