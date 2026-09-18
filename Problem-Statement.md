# Problem Statement

CS002 report Chapter 2. Sources: project context; design spec §1 and §7. No fabricated statistics.

---

## Background

People in India who lose money or data to online scams must typically use official channels such as the National Cyber Crime Reporting Portal (NCRP), the **1930** helpline for certain financial-recovery situations, bank processes, and — for delayed refunds after fraud is already filed — the RBI Banking Ombudsman. Those channels exist; the product problem is **access and completion**, not the absence of any reporting system.

---

## Present-day problem

From the project context (qualitative; not measured in this repo):

- Victims do not know where or how to report fraud.
- Official complaint forms are complex and difficult to navigate.
- Victims may not know what evidence is important.
- Fraud reporting is time-sensitive, especially financial fraud.
- Many users are more comfortable speaking than typing.
- People need updates after submitting a complaint.
- Communities need a trusted way to share scam patterns without exposing personal data.

No incidence rates, rupee-loss totals, or national crime statistics are cited here because none are present in the project sources.

`TODO: Attach cited, dated official statistics if the team uses them in the CS002 proposal (source + year required).`

---

## Affected users / community

Indian citizens experiencing UPI, card, wallet, banking, phishing, SMS, job, impersonation, or social-media scams; users with limited technical knowledge; Hindi/English speakers who struggle with government websites; older or less digitally confident users.

`TODO: Identify the specific CS002 community partner and locality (SOP Month 1 / report §9.1).`

---

## Existing difficulties

| Difficulty | Why a companion app is specified |
|---|---|
| Portal complexity | Guided extraction + review before any filing attempt |
| Language / literacy | Voice-first English/Hindi (regional languages planned via Bhashini) |
| Time pressure | Route financial fraud to NCRP financial-fraud module; surface 1930 when funds just moved |
| Evidence | Structured fields + later multi-modal evidence (screenshots, recordings) |
| After filing | Case status object and notifications (backend planned; UI mocked) |
| Public warnings vs privacy | Separate `INTERNAL` vs `PUBLIC_REDACTED` report versions in schema |

---

## Why a technical solution is appropriate

Manual/informal approaches (calling a relative, visiting a cyber cafe, attempting the portal unaided) still require the victim to classify the crime, pick a portal, and type accurate fields. Software can:

- Capture speech and structure fields.
- Suggest a category with an explanation the user can reject.
- Keep a single case object through review → filing → tracking.
- Enforce confirmation and audit logs for irreversible actions.

Software **cannot** replace official investigation. CyberSathi does not claim to recover funds by itself.

---

## Project-specific problem definition

**A person who has experienced cyber fraud in India cannot reliably turn a spoken or typed account of the incident into a correctly routed, user-reviewed official complaint and a trackable case, in a language they can use, without leaking personal data if they later warn others.**

A working solution needs to:

- Accept voice and text.
- Produce structured, editable incident fields.
- Map category → destination with user override.
- Never file without explicit confirmation.
- Persist enough data for tracking with documented retention.
- Redact PII before any public surface.

---

## Requirements generated from the problem

See numbered items in [Requirements](Requirements).
