# Project Overview

CyberSathi (“Sathi”) is specified as a trusted digital companion for reporting and recovering from cyber fraud in India — not only a form-filling app.

Sources: project context assessment, `CyberSathi_Design_Build_Spec.md`, repository `README.md`, NestJS scaffold in `apps/api`.

---

## Purpose

Let a person explain a cyber-fraud incident in English or Hindi (voice preferred, typing always available). The intended pipeline is:

1. Capture the statement (voice or text).
2. Transcribe and understand the incident.
3. Detect the likely scam category.
4. Collect missing details.
5. Show exactly what would be filed.
6. Route to the correct official portal / helpline guidance.
7. Require explicit confirmation.
8. Submit only through an approved integration — until then, **guide-and-confirm** (deep-link / in-app browser), never silent auto-submit.
9. Record a tracking number.
10. Track progress and support escalation (including RBI Ombudsman for bank refund delays).
11. Optionally share a redacted public warning.

---

## Community problem

See [Problem Statement](Problem-Statement). In short: victims do not know where or how to report; official forms are hard; evidence is easy to miss; financial fraud is time-sensitive; many users prefer speaking; people need post-filing updates; communities need a way to share scam patterns without exposing personal data.

---

## Target users / stakeholders

### Primary (from product context)

- Indian citizens who have experienced online fraud.
- People affected by UPI, card, wallet, banking, phishing, SMS, job, impersonation, or social-media scams.
- Users with limited technical knowledge.
- Users who prefer Hindi or other regional languages (product today: English/Hindi UI types; Bengali appears in the design spec language list).
- Users who find government websites and complaint forms difficult.
- Older or less digitally confident users who benefit from voice.

### Secondary (from product context)

- People checking whether a call, SMS, website, or payment request is suspicious.
- Communities sharing local scam warnings.
- Cybercrime support organizations.
- Banks, cyber cells, and complaint-resolution teams **if** proper integrations become available.

`TODO: Name the CS002 community partner (school / NGO / RWA / other) once identified per SOP Month 1.`

---

## Motivation

Reporting is time-sensitive (especially financial fraud). The design spec maps UPI/card/wallet/net-banking fraud to the NCRP financial-fraud module and notes a dedicated fast-track / “golden hour” for financial fraud. Impersonation with recent fund transfer should surface the **1930** helpline.

---

## Proposed solution

A calm, government-adjacent UI (teal/mint design tokens) with:

| Module | Role | Status |
|---|---|---|
| Assistant | Voice/text capture and guided reporting | Prototype UI **Implemented**; real STT **Planned** |
| Official routing | Category → NCRP / 1930 / RBI Ombudsman | Lookup specified; live URLs **Pending Validation** |
| My Cases | Complaint ID, tracking, status timeline | Prototype demo list **Implemented** (hard-coded) |
| Defend | Anonymized community scam feed | Prototype demo cards **Implemented** (hard-coded) |
| Profile | Language, permissions, privacy, logout | Prototype UI **Implemented** (demo identity) |
| Backend cases API | Persistent case lifecycle | **Implemented** scaffold (stub user) |
| Agent pipeline | ASR, OCR, classification, filing, redaction, social | **Planned** (roadmap Stages 0–6) |

---

## Scope

**In scope (product intent):** bilingual voice-first reporting, structured case object, human confirmation before irreversible actions, guided official filing, case tracking, consent-gated public sharing with PII redaction.

**Out of scope until approved:** silent automation or scraping of government portals; public posts generated from raw (unredacted) case records; open-ended tagging of unverified social handles.

---

## Current implementation status

**Implemented**

- React/Vite phone-frame prototype screens listed in [Mobile Application](Mobile-Application).
- pnpm workspace with NestJS API, Docker Compose, Prisma models (`User`, `Case`, `EvidenceItem`, `ReportVersion`, `AuditLogEntry`), case state machine, Swagger at `/api/docs`.

**Planned**

- Expo/React Native client, Bhashini (or equivalent) ASR/TTS, LLM classification, OCR/evidence pipeline, OAuth social publish (X, Reddit, Instagram, Facebook), Expo SecureStore for tokens.

**Pending validation**

- Live NCRP/RBI URLs and workflows.
- Field testing, 30-hour engagement log, partner sign-off.
- Selected UN SDG(s) at proposal closure.

---

## Expected community benefit

Easier, language-accessible reporting; fewer wrong-portal filings if classification + user correction work; faster evidence capture; anonymized community warnings.

**Expected Impact** is not the same as **Measured Impact**. Measured impact: `TODO: Add after field testing.`

---

## Academic metadata (CS002 cover page)

The CS002 template requires project title, Projexa Team Id, student names/rolls/section, supervisor name and designation.

| Field | Status |
|---|---|
| Project title | CyberSathi (working product name) |
| Projexa Team Id | `TODO: Information required` |
| Students (name, roll, section) | `TODO: Information required` |
| Internal supervisor | `TODO: Information required` |
| Declaration / certificates | `TODO: Information required` — do not reuse the template’s sample “SMART CCTV” names |

Do not treat the sample certificate names in `Final Report.docx` (Bhavya Gauri, Harsh Yadav, Hridyesh) as this project’s team. Those names belong to the unused template example.
