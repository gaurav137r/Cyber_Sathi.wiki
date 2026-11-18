# Project Status

This page separates what is implemented in the repository from what is specified or still requires validation.

## Current phase

**Prototype and backend-foundation phase.** The React/Vite journey is a visual prototype. The NestJS service is a local infrastructure scaffold with persistent case models and smoke-tested dependencies. The client and API are not yet integrated.

## Status summary

| Area | Status | Evidence or next step |
|---|---|---|
| React/Vite prototype journey | Implemented with simulated data | Replace demo values with real service boundaries |
| NestJS API and local Compose services | Implemented scaffold | Continue authenticated, production-ready integration |
| Case persistence and valid state transitions | Implemented (Supabase-authenticated) | Add production auth provider and authorization |
| Phone authentication (OTP + JWT) | Implemented (Supabase Auth) | Replace development SMS provider with production adapter |
| English/Hindi UI selection | In progress | Complete locale management and content review |
| Voice input and speech-to-text | Implemented (Bland AI widget + Gemini TTS); live vernacular ASR Planned | Select and validate Bhashini ASR provider |
| Classification and report compilation | Implemented (LLM classifier + report compiler endpoints) | Define evaluation protocol and safety review |
| Evidence upload, OCR, and entity extraction | Planned (Tesseract.js configured) | Implement and test the evidence pipeline |
| Official filing integration | Not implemented | Verify live workflows; use guide-and-confirm until approved |
| Community sharing and moderation | Planned | Implement redaction, consent, curation, and moderation |
| Field testing and impact measurement | Pending validation | Identify partner and retain consented evidence |
| Production deployment | Not claimed | Define deployment target and operational controls |

## Known limitations

- Prototype labels, tracking numbers, OTPs, CAPTCHA values, case lists, and community posts are demo constants.
- Official portal URLs and workflows have not been validated for production use.
- No measured accuracy, usability, field-testing, or SDG-impact result is recorded.
- The browser prototype does not yet call the API (uses simulated data).

## Evidence still required

- `[DATA REQUIRED]` User research setting, locality, and permitted testing conditions.
- `[DATA REQUIRED]` Project maintainers and technical reviewers, if applicable.
- `[DATA REQUIRED]` approved SDG selection and closure measurements.
- `[DATA REQUIRED]` field-testing logs, consent records, and screenshots or recordings.
