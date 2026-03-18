# Birthr

Birthr is a TypeScript monorepo for a service-oriented platform built with NestJS, Prisma, PostgreSQL, Redis, and PNPM workspaces. The repository is organized around separate backend services with shared internal libraries for configuration, logging, queue abstractions, error handling, and common types.

The codebase is still in an early implementation stage. Most services currently expose the default NestJS starter route, but the workspace structure, dependencies, environment files, and database schema already define the intended platform architecture.

## Repository Structure

```text
.
|-- apps/
|   |-- gateway/
|   |-- auth-service/
|   |-- project-service/
|   |-- ai-service/
|   `-- sandbox-service/
|-- libs/
|   |-- config/
|   |-- errors/
|   |-- logger/
|   |-- queue/
|   `-- types/
|-- prisma/
|   `-- schema.prisma
|-- docker-compose.yml
|-- package.json
`-- pnpm-workspace.yaml
```

## Services

### Gateway

Public API entrypoint intended to sit in front of the internal services.

- Default port: `3000`
- README: [apps/gateway/README.md](/home/salathiel/House Projects/birthr/apps/gateway/README.md)

### Auth Service

Authentication and identity service for JWT issuance, user auth flows, and OAuth integrations.

- Default port: `3001`
- README: [apps/auth-service/README.md](/home/salathiel/House Projects/birthr/apps/auth-service/README.md)

### Project Service

Project, workspace, asset, and storage-oriented service backed by PostgreSQL, Redis, and S3-compatible storage.

- Default port: `3002`
- README: [apps/project-service/README.md](/home/salathiel/House Projects/birthr/apps/project-service/README.md)

### AI Service

Model-backed workflow service intended for AI orchestration and asynchronous job execution.

- Default port: `3003`
- README: [apps/ai-service/README.md](/home/salathiel/House Projects/birthr/apps/ai-service/README.md)

### Sandbox Service

Isolated execution service intended to run sandboxed workloads and manage generated artifacts.

- Default port: `3004`
- README: [apps/sandbox-service/README.md](/home/salathiel/House Projects/birthr/apps/sandbox-service/README.md)

## Shared Libraries

The `libs/` workspace contains internal packages shared across services:

- `@birthr/config`
- `@birthr/errors`
- `@birthr/logger`
- `@birthr/queue`
- `@birthr/types`

These packages are wired as workspace dependencies and are meant to hold cross-cutting concerns instead of duplicating them in each service.

## Data Model

The Prisma schema in [prisma/schema.prisma](/home/salathiel/House Projects/birthr/prisma/schema.prisma) defines the core domain models:

- `User`
- `Project`
- `DetectedModule`
- `Extraction`
- `ExtractionStep`
- `AiSession`

At a high level, the schema suggests a workflow where users create projects, the platform detects modules, runs extractions, stores artifacts, and maintains AI conversation or planning state tied to a project.

## Prerequisites

- Node.js `>= 18`
- PNPM `>= 9`
- Docker and Docker Compose

## Getting Started

Install dependencies from the repository root:

```bash
pnpm install
```

Start local infrastructure:

```bash
docker compose up -d postgres redis adminer
```

Run all workspace development tasks:

```bash
pnpm dev
```

Build all packages:

```bash
pnpm build
```

Run all tests:

```bash
pnpm test
```

## Local Infrastructure

The local stack defined in [docker-compose.yml](/home/salathiel/House Projects/birthr/docker-compose.yml) provides:

- PostgreSQL `16` on `localhost:5432`
- Redis `7` on `localhost:6379`
- Adminer on `localhost:8080`

Default development credentials in `docker-compose.yml`:

- PostgreSQL user: `birthr`
- PostgreSQL password: `birthr_dev`
- PostgreSQL database: `birthr`
- Redis password: `birthr_dev`

## Environment Configuration

Each service owns its own `.env` file under `apps/<service>/.env`. These files currently contain local development defaults and placeholders for external providers such as:

- GitHub OAuth
- Anthropic
- Cloudflare R2 or another S3-compatible provider
- E2B

Before deploying beyond local development, replace placeholder values and move secrets to a proper secret-management workflow.

## Current State

- The repository architecture is ahead of the implemented business logic.
- Each service currently boots independently with a simple NestJS starter endpoint.
- The READMEs in each service describe the intended role and current setup contract for that service.

## Workspace Commands

- `pnpm dev` runs workspace development tasks through Turbo
- `pnpm build` builds the workspace
- `pnpm test` runs workspace tests
- `pnpm --filter <package-name> start:dev` runs a single service in watch mode

Examples:

```bash
pnpm --filter gateway start:dev
pnpm --filter auth-service start:dev
pnpm --filter project-service start:dev
```

## Notes

- The repository uses PNPM workspaces via [pnpm-workspace.yaml](/home/salathiel/House Projects/birthr/pnpm-workspace.yaml).
- Root scripts reference Turbo via the root [package.json](/home/salathiel/House Projects/birthr/package.json).
- If you add business logic to a service, update the corresponding service README so the documentation stays aligned with the actual implementation.
