# Auth Service

The auth service owns authentication and identity concerns for the Birthr platform. It is intended to issue and validate JWTs, manage user sign-in flows, and integrate with external identity providers such as GitHub.

At the moment, this service is still on the Nest starter scaffold. The current implementation exposes only `GET /`, which returns `Hello World!`, but the runtime dependencies and environment contract already indicate the role this service is expected to play.

## Responsibilities

- User authentication and session issuance
- JWT signing and verification
- OAuth provider integrations
- Auth-related database access

## Current Status

- Bootstrap status: starter NestJS application
- Default port: `3001`
- Current route: `GET /`
- Data dependencies: PostgreSQL

## Environment Variables

Create `apps/auth-service/.env` with the following values:

```env
NODE_ENV=development
PORT=3001
DATABASE_URL=postgresql://birthr:birthr_dev@localhost:5432/birthr
JWT_SECRET=birthr_super_secret_key_minimum_32_chars_here
JWT_EXPIRES_IN=7d
GITHUB_CLIENT_ID=placeholder
GITHUB_CLIENT_SECRET=placeholder
GITHUB_CALLBACK_URL=http://localhost:3000/api/v1/auth/github/callback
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
pnpm --filter auth-service start:dev
```

Build for production:

```bash
pnpm --filter auth-service build
pnpm --filter auth-service start:prod
```

## Scripts

- `pnpm --filter auth-service start`
- `pnpm --filter auth-service start:dev`
- `pnpm --filter auth-service start:debug`
- `pnpm --filter auth-service build`
- `pnpm --filter auth-service test`
- `pnpm --filter auth-service test:e2e`
- `pnpm --filter auth-service lint`

## Dependencies

- PostgreSQL for identity and credential persistence
- Gateway service as the public entrypoint for auth callbacks
- Frontend application for browser-based sign-in flows

## Notes

- `JWT_SECRET` must be replaced with a strong secret outside local development.
- The GitHub OAuth values are placeholders until provider integration is implemented.
- The documented role of this service is ahead of the code currently checked in.
