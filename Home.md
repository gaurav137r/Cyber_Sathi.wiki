# CyberSathi

**Your Voice Against Scams** — *Speak, we are listening.*

CyberSathi is a bilingual (English/Hindi), voice-first companion for people in India who have experienced cyber fraud. A user explains what happened by voice or text; the product is designed to guide them through understanding the incident, collecting evidence, filing with the correct official channel, tracking the complaint, and — only with explicit consent — sharing an anonymized scam pattern with the community.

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

## CS002 context

This wiki is the project's technical knowledge base for developers, faculty reviewers, and contributors. Academic chapter coverage required by the CS002 report template is mapped here; missing academic evidence is marked `TODO`, not filled with invented results.

| Report chapter | Wiki page |
|---|---|
| Abstract | [this page](Home) |
| Ch. 1 Introduction & Background | [Project Overview](Project-Overview) |
| Ch. 2 Problem Statement | [Problem Statement](Problem-Statement) |
| Ch. 3 SDG Mapping | [SDG Mapping](SDG-Mapping) |
| Ch. 4 Objectives | [Objectives](Objectives) |
| Ch. 5 Literature / existing solutions | [Literature Review](Literature-Review) |
| Ch. 6 Methodology | [System Architecture](System-Architecture), [Technology Stack](Technology-Stack), [Development Process](Development-Process) |
| Ch. 7 Implementation | [Implementation](Implementation), [Backend](Backend), [Mobile Application](Mobile-Application) |
| Ch. 8 Results & SDG impact | [Testing & Evaluation](Testing-and-Evaluation) |
| Ch. 9 Field testing proof | [Field Testing](Field-Testing) |
| Ch. 10 Conclusion & future scope | [Future Scope](Future-Scope) |
| References | [References](References) |

---

## Abstract

Cyber fraud victims in India often do not know where to report, struggle with complex official forms, miss time-sensitive financial-fraud windows, and need updates after filing. CyberSathi is specified as a voice-first, English/Hindi assistant that transcribes an incident, classifies the scam type, shows a reviewable auto-fill preview for the mapped official destination (National Cyber Crime Reporting Portal / RBI Ombudsman routes as specified), tracks the case, and optionally publishes a **PII-redacted** community or social post.

**What exists today:** a React 19 + Vite 8 + Tailwind CSS v4 interactive prototype in `src/App.tsx` that simulates the journey (hard-coded transcript, demo OTP/CAPTCHA/tracking values), and a NestJS API in `apps/api` with PostgreSQL 16, Redis 7, MinIO, Prisma case models, a case state machine, audit log writes, `/health`, and smoke endpoints for BullMQ and signed URLs.

**What does not exist yet:** real microphone/STT, native permissions, government portal APIs, JWT phone auth, production deployment evidence, community-partner field testing, or quantified SDG impact.

`TODO: Replace this abstract with the 150–250 word CS002 report abstract once team names, partner, and evaluation results exist.`

**Keywords (draft for the report):** Community Service, CS002, Cyber Fraud Reporting, Voice Assistant, NCRP, React Prototype

`TODO: Confirm 4–6 keywords with the project team.`

---

## Problem (short)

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

`TODO: Add final architecture diagram`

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

## Wiki navigation

```text
Home
├── Project Overview
├── Problem Statement
├── SDG Mapping
├── Objectives
├── Requirements
├── Literature Review
├── System Architecture
├── Technology Stack
├── Development Process
├── Getting Started
├── Project Structure
├── Implementation
├── Backend
├── Mobile Application
├── Database
├── API Reference
├── Authentication & Security
├── Testing & Evaluation
├── Deployment
├── CS002 Documentation
├── Field Testing
├── Troubleshooting
├── Future Scope
├── References
└── Documentation TODOs
```

- [Project Overview](Project-Overview)
- [Problem Statement](Problem-Statement)
- [SDG Mapping](SDG-Mapping)
- [Objectives](Objectives)
- [Requirements](Requirements)
- [Literature Review](Literature-Review)
- [System Architecture](System-Architecture)
- [Technology Stack](Technology-Stack)
- [Development Process](Development-Process)
- [Getting Started](Getting-Started)
- [Project Structure](Project-Structure)
- [Implementation](Implementation)
- [Backend](Backend)
- [Mobile Application](Mobile-Application)
- [Database](Database)
- [API Reference](API-Reference)
- [Authentication & Security](Authentication-and-Security)
- [Testing & Evaluation](Testing-and-Evaluation)
- [Deployment](Deployment)
- [CS002 Documentation](CS002-Documentation)
- [Field Testing](Field-Testing)
- [Troubleshooting](Troubleshooting)
- [Future Scope](Future-Scope)
- [References](References)
- [Documentation TODOs](Documentation-TODOs)

---

## Honesty rules for this wiki

- Prototype screens that show names, amounts, tracking numbers, or community counts are **demo UI constants**, not field-test results.
- Government portal URLs and workflows in the design spec are **illustrative** and must be verified against live portals before production.
- No CS002 partner, hour log, screenshot evidence pack, or impact metric is recorded unless a source document or repository artefact exists.
