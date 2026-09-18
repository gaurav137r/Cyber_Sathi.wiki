# Risks & Ethics

CyberSathi handles potentially sensitive fraud narratives and financial information. Safety, privacy, and user control are core product constraints.

| Risk | Potential effect | Mitigation or control | Status |
|---|---|---|---|
| Wrong category or destination | Delayed or misdirected reporting | Explain suggestions, allow correction, require confirmation | Specified; automation planned |
| Portal workflow changes | Broken or misleading guidance | Verify live workflows before release; avoid scraping | Pending validation |
| PII in public content | Privacy or safety harm | Separate public version, redaction gate, destination consent | Enforcement planned |
| Credential or token exposure | Account compromise | TLS, encrypted storage, secure mobile storage, least privilege | Production controls planned |
| Sensitive evidence retention | Unnecessary exposure | Minimize collection, define retention, purge securely | Retention documented; purge job planned |
| Model hallucination | Incorrect advice or fabricated handles | Fixed routing rules, human review, verified authority registry | Planned |
| Operational outage | User cannot complete a time-sensitive action | Clear fallback to official channels and health monitoring | Partially scaffolded |
| Unmoderated community posts | Harmful or false warnings | Moderation and curation before publication | Planned |
| Informed-consent failure | Ethical or compliance risk | Consent, anonymization, user-research approval, evidence log | Field process pending |

## Non-negotiable behavior

- Never imply that a prototype or model has filed an official complaint when it has not.
- Never silently submit an unreviewed or uncertain report.
- Never publish raw case data.
- Do not present demo values as real outcomes.
- Keep official investigation and recovery responsibility with the relevant authorities and service providers.

`[DATA REQUIRED]` Add the approved threat model, privacy review, incident response owner, and data-processing approvals before production use.
