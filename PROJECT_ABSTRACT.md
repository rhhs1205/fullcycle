# Gestor de Tarefas — Project Abstract

## Overview

**Gestor de Tarefas** is a full-stack study project designed to teach modern web development using Angular, NestJS, and PostgreSQL. The project serves as both a functional task management application and an educational platform with 5 intentional bugs for learners to fix using Spec-Driven Development (SDD) with Claude Code.

## Architecture

### Three-Layer Stack

| Layer | Technology | Location | Port |
|-------|------------|----------|------|
| Frontend | Angular 20 + Angular Material | `frontend/` | 4200 |
| API | NestJS 11 + TypeORM | `api/` | 3000 |
| Database | PostgreSQL 16 (Docker) | `docker-compose.yml` | 5433 |

### Communication Flow

```
Browser → Frontend (Angular) → HTTP/JSON → API (NestJS) → SQL → PostgreSQL (Docker)
localhost:4200                    localhost:3000              localhost:5433
```

The frontend never communicates directly with the database—database credentials and business rules remain in the API layer.

## Project Structure

```
fullcycle/
├── docker-compose.yml          # PostgreSQL container
├── package.json                # Root scripts (setup, dev, test)
├── scripts/                    # Creates api/.env from .env.example
├── trilha-estudos-fullstack.html  # 67-page study guide (HTML)
├── trilha-estudos-fullstack.pdf   # PDF version of guide
├── tasks/index.html            # 5 intentional bugs to fix
├── tasks/tasks.pdf             # PDF version of tasks
├── .claude/skills/sdd/         # Spec-Driven Development skill
├── specs/                      # Generated specs (created by /sdd)
│
├── api/                        # NestJS server
│   ├── src/
│   │   ├── main.ts             # Bootstrap + Swagger
│   │   ├── app.module.ts       # Root module
│   │   ├── config/             # Env validation
│   │   ├── database/           # TypeORM connection
│   │   ├── common/             # Shared utilities
│   │   ├── categorias/         # Categories module
│   │   ├── tarefas/            # Tasks module
│   │   ├── dashboard/          # Dashboard metrics module
│   │   └── health/             # Health checks
│   └── test/                   # E2E tests
│
└── frontend/                   # Angular application
    └── src/app/
        ├── core/               # Global: navbar, sidebar, interceptors, theme
        ├── shared/             # Reusable components
        └── features/           # Feature modules
            ├── dashboard/
            ├── tarefas/
            └── categorias/
```

## API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/tarefas` | List tasks (filters: categoriaId, concluida, prioridade, busca) |
| GET | `/tarefas/:id` | Get single task |
| POST | `/tarefas` | Create task |
| PATCH | `/tarefas/:id` | Update task |
| DELETE | `/tarefas/:id` | Delete task |
| GET | `/categorias` | List categories with task counts |
| GET | `/categorias/:id` | Get single category |
| POST | `/categorias` | Create category |
| PATCH | `/categorias/:id` | Update category |
| DELETE | `/categorias/:id` | Delete category (tasks become uncategorized) |
| GET | `/dashboard/resumo` | Dashboard metrics |
| GET | `/health` | API + database health check |

Swagger documentation available at `http://localhost:3000/docs`.

## Features

- **Dashboard**: Totals, overall progress, pending by priority, progress by category, upcoming important tasks
- **Tasks**: CRUD, search by text, filter by category/status/priority (URL-shareable filters)
- **Categories**: CRUD with color coding, "View tasks" deep-links to filtered list
- **Navbar**: API/database status indicators, light/dark theme, loading bar for API calls

## Educational Purpose

The project includes **5 intentional bugs** for hands-on learning with Spec-Driven Development:

| Task | Bug | Layer | Difficulty |
|------|-----|-------|------------|
| 1 | Deleted task remains in list until refresh | Frontend | Easy |
| 2 | "Created at" shows wrong time (UTC vs local) | Frontend | Easy |
| 3 | Editing completed task resets to pending | Frontend | Medium |
| 4 | Long category name (61-80 chars) crashes API | Frontend + API | Medium |
| 5 | "Pending by priority" counts completed tasks | API | Medium |

Each task requires:
1. Reproducing the bug
2. Writing a failing test first (TDD)
3. Creating a spec, plan, and task breakdown via `/sdd`
4. Implementing the fix
5. Verifying all tests pass

## Quick Start

```bash
# First time only
npm run setup

# Start everything (database + API + frontend)
npm run dev

# Access:
# Frontend: http://localhost:4200
# API Swagger: http://localhost:3000/docs
# Health check: http://localhost:3000/health
```

## Testing

| Scope | Tool | Command | Database Required |
|-------|------|---------|-------------------|
| API Unit | Jest | `npm test --prefix api` | No |
| API E2E | Jest + Supertest | `npm run test:e2e` | Yes |
| Frontend | Karma + Jasmine | `npm test --prefix frontend` | No (Chrome) |

## Configuration (`api/.env`)

| Variable | Purpose | Default |
|----------|---------|---------|
| `API_PORT` | API port | `3000` |
| `DATABASE_URL` | PostgreSQL connection | `postgresql://app:app@localhost:5433/tarefas` |
| `DB_SYNCHRONIZE` | Auto-create tables from entities | `true` (dev only) |
| `CORS_ORIGIN` | Allowed frontend origin | `http://localhost:4200` |

## Learning Resources

- **Study Guide**: `trilha-estudos-fullstack.html` (4-day curriculum, 67 pages)
- **Tasks**: `tasks/index.html` (bug descriptions + hints)
- **SDD Skill**: `.claude/skills/sdd/` — run `/sdd task N` in Claude Code

## Next Steps (Suggested Enhancements)

- Replace `DB_SYNCHRONIZE` with TypeORM migrations
- Server-side pagination and sorting
- User authentication and per-user task lists
- Dockerfiles for API and frontend for full `docker compose up` deployment

---

*Project created as part of the "Do terminal ao sistema completo com Claude Code" study guide.*