# Project Status

This page separates what is implemented in the repository from what is specified or still requires validation.

## Current phase

**Prototype and backend-foundation phase.** The React/Vite journey is a visual prototype. The NestJS service is a local infrastructure scaffold with persistent case models and smoke-tested dependencies. The client and API are not yet integrated.

## Status summary

| Area | Status | Evidence or next step |
|---|---|---|
| React/Vite prototype journey | Implemented with simulated data | Replace demo values with real service boundaries |
| NestJS API and local Compose services | Implemented scaffold | Continue authenticated, production-ready integration |
| Case persistence and valid state transitions | Implemented for `STUB_USER_ID` | Add real phone authentication and authorization |
| English/Hindi UI selection | In progress | Complete locale management and content review |
| Voice input and speech-to-text | Planned | Select and validate an ASR/TTS provider |
| Classification and report compilation | Planned | Define dataset, evaluation protocol, and safety review |
| Evidence upload, OCR, and entity extraction | Planned | Implement and test the evidence pipeline |
| Official filing integration | Not implemented | Verify live workflows; use guide-and-confirm until approved |
| Community sharing and moderation | Planned | Implement redaction, consent, curation, and moderation |
| Field testing and impact measurement | Pending validation | Identify partner and retain consented evidence |
| Production deployment | Not claimed | Define deployment target and operational controls |

## Known limitations

- Prototype labels, tracking numbers, OTPs, CAPTCHA values, case lists, and community posts are demo constants.
- The API uses a stub actor rather than real authentication.
- Official portal URLs and workflows have not been validated for production use.
- No measured accuracy, usability, field-testing, or SDG-impact result is recorded.

## Evidence still required

- `[DATA REQUIRED]` User research setting, locality, and permitted testing conditions.
- `[DATA REQUIRED]` Project maintainers and technical reviewers, if applicable.
- `[DATA REQUIRED]` approved SDG selection and closure measurements.
- `[DATA REQUIRED]` field-testing logs, consent records, and screenshots or recordings.
