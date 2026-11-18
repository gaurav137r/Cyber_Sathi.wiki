# Use Cases & Scope

## Major use cases

| Use case | Actor | Input | Process | Output | Benefit |
|---|---|---|---|---|---|
| Guided incident report | Victim/reporter | Voice or typed account | Extract, classify, review, and route | Editable case and filing guidance | Reduces navigation and typing burden |
| Evidence-aware filing | Victim/reporter | Screenshots, messages, payment details | Associate evidence and identify missing fields | More complete review package | Helps users preserve relevant information |
| Case tracking | Victim/reporter | Complaint or tracking number | Persist status and audit changes | Case timeline | Makes follow-up easier |
| Community warning | Victim/reporter | Consent to share a pattern | Redact PII, prepare draft, obtain destination consent | Redacted warning | Helps awareness without exposing the reporter |
| Resolution escalation | Victim/reporter | Filed case and delayed refund | Guide toward the specified escalation path | Resolution support guidance | Keeps follow-up connected to the case |

## In scope

- Bilingual English/Hindi voice-first reporting concept with a typing fallback.
- Structured, editable incident details.
- Category-to-destination guidance with user override.
- Explicit confirmation and auditability.
- Persistent case lifecycle and status tracking.
- Consent-gated, PII-redacted community sharing.

## Out of scope or not yet approved

- Silent automation or scraping of government portals.
- Claims that the app investigates crime or recovers funds itself.
- Public publication of raw case records.
- Unverified social-media handles or automated authority tagging.
- Production mobile release, real authentication, and measured field impact until validated.

## Current limitations

The prototype uses demo data, the API uses Supabase-authenticated case ownership (with a `STUB_USER_ID` local dev fallback), and the client/API are not integrated. Voice (Bland widget + Gemini TTS implemented; live vernacular ASR planned), OCR, portal filing, notifications, moderation, and deployment remain planned or pending validation.

## Expansion opportunities

- Native Expo client with microphone permissions and secure token storage.
- More Indian languages after a validated language-service design.
- Approved official integrations and notifications.
- Moderated community reporting and partner dashboards.
- Scalable deployment after operational requirements are defined.
