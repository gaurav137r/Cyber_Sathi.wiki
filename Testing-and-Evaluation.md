# Testing & Evaluation

No measured user, model, field, or SDG results are currently claimed. This page defines the evidence needed to make those claims responsibly.

## Testing strategy

| Test area | What to verify | Current state |
|---|---|---|
| API and persistence | DTO validation, case CRUD, state transitions, audit entries | Local scaffold and smoke checks exist |
| Dependency health | PostgreSQL, Redis, and MinIO health behavior | Implemented locally |
| Prototype journey | Navigation, review gates, demo states, responsive behavior | Prototype validation pending |
| Privacy | PII does not cross the public-redaction boundary | Redaction enforcement planned |
| Classification | Category and destination suggestions are correct and explainable | Implemented (LLM classifier endpoint); evaluation pending |
| Usability | Language clarity, voice fallback, accessibility, task completion | Partner protocol pending |
| Reliability | Queue behavior, retries, error states, and recovery | Real jobs pending |

## Initial test cases

| ID | Scenario | Expected result |
|---|---|---|
| TC-01 | Create a case with valid fields | Case is persisted and an audit entry is written |
| TC-02 | Attempt an invalid case transition | API returns `422` and allowed targets |
| TC-03 | Request a case owned by another actor | Case is not exposed |
| TC-04 | Dependency fails health check | `/health` returns `503` and identifies the dependency |
| TC-05 | Category is uncertain | User must review or change it before filing guidance |
| TC-06 | Public warning contains PII | Publication is blocked until redaction succeeds |
| TC-07 | User declines confirmation | No irreversible filing or publishing action occurs |

## Evaluation metrics to define

- Completion and drop-off rates for guided reporting.
- Time required to reach a reviewable complaint draft.
- Category suggestion accuracy and user correction rate.
- Evidence completeness and redaction failure rate.
- Accessibility and bilingual comprehension feedback.
- API response time and job failure/retry behavior.

`[TO BE DEFINED]` Set targets, sample size, comparison method, and consent process before reporting results.

## Known issues and evidence gaps

- No field-testing proof or partner feedback is recorded.
- No real speech transcription (live vernacular ASR), OCR, filing integration, or notification path is available for evaluation. (The LLM classifier endpoint is implemented and smoke-testable.)
- Demo UI values must not be reported as measured outcomes.
