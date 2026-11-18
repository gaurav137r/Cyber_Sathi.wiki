# Future Work

Future work is ordered by dependency and safety rather than by feature count.

## Near-term engineering

- Integrate the prototype with the NestJS API.
- Replace the development SMS provider with a production adapter (MSG91 / Twilio Verify) after DLT and cost testing in India.
- Complete bilingual locale handling and accessible content review.
- Implement evidence upload, storage policy, and background job boundaries.
- Add tests for authorization, transitions, audit records, and redaction.

## Product and service validation

- Select and validate ASR, TTS, translation, OCR, and classification services.
- Define the evaluation dataset and consented partner testing protocol.
- Verify official filing workflows and document safe handoff behavior.
- Validate the 1930 and RBI escalation guidance against current official sources.

## Scale and operations

- Add notifications, moderation, and operational monitoring after the core flow is reliable.
- Define production hosting, secrets management, backups, retention enforcement, and incident response.
- Consider Kubernetes only after production-scale requirements justify it; it is explicitly deferred in the current stack documentation.

## Further research

`[TO BE DEFINED]` Compare language models and speech services for accuracy, cost, latency, Indian-language coverage, and privacy. Any future claims should be supported by a reproducible evaluation protocol.
