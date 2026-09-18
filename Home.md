# CyberSathi

**Your Voice Against Scams**

CyberSathi is a proposed bilingual (English/Hindi), voice-first companion for people in India who have experienced cyber fraud. It is designed to turn a spoken or typed account into a reviewable incident record, guide the user toward the appropriate official channel, preserve a trackable case, and support privacy-aware community warnings with explicit consent.

| Field | Value |
|---|---|
| Course | CS002 Community Service |
| Institution | K.R. Mangalam University, Gurugram |
| Programme | B.Tech (CSE Core), Semester III |
| Report template | CS002 Community Service Project Report (December 2026 template) |
| Application repository | https://github.com/gaurav137r/Cyber_Sathi |
| Wiki repository | https://github.com/gaurav137r/Cyber_Sathi.wiki |
| Tagline (spec) | Your Voice Against Scams |
| Current product form | React/Vite visual prototype + NestJS backend scaffold |

**STATUS: In Progress** — the mobile journey is a front-end prototype; the API is a local infrastructure bootstrap (cases, health, smoke jobs/storage). Official portal submission, real speech-to-text, phone OTP, field testing, and measured SDG impact are **not** implemented or validated.

---

## Read the wiki

| Need | Page |
|---|---|
| Understand the project | [Project Overview](Project-Overview) |
| Understand the community problem | [Problem Statement & Community Context](Problem-Statement) |
| See requirements and goals | [Requirements](Requirements) and [Objectives](Objectives) |
| Understand the technical design | [System Architecture](System-Architecture) |
| Follow the intended user journey | [Prototype & Project Flow](Prototype-and-Project-Flow) |
| Review evidence and limitations | [Project Status](Project-Status) and [Testing & Evaluation](Testing-and-Evaluation) |
| Find project references | [Data & Resources](Data-and-Resources) |

---

## Abstract

Cyber fraud victims in India often do not know where to report, struggle with complex official forms, miss time-sensitive financial-fraud windows, and need updates after filing. CyberSathi is specified as a voice-first, English/Hindi assistant that transcribes an incident, classifies the scam type, shows a reviewable auto-fill preview for the mapped official destination (National Cyber Crime Reporting Portal / RBI Ombudsman routes as specified), tracks the case, and optionally publishes a **PII-redacted** community or social post.

**What exists today:** a React 19 + Vite 8 + Tailwind CSS v4 interactive prototype in `src/App.tsx` that simulates the journey (hard-coded transcript, demo OTP/CAPTCHA/tracking values), and a NestJS API in `apps/api` with PostgreSQL 16, Redis 7, MinIO, Prisma case models, a case state machine, audit log writes, `/health`, and smoke endpoints for BullMQ and signed URLs.

**What does not exist yet:** real microphone/STT, native permissions, government portal APIs, JWT phone auth, production deployment evidence, community-partner field testing, or quantified SDG impact.

`TODO: Replace this abstract with the 150–250 word CS002 report abstract once team names, partner, and evaluation results exist.`

**Keywords (draft for the report):** Community Service, CS002, Cyber Fraud Reporting, Voice Assistant, NCRP, React Prototype

`TODO: Confirm 4–6 keywords with the project team.`

---

## Problem in one paragraph

Victims of UPI, card, wallet, phishing, SMS, job, impersonation, and social-media scams face opaque reporting paths and forms that are hard to complete, especially under time pressure and for users who prefer speaking Hindi or English over typing.

---

## High-level technical solution

```text
User (voice or text)
        ↓
Prototype UI  |  Planned: React Native / Expo
        ↓
HTTP API (NestJS) — Implemented scaffold
        ↓
Cases + audit log (PostgreSQL / Prisma)
Evidence files (MinIO/S3) — plumbing only
Async jobs (Redis / BullMQ) — ping smoke job only
        ↓
Planned agents: ASR/TTS, classification, evidence extraction,
report compiler, guided filing, PII redaction, social publish
```

See the maintained diagrams and implementation boundaries in [System Architecture](System-Architecture).

---

## Current implementation status

| Area | Status |
|---|---|
| Visual prototype (splash → onboarding → report demo → cases → Defend → profile) | **Implemented** (simulated data) |
| NestJS API boot, Docker Compose (Postgres, Redis, MinIO), Prisma schema, case CRUD + transitions | **Implemented** (local) |
| Phone OTP auth, JWT, real STT/TTS, OCR, LLM classification, portal filing, social APIs | **Planned** |
| React Native / Expo production client | **Planned** |
| Field testing / 30-hour community engagement evidence | **Pending Validation** |
| Production deployment | **Not claimed** |

---

## Technology overview

| Layer | Technology | Status |
|---|---|---|
| Prototype UI | React 19, Vite 8, TypeScript 5.7, Tailwind CSS v4 | Implemented |
| Backend | Node.js 22, NestJS 11, pnpm 10.34.3 | Implemented scaffold |
| Database | PostgreSQL 16, Prisma 6 | Implemented |
| Cache / queue | Redis 7, BullMQ | Implemented (ping job) |
| Object storage | MinIO (S3 API) | Implemented (smoke presign) |
| Auth | Stub `STUB_USER_ID` | Placeholder; Stage 4 planned |
| Mobile runtime | React Native + Expo | Planned |

---

---

## Honesty rules for this wiki

- Prototype screens that show names, amounts, tracking numbers, or community counts are **demo UI constants**, not field-test results.
- Government portal URLs and workflows in the design spec are **illustrative** and must be verified against live portals before production.
- No CS002 partner, hour log, screenshot evidence pack, or impact metric is recorded unless a source document or repository artefact exists.
