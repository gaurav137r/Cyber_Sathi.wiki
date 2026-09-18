# Data & Resources

## Data sources and planned inputs

| Source or resource | Intended use | Current status |
|---|---|---|
| User voice or typed incident description | Report intake | Voice is simulated; text path is specified |
| User-provided evidence | Support a complaint and case record | Evidence schema/plumbing exists; upload and OCR are planned |
| Case and audit records | Tracking, lifecycle, and accountability | Implemented in the local API scaffold |
| NCRP and RBI public workflows | Destination guidance | Must be verified at implementation time |
| Bhashini or equivalent language services | ASR, TTS, and translation | Planned |
| OCR service or library | Evidence extraction | Planned |
| Social platform APIs | Optional approved publishing | Planned |

No training dataset or production corpus is currently documented.

## Data handling principles

- Collect only information needed to guide the case.
- Keep internal case records separate from public redacted versions.
- Require explicit confirmation before irreversible filing guidance or publication.
- Do not expose names, personal phone numbers, exact addresses, or financial account numbers publicly.
- Define retention and deletion behavior before production. The documented target is 24 months for archived cases and 36 months for audit records; purge automation is planned.

## Privacy and ethics

Testing data must be consented, minimized, and anonymized. `[DATA REQUIRED]` Record the consent form, retention decision, participant handling procedure, and any approved data-processing agreement.

## References and links

- [Application repository](https://github.com/gaurav137r/Cyber_Sathi)
- [Wiki repository](https://github.com/gaurav137r/Cyber_Sathi.wiki)
- National Cyber Crime Reporting Portal: `https://cybercrime.gov.in/` `[DATA REQUIRED: verify current workflow and URL before release]`
- RBI Ombudsman destination: `[DATA REQUIRED: record the verified official URL]`

Internal source documents named by the project include the design/build specification, agents and infrastructure roadmap, backend build prompts, and repository README. Their final locations should be recorded in [Contributors & Acknowledgements](Contributors-and-Acknowledgements) or the project repository.
