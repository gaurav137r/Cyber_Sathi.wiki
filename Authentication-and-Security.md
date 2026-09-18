# Authentication & Security

## Current state

The local API uses `STUB_USER_ID` for case ownership. Phone OTP, JWT access and refresh tokens, and secure mobile token storage are planned rather than implemented.

## Planned authentication flow

```text
Request OTP -> store a hashed, expiring challenge -> verify OTP -> issue JWT -> authorize case access
```

The documented mobile direction is Expo SecureStore with platform Keychain/Keystore behavior.

## Security requirements

- TLS in production.
- Encryption at rest and field-level protection for phone and financial identifiers.
- Authorization scoped to the authenticated user's cases.
- Audit entries for case creation, updates, transitions, and irreversible actions.
- No PII in public redacted content.
- Provider credentials and tokens kept outside source control.

`[TO BE DEFINED]` Threat model, OTP provider, token lifetimes, key management, incident response, and security test evidence.

See [Risks & Ethics](Risks-and-Ethics) and [Requirements](Requirements).
