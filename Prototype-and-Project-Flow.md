# Prototype & Project Flow

This page describes the intended user journey and identifies which steps are currently simulated in the prototype.

## User flow

```mermaid
flowchart TD
    A[Open CyberSathi] --> B[Choose English or Hindi]
    B --> C[Describe incident by voice or text]
    C --> D[Review transcript and extracted details]
    D --> E[Confirm or correct scam category]
    E --> F[Review official destination and evidence]
    F --> G{User confirms filing guidance?}
    G -- No --> H[Edit details or save draft]
    G -- Yes --> I[Guide user to approved official channel]
    I --> J[Record tracking number when available]
    J --> K[Track case and resolution]
    K --> L{Share a warning?}
    L -- No --> M[Keep case private]
    L -- Yes --> N[Redact PII and request destination consent]
    N --> O[Publish only the approved redacted content]
```

## System flow

1. The user supplies a voice or typed account.
2. Planned language services transcribe and normalize it.
3. Planned extraction produces editable incident fields.
4. A category and destination are suggested with an explanation.
5. The user reviews, corrects, and confirms.
6. The system guides filing; it must not silently submit to an unapproved portal.
7. Case status and audit history are retained.
8. Optional public content is generated only after redaction and consent.

## Current prototype boundary

The UI demonstrates splash, onboarding, listening, review, cases, Defend, and profile states. Transcript, OTP, CAPTCHA, tracking numbers, case data, and community cards are simulated. The prototype currently does not make HTTP calls to the API.

## Decision points

| Decision | Required behavior |
|---|---|
| Category uncertain | Ask the user to change or confirm; do not auto-file |
| Recent financial transfer | Surface relevant 1930 guidance from the specified routing rules |
| Evidence incomplete | Ask for missing information before filing guidance |
| User declines filing | Preserve a draft or exit without an irreversible action |
| User requests public sharing | Redact PII and obtain destination-specific consent |

See [System Architecture](System-Architecture) for service boundaries and [Requirements](Requirements) for requirement status.
