# PetMarkt (React + Fastify)

A rewrite of PetMarkt for practicing: Next.js (App Router) frontend, Fastify REST API, Prisma + PostgreSQL.

## Layout

- `apps/web`: Next.js storefront
- `apps/api`: Fastify REST API (`/api/v1`)
- `packages/shared`: Zod schemas and types shared by both

## Setup

```sh
corepack enable            # puts `pnpm` on your PATH (version pinned in package.json)
pnpm install
docker compose up -d       # Postgres 16 on :5432
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env.local
```
