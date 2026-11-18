# Technology Stack

Versions are from `package.json`, `apps/api/package.json`, `README.md`, `.mise.toml`, and `docker-compose.yml` only.

| Layer | Technology | Purpose | Status |
|---|---|---|---|
| Prototype UI | React 19, React DOM 19 | Interactive journey demo | Implemented |
| Prototype build | Vite 8.0.5, TypeScript 5.7, `@vitejs/plugin-react` | Dev server (default port 8443) and build | Implemented |
| Styling | Tailwind CSS 4 via `@tailwindcss/vite` | Global CSS; prototype also uses inline style tokens | Implemented |
| Format | oxfmt | JS/TS formatting | Implemented |
| Toolchain pin | Node 22, pnpm 10.34.3 (`.mise.toml`) | Runtime / package manager | Implemented |
| Backend runtime | Node.js 22 LTS, TypeScript | API | Implemented |
| Backend framework | NestJS 11 (`@nestjs/common` ^11.1.0) | Modular API | Implemented |
| HTTP docs | `@nestjs/swagger` ^11.2.0 | `/api/docs` | Implemented |
| Validation | class-validator, class-transformer, Zod (`env.schema.ts`) | DTO + env | Implemented |
| ORM | Prisma 6 | Schema and migrations | Implemented |
| Database | PostgreSQL 16 Alpine (`postgres:16-alpine`) | Relational store | Implemented (local Compose) |
| Cache / queue | Redis 7 Alpine, BullMQ 5, `@nestjs/bullmq` | Jobs | Implemented (ping) |
| Object storage | MinIO `RELEASE.2025-04-22T22-12-26Z`, AWS S3 SDK 3 | Evidence binaries | Implemented (smoke) |
| Logging | nestjs-pino, pino-http | Structured logs | Implemented |
| Containers | Docker Compose V2; target Docker Engine 27.x (24+ OK) | Local orchestration | Implemented |
| API image | `apps/api/Dockerfile` | Optional `compose:up:all` | Present |
| Mobile production | React Native with Expo | Native mic, notifications, SecureStore | **Planned** |
| ASR/TTS | Bland AI voice widget (AAVY voice) + Gemini TTS; Bhashini planned for live vernacular ASR | Voice | **Implemented (widget); live ASR Planned** |
| LLM | OpenAI-compatible classifier (strict JSON Schema + Zod validation); Groq/Gemini configured | Classification / reports | **Implemented (classification); full pipeline Planned** |
| Auth | Supabase Auth (phone OTP + JWT access/refresh tokens) | Phone login | **Implemented** |
| SMS OTP provider | `ConsoleSmsProvider` in development; MSG91 / Twilio Verify candidates | Production adapter | **Planned** |
| Orchestration at scale | Kubernetes | Explicitly deferred | Not used |
| Hardware / IoT | — | Not part of this project | N/A |

---

## Design tokens (prototype)

From the design spec and `src/App.tsx` `C` object:

| Token | Hex |
|---|---|
| teal-900 | `#0B2E2E` |
| teal-700 | `#0F4C4C` |
| teal-600 | `#146B66` |
| teal-500 | `#1D8577` |
| mint-300 | `#7FD1C0` |
| mint-100 | `#E3F3EF` |
| bg-canvas | `#F4F5F3` |

Fonts referenced: Noto Sans / Noto Sans Devanagari; Poppins for some titles.

---

## Version control

GitHub: [gaurav137r/Cyber_Sathi](https://github.com/gaurav137r/Cyber_Sathi). Branching: trunk-based `main` with short-lived `feat/` / `fix/` branches; Conventional Commits (`README.md`).
