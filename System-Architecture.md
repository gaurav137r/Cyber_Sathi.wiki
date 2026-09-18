# System Architecture

CS002 report §6.1. Components below exist in code or are explicitly planned in the roadmap/prompts. `TODO: Add final architecture diagram` (export or screenshot) for the printed report.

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
```

The prototype and the API are in one pnpm workspace but are **not yet integrated**.

---

## Implemented request lifecycle (cases)

```text
Client
  → POST/PATCH/GET /cases  (ValidationPipe whitelist)
  → CasesController
  → CasesService
       • actor = STUB_USER_ID
       • Prisma transaction
       • AuditLogEntry on create / update / transition
  → CaseStateMachine.assertTransition for POST /cases/:id/transition
  → PostgreSQL
```

Logging: `nestjs-pino` with request-id correlation (wired at bootstrap).

---

## Planned multi-agent pipeline

From `CyberSathi_Agents_Infra_Roadmap.md`. **Planned**, not implemented as live agents.

```text
                    Orchestrator (state machine)
     ┌──────────┬──────────┬──────────┬──────────┬──────────┐
     ▼          ▼          ▼          ▼          ▼          ▼
 Vernacular   Evidence   Classification  Report   Portal     Social-post
 Speech       Extraction Agent           Compiler Filing     generation
 (ASR/TTS/    (OCR/NER/                  Agent    Agent      Agent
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
| Bhashini ASR/TTS/NMT | Indian-language speech and translation | **Planned** |
| Whisper / Google / Azure speech | Alternatives / fallback | **Planned** |
| Claude or GPT-class LLM | Classification, report narrative, social drafts | **Planned** |
| Cloud Vision / Textract / Tesseract | OCR | **Planned** |
| NCRP / RBI portals | Filing destinations | **Guide-and-confirm only** until approved API |
| Meta Graph, X API v2, Reddit API | Publishing | **Planned** Stage 9 |
| SMS OTP (MSG91 / Twilio Verify mentioned as examples) | Auth | **Planned** Stage 4; interface not in repo yet |

---

## Error handling (implemented)

- Invalid case transition → `422 Unprocessable Entity` with allowed targets.
- Missing case for stub user → `404`.
- Unknown DTO fields → forbidden by global `ValidationPipe`.
- `/health` returns `503` when any of postgres/redis/minio fails; body names the failing dependency.

---

## Authentication flow (current vs planned)

**Current:** every case call uses `STUB_USER_ID` from env.

**Planned:** `POST /auth/otp/request` → SMS provider stub → hashed OTP in Redis → `POST /auth/otp/verify` → JWT access (15 min) + rotating refresh; mobile tokens in Expo SecureStore / Keychain / Keystore. See [Authentication & Security](Authentication-and-Security).
