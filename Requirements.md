# Requirements

Derived from the problem statement, design spec, backend constraints, and README. Status reflects the repository, not the spec’s future tense.

---

## Functional requirements

| ID | Requirement | Status |
|---|---|---|
| FR-01 | User can choose English or Hindi for subsequent UI copy | **In Progress** — prototype `language` is `"en" \| "hi"`; most strings are inline, not locale JSON files |
| FR-02 | User can start a report from the Assistant mic or common-scam shortcuts | **Implemented** (prototype navigation) |
| FR-03 | Voice capture shows a live transcript | **Simulated** — hard-coded word list in `ListeningScreen` |
| FR-04 | Typing remains available as an alternative to voice | **Specified**; keyboard fallback is specified for listening/clarification; confirm completeness in UI |
| FR-05 | Processing checklist then category detection with explanation and change-category path | **Partial** — Scam Analysis UI exists; category is demo UPI Payment Fraud |
| FR-06 | Review screen with editable fields and optional TTS of summary | **Partial** — Review Details UI; TTS **Planned** |
| FR-07 | Clarification conversational Q&A | **Planned** — no `clarification` screen in `App.tsx` |
| FR-08 | Portal auto-fill preview that does not submit without confirmation | **Simulated** — native mock of cybercrime.gov.in form, not a live portal |
| FR-09 | Portal OTP + captcha verification step (demo in prototype) | **Simulated** — `DEMO_OTP`, `DEMO_CAPTCHA` |
| FR-10 | Success screen with tracking number copy | **Simulated** — `DEMO_TRACKING` |
| FR-11 | My Cases list and Case Status stepper | **Simulated** — hard-coded cases |
| FR-12 | Resolution support (money recovered? RBI Ombudsman / public post) | **Specified**; screen **not** in current `Screen` union |
| FR-13 | Defend community feed of anonymized alerts | **Simulated** list |
| FR-14 | Consent-gated share sheet (Defend, X, Reddit, Instagram, Facebook) | **Specified**; share sheet **not** implemented in prototype |
| FR-15 | Persist cases via API with valid status transitions and audit entries | **Implemented** (Supabase-authenticated) |
| FR-16 | Health check of Postgres, Redis, MinIO | **Implemented** |
| FR-17 | Phone OTP authentication and JWT | **Implemented** (Supabase Auth) |
| FR-18 | Real ASR/TTS (Bhashini first) | **Planned** (Prompt 5) |
| FR-19 | LLM classification + report compiler | **Implemented** (classify + compile-report endpoints) |
| FR-20 | Evidence upload + OCR + entity resolution | **Planned** (Prompt 7); schema fields exist |
| FR-21 | Guided filing preview + confirm-filing + tracking-number patch | **Planned** (Prompt 8) |
| FR-22 | Redaction gate + social drafts + curated `authority_handles` | **Planned** (Prompt 9) |
| FR-23 | Status notifications, community moderation, escalate | **Planned** (Prompt 10) |

---

## Non-functional requirements

| ID | Area | Requirement | Status |
|---|---|---|---|
| NFR-01 | Security | TLS and encryption at rest for production; field-level encryption for phone/financial IDs | **Planned** (Prompt 11) |
| NFR-02 | Privacy | No PII in `PUBLIC_REDACTED` content; explicit consent + audit for irreversible actions | **Policy documented**; enforcement **Planned** |
| NFR-03 | AuthZ | Users act only on own cases | **Implemented** — list/get scoped to authenticated Supabase user; `STUB_USER_ID` only as local dev fallback |
| NFR-04 | Usability | Voice-first, 44×44px targets, bilingual fonts, `prefers-reduced-motion` | **Specified**; a11y pass **Pending Validation** |
| NFR-05 | Reliability | Job queue so STT/OCR/classification do not block HTTP | Queue **wired**; real jobs **Planned** |
| NFR-06 | Maintainability | NestJS modules, Zod env validation, structured pino logs with request id | **Implemented** (scaffold) |
| NFR-07 | Scalability | Compose now; Kubernetes deferred until production scale | Documented in README |
| NFR-08 | Data retention | Case 24 months after archive; audit 36 months; evidence with parent case | **Documented**; purge job **Planned** |

---

## User roles

| Role | Evidence in repo |
|---|---|
| End user (victim / reporter) | Prototype + `User` model |
| Stub test user | Seed `00000000-0000-4000-8000-000000000001` |
| Admin / moderator | **Planned** (Prompt 10 moderation endpoints) — not implemented |
| Official agencies | Not users of this app; destinations of guided filing |

Do not invent extra roles.

---

## Constraints

- **Validation:** User research, consent, and field validation evidence are required before making real-world performance claims.
- **Legal / portal:** no real government portal auto-submit without approved integration (README + Prompt 0).
- **Privacy:** name, personal phone, exact address, financial account numbers must never appear in public/social content.
- **Handles:** authority social tags only from a human-verified registry; LLM must not invent handles.
- **Prototype vs production:** Vite web prototype is not the production mobile runtime; Expo is the documented direction.
- **Portal change:** category-routing URLs must be verified at implementation time.

---

## Category → destination (specified lookup)

Values are from the design spec. Live URLs: **Pending Validation**.

| Detected category | Primary destination | Notes from spec |
|---|---|---|
| UPI/wallet, card, net-banking fraud | NCRP — Financial Fraud module | Time-sensitive / golden hour |
| Phishing SMS / fake utility-bill threats | NCRP — general complaint | Attach SMS/link |
| Fake job / task scam | NCRP; optional state Cyber Cell | |
| Impersonation calls (govt./bank) | NCRP; **1930** if money moved recently | Surface 1930 CTA |
| Social media / identity impersonation | NCRP — Women/Child or general depending on nature | |
| Bank delay on refund after fraud filed | RBI Banking Ombudsman | Resolution Support path |
| Uncertain / mixed | User must change/confirm category | Never auto-file unconfirmed |
