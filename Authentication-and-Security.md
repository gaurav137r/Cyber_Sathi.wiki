# Authentication & Security

## Current state

The API implements phone-based authentication using **Supabase Auth**. The auth smoke test in `apps/api/README.md` covers:

- `POST /auth/otp/request` — request an OTP to a phone number (development `ConsoleSmsProvider` logs the OTP and exposes `devOtp` when `NODE_ENV` is not `production`)
- `POST /auth/otp/verify` — verify the OTP and receive JWT access + refresh tokens
- `POST /auth/refresh` — rotate the access token using the refresh token
- `POST /auth/logout` — revoke the refresh token
- Authenticated case access via `Authorization: Bearer <accessToken>`

The `SmsProvider` interface is used behind the auth business logic, so a production adapter (e.g. MSG91 or Twilio Verify) can be swapped in without changing OTP storage or authentication logic.

## Implemented security controls

- Zod + `@nestjs/config` env validation at boot (missing/invalid env vars fail fast)
- `nestjs-pino` structured logging with `x-request-id` correlation and authorization-header redaction
- Global `ValidationPipe` whitelisting (unknown DTO fields forbidden)
- Case state-machine transition validation (`DRAFT → PROCESSING → CLASSIFIED → REVIEWED → FILED → RESOLVED`; `ARCHIVED` allowed from non-archived states)
- `AuditLogEntry` writes for irreversible actions and service events
- PII boundary: user identity fields arrive through Supabase profiles; no PII in `PUBLIC_REDACTED` report content
- Evidence binaries stored in object storage (MinIO locally / Supabase Storage), metadata only in Postgres
- `STUB_USER_ID` retained only as a local development fallback for running case APIs before auth is wired

## Mobile token storage

The mobile client (`apps/mobile`) is an Expo WebView shell. Auth tokens must be stored only in Expo SecureStore / iOS Keychain / Android Keystore — never in AsyncStorage or other plain storage.

## Planned / not yet implemented

- Production SMS provider selection after DLT, sender-ID, and cost testing in India
- Field-level encryption for phone and financial identifiers at rest
- Threat model, token lifetimes, key management, incident response, and security test evidence

See [Risks & Ethics](Risks-and-Ethics) and [Requirements](Requirements).