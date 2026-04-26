# AI Learn

## Overview

AI-powered learning app for Indian students (Class 10/11/12 + Anna University B.E./B.Tech).
Flow: Login → Education Level → Board → Subject → Unit → Lesson → Animated 3-min slide explainer (1.5x autoplay) → Quiz (locked until video done) → Result + AI practice.

## Stack

- **Monorepo**: pnpm workspaces, TypeScript 5.9, Node.js 24
- **Frontend** (`artifacts/ai-learn`): React + Vite, Tailwind, shadcn/ui, wouter, TanStack Query, framer-motion
- **API** (`artifacts/api-server`): Express 5, Drizzle ORM, PostgreSQL, express-session (PG store), bcryptjs
- **AI**: OpenAI via `@workspace/integrations-openai-ai-server` (model: gpt-5.4) for AI question generator
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (`pnpm --filter @workspace/api-spec run codegen`)

## Auth

- Username/password with **bcrypt** hashing (cost 10) — no Clerk, no Replit auth
- Session cookies via `express-session` + `connect-pg-simple`, secured by `SESSION_SECRET`
- Roles: `user`, `admin` stored in DB
- Bootstrap admin: set `ADMIN_BOOTSTRAP_PASSWORD` env, run `pnpm --filter @workspace/api-server run seed` → creates admin user `admin`

## Key Commands

- `pnpm run typecheck` — full typecheck
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API client + Zod from OpenAPI
- `pnpm --filter @workspace/db run push` — push DB schema (dev)
- `pnpm --filter @workspace/api-server run seed` — seed catalog + papers + admin
- `pnpm --filter @workspace/api-server run dev` — run API
- `pnpm --filter @workspace/ai-learn run dev` — run web

## Catalog content (seeded)

- Levels: Class 10, 11, 12, College
- Boards (10/11/12): Tamil Nadu State Board, CBSE
- College: Anna University Reg 2021/2025 — CSE, IT, ECE, EEE, Mech, Civil, AI&DS, CyberSec
- Each lesson has 5 slides (intro/concept/formula/example/summary), 3-min auto-play at 1.5x
- Quizzes: MCQ + coding; locked until video marked complete
- Previous Year Papers: sections 2-mark / 5-mark / long

## Required Env

- `DATABASE_URL` — Postgres connection string (provided by Replit)
- `SESSION_SECRET` — session signing secret (already set)
- `ADMIN_BOOTSTRAP_PASSWORD` — for `seed` script to create initial admin
- `AI_INTEGRATIONS_OPENAI_BASE_URL` / `AI_INTEGRATIONS_OPENAI_API_KEY` — OpenAI proxy

## Routes (API)

- `POST /api/auth/{register,login,logout}`, `GET /api/auth/me`
- `GET /api/catalog/{levels,boards,groups,subjects,subjects/:id,units/:id,lessons/:id}`
- `GET /api/progress`, `POST /api/progress/video-complete`
- `GET /api/quiz/:lessonId`, `POST /api/quiz/:lessonId/submit`, `GET /api/quiz/results`
- `POST /api/ai/generate-question`
- `GET /api/papers`, `GET /api/papers/:paperId`
- `GET /api/admin/{stats,users}` — admin only
