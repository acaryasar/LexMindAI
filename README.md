# LexMind AI (iyiAvukat)

**AI-powered practice management platform for law firms, independent lawyers and corporate legal departments.**

LexMind AI (product name: *iyiAvukat*) brings case management, client management, documents, hearings, calendar, finance and an AI workspace together in one SaaS platform. The AI layer helps lawyers draft petitions, search precedents, summarise documents and plan their day.

> Portfolio project by [Yaşar Acar](https://www.linkedin.com/in/acaryasar) — see more of my work at [acaryasar.com](https://acaryasar.com).

## Highlights

- **Monorepo** with Turborepo: Next.js frontend, NestJS backend and a shared UI package
- **Modular NestJS backend**: auth, clients, cases, hearings, documents, tasks, calendar, finance, e-mail, notifications, reports, health
- **AI orchestration layer**: orchestrator, agents, tools, skills, prompt library, context builder, memory, caching, telemetry and background jobs (BullMQ)
- **AI features**: petition drafting, precedent search, document parsing, retrieval-augmented generation (RAG), recommendation engine and a daily AI planner
- **Security**: JWT with refresh tokens, role-based access control, login history; security policy, checklist and incident-response documents in [`docs/`](docs)

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS, shadcn/ui, React Hook Form, Zod, TanStack Query, Zustand, Recharts |
| Backend | NestJS 10, TypeScript, Prisma ORM, BullMQ, Redis, Swagger |
| Database | Turso (libSQL) |
| AI | OpenAI Responses API, embeddings, RAG |
| Infrastructure | Docker Compose (Redis, MinIO, backend, frontend), Turborepo |

## Project structure

```
apps/
├── frontend/   # Next.js app: dashboard, cases, clients, hearings, documents,
│               # petitions, precedent search, AI workspace, calendar, finance, reports
└── backend/    # NestJS API (src/modules/*)
packages/
└── ui/         # Shared UI components
docs/           # Security and deployment documentation
```

## Getting started

**Prerequisites:** Node.js 18+, npm 9+, Docker

```bash
npm install

# environment files
cp apps/backend/.env.example apps/backend/.env.development
cp apps/backend/.env.example apps/backend/.env   # used by the Prisma CLI
cp apps/frontend/.env.example apps/frontend/.env.development

# infrastructure (Redis + MinIO)
docker-compose up -d redis minio

# database
cd apps/backend
npm run prisma:generate
npm run prisma:migrate
cd ../..

# frontend + backend together
npm run dev
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:3001 |
| API docs (Swagger) | http://localhost:3001/api/docs |
| MinIO | http://localhost:9000 |

The database is hosted on Turso (libSQL), so there is no local database port. Required backend variables include `DATABASE_URL`, `TURSO_AUTH_TOKEN`, `JWT_SECRET`, `JWT_REFRESH_SECRET` and `OPENAI_API_KEY` — see [docs/ENVIRONMENT_VARIABLES.md](docs/ENVIRONMENT_VARIABLES.md).

## Status

Version 1.0 in development. Current progress is tracked in [PROJECT_STATUS.md](PROJECT_STATUS.md).

## License

Proprietary — source shared for portfolio purposes. All rights reserved.
