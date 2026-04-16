# CMS Platform

A full-featured headless CMS built as a monorepo with a Next.js REST API backend and Astro SSR frontend. Supports content versioning, editorial workflows, nested comments, media management, real-time events, and role-based access control.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Astro 5 (SSR + Islands), React 18, Tailwind CSS |
| Backend | Next.js 14 (App Router, REST API) |
| Database | PostgreSQL 16 via Prisma 6 ORM |
| Cache / Rate Limiting | Redis 7 (in-memory fallback) |
| Auth | JWT (access + refresh token rotation), bcrypt |
| Validation | Zod |
| Testing | Vitest (unit), Playwright (E2E) |
| Monorepo | Turbo + npm workspaces |

## Project Structure

```
cms-platform/
├── apps/
│   ├── api/          # Next.js REST API — port 3001
│   └── web/          # Astro SSR frontend — port 4321
├── packages/
│   ├── shared/       # Shared TypeScript types and permission constants
│   └── ui/           # Reusable React component library
├── e2e/              # Playwright end-to-end tests
├── docs/             # Architecture, API reference, deployment guides
└── docker-compose.yml
```

## Prerequisites

- Node.js 20+
- npm 10+
- Docker & Docker Compose

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

```bash
# apps/api/.env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/cms_platform"
JWT_SECRET="your-super-secret-jwt-key-change-in-production"
JWT_REFRESH_SECRET="your-refresh-secret-key-change-in-production"
FRONTEND_URL="http://localhost:4321"
REDIS_URL="redis://localhost:6379"

# apps/web/.env
API_URL=http://localhost:3001
PUBLIC_API_URL=http://localhost:3001
```

Copy from the provided `.env.example` files in each app directory.

### 3. Start infrastructure

```bash
npm run docker:up        # starts PostgreSQL and Redis
```

### 4. Set up the database

```bash
npm run db:generate      # generate Prisma client
npm run db:migrate       # run migrations
npm run db:seed          # seed demo data
```

### 5. Start development servers

```bash
npm run dev              # API on :3001, Web on :4321
```

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start all apps in development mode |
| `npm run build` | Build all apps and packages |
| `npm test` | Run unit tests (Vitest) |
| `npm run test:e2e` | Run E2E tests (Playwright) |
| `npm run lint` | Lint all workspaces |
| `npm run docker:up` | Start full stack via Docker Compose |
| `npm run docker:down` | Tear down Docker services |

## API Overview

Base URL: `http://localhost:3001/api`

| Method | Path | Description |
|---|---|---|
| POST | `/auth/login` | Authenticate and receive tokens |
| POST | `/auth/register` | Create a new user account |
| POST | `/auth/refresh` | Rotate refresh token |
| GET | `/content` | List content with pagination and filters |
| POST | `/content` | Create article or page |
| GET | `/content/:id` | Get single content item with versions |
| PUT | `/content/:id` | Update content (auto-creates version) |
| DELETE | `/content/:id` | Delete content |
| POST | `/content/:id/publish` | Publish content |
| GET | `/content/:id/versions` | List version history |
| GET | `/search` | Full-text search |
| GET | `/comments` | List comments for an article |
| POST | `/comments` | Create comment or reply |
| POST | `/comments/:id/reactions` | Toggle emoji reaction |
| POST | `/media/upload` | Upload file (max 50 MB) |
| GET | `/events` | Server-Sent Events stream |
| GET | `/health` | Health check |

All protected endpoints require `Authorization: Bearer <access_token>`.

See [docs/API.md](docs/API.md) for full request/response schemas and error codes.

## Roles and Permissions

| Role | Permissions |
|---|---|
| `admin` | All (`*`) |
| `editor` | `content:*`, `media:*`, `comments:moderate` |
| `author` | `content:create`, `content:edit:own`, `media:upload` |
| `viewer` | `content:read`, `comments:create` |

