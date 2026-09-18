# Methodology

CyberSathi follows a staged, evidence-led approach. The stages below describe the intended method and current implementation boundary; they do not claim that every stage is complete.

## Overall approach

1. Define the reporting and privacy problem from the stated user context.
2. Model a voice-or-text journey that keeps the user in control of irreversible actions.
3. Build a browser prototype to exercise the journey and information architecture.
4. Build backend foundations for cases, state transitions, audit entries, storage, and asynchronous work.
5. Integrate speech, classification, evidence, and filing capabilities only after their data, safety, and validation requirements are defined.
6. Evaluate usability, routing quality, privacy controls, and operational behavior with consented test participants.

## Research and requirements method

The current requirements are derived from the project context, design specification, backend build plan, and repository implementation. A partner-led requirement workshop and field validation are still pending.

`[DATA REQUIRED]` Record the partner, participant profile, dates, consent process, and requirement changes from community engagement.

## Development method

The repository describes a staged build: prototype UI first, backend foundation next, then authentication, language services, classification, evidence processing, guided filing, and community safety controls. The API uses modular NestJS services, Prisma persistence, validation, audit entries, and a case state machine.

## Data processing method

The intended pipeline is:

```text
Voice or text
  -> transcription and language handling
  -> structured field extraction
  -> user correction and confirmation
  -> scam category and destination suggestion
  -> evidence association
  -> guided official filing
  -> tracking and optional redacted sharing
```

Every automated suggestion must remain reviewable. Public sharing requires consent and a PII-redaction gate.

## Validation method

Validation should combine:

- Unit and integration tests for state transitions, validation, and authorization.
- End-to-end checks for the report journey once real services exist.
- Accessibility and bilingual content review.
- Redaction tests using representative sensitive fields.
- Partner or community feedback using documented consent.

The evaluation protocol and measured results are `[TO BE DEFINED]`; see [Testing & Evaluation](Testing-and-Evaluation).
