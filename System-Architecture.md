# System Architecture

Components below exist in code or are explicitly planned in the project roadmap. `TODO: Add a final architecture diagram` when the client and service boundaries are integrated.

---

## What is running today

```text
Browser (Vite prototype, src/App.tsx)
        — no HTTP calls to the API in the current prototype —

NestJS API (apps/api)          localhost:3000
        ↓
Controller → Service → Prisma
        ↓
PostgreSQL 16                  cases, users, evidence metadata, reports, audit
Redis 7                        cache + BullMQ (ping job)
MinIO                          evidence bucket cybersathi-evidence (smoke uploads)
Supabase Auth                  phone OTP + JWT access/refresh tokens
```

The prototype and the API are in one pnpm workspace but are **not yet integrated** (the browser prototype uses simulated/demo data).

---

## Implemented request lifecycle (cases)

```text
Client
  → POST/PATCH/GET /cases  (ValidationPipe whitelist)
  → CasesController
  → CasesService
       • actor = authenticated user (Supabase JWT subject); STUB_USER_ID only as local dev fallback
       • Prisma transaction
       • AuditLogEntry on create / update / transition
  → CaseStateMachine.assertTransition for POST /cases/:id/transition
  → PostgreSQL
```

Logging: `nestjs-pino` structured logs with `x-request-id` correlation (wired at bootstrap).

API modules: `AuthModule`, `CaseModule`, `EvidenceModule`, `ReportsModule`, `ImagesModule`, `KeyPoolModule`, `SupabaseStorageModule`, `ProfileModule`, `SathiModule`, `VoiceModule`, `HealthModule`.

---

## Implemented API endpoints (confirmed)

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| POST | `/auth/otp/request` | Request phone OTP | No |
| POST | `/auth/otp/verify` | Verify OTP, issue JWT tokens | No |
| POST | `/auth/refresh` | Rotate access token via refresh token | No |
| POST | `/auth/logout` | Revoke refresh token | No |
| GET/POST | `/cases` | List / create cases | Bearer token |
| PATCH | `/cases/:id` | Update case fields | Bearer token |
| POST | `/cases/:id/transition` | Case state transition | Bearer token |
| GET | `/cases/:id` | Get a case | Bearer token |
| POST | `/cases/:id/evidence` | Upload evidence file | Bearer token |
| GET | `/evidence/:id/url` | Get presigned evidence URL | Bearer token |
| POST | `/cases/:id/classify` | LLM classification (Stage 6) | Bearer token |
| POST | `/cases/:id/compile-report` | Compile report version | Bearer token |
| POST | `/cases/:id/voice-intake` | Voice transcription job (Bhashini) | Bearer token |
| POST | `/cases/:id/summary/audio` | Generate summary audio (TTS) | Bearer token |
| POST | `/cases/:id/sathi/session` | Create Sathi voice session + case | Bearer token |
| POST | `/cases/:id/sathi/turns` | Send recorded audio/text turn | Bearer token |
| POST | `/jobs/ping` | BullMQ smoke job | No |
| GET | `/health` | Dependency health check | No |
| GET | `/api/docs` | Swagger UI | No |

Swagger: `http://localhost:3000/api/docs`.

---

## Planned multi-agent pipeline

From `CyberSathi_Agents_Infra_Roadmap.md`. **Planned**, not implemented as live agents.

```text
                    Orchestrator (state machine)
   ┌──────────┬──────────┬──────────┬──────────┬──────────┐
   ▼          ▼          ▼          ▼          ▼          ▼
Vernacular  Evidence   Classification  Report   Portal    Social-post
Speech      Extraction Agent           Compiler Filing     generation
(ASR/TTS/   (OCR/NER/                  Agent    Agent      Agent
 Translate)  Vision)                             (guided)
                                          │
                                          ▼
                                PII-Redaction / Safety Agent
```

Case status intended for the orchestrator: `capturing → processing → classified → reviewed → filed → resolved → (optional) shared`.

Prisma enum actually implemented: `DRAFT → PROCESSING → CLASSIFIED → REVIEWED → FILED → RESOLVED` (or `ARCHIVED` from most states). See [Database](Database).

---

## Planned data object through the product

```text
User statement
→ extracted fields
→ user corrections
→ category
→ official destination
→ evidence
→ confirmation
→ complaint
→ tracking number
→ case status
```

---

## External services (planned vs used)

| Service | Role | Status |
|---|---|---|
| Supabase Auth | Phone OTP + JWT auth | **Implemented** |
| Bland AI | Voice widget, webhook, AAVY voice | **Implemented** (widget) |
| Gemini | TTS, text models | **Implemented** |
| Bhashini ASR/TTS/NMT | Indian-language speech and translation | **Planned** |
| Whisper / Google / Azure speech | Alternatives / fallback | **Planned** |
| Claude or GPT-class LLM | Classification, report narrative, social drafts | **Planned** (OpenAI-compatible classifier implemented) |
| Cloud Vision / Textract / Tesseract | OCR | **Planned** (Tesseract.js configured) |
| NCRP / RBI portals | Filing destinations | **Guide-and-confirm only** until approved API |
| Meta Graph, X API v2, Reddit API | Publishing | **Planned** Stage 5+ |

---

## Error handling (implemented)

- Invalid case transition → `422 Unprocessable Entity` with allowed targets.
- Missing case → `404`.
- Unknown DTO fields → forbidden by global `ValidationPipe`.
- `/health` returns `503` when any of postgres/redis/minio fails; body names the failing dependency.

---

## Authentication flow (current)

**Current:** Supabase Auth phone OTP flow (`POST /auth/otp/request` → `POST /auth/otp/verify` → JWT access + refresh tokens). Authenticated case APIs use `Authorization: Bearer <accessToken>`. `STUB_USER_ID` retained only as a local development fallback. Mobile tokens stored in Expo SecureStore / Keychain / Keystore.

See [Authentication & Security](Authentication-and-Security).