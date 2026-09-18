# Objectives

CS002 report Chapter 4. Objectives below are taken from the stated product intent. They are **design objectives**, not measured results.

---

1. **Capture** a cyber-fraud incident from the user in English or Hindi by voice, with typing always available as an equivalent path.
2. **Extract and display** structured fields (scam type, phone number, date/time, amount lost, bank or payment app, description, evidence references) for user review and correction.
3. **Classify** the incident against a fixed category set and **name** the official filing destination (NCRP financial-fraud module, NCRP general flow, 1930 guidance, RBI Ombudsman), never auto-filing an unconfirmed/uncertain category.
4. **Guide** submission with an explicit confirmation and audit record; until an approved portal integration exists, use deep-link / in-app browser handoff rather than silent automation.
5. **Track** the case (status, tracking number when the user or a future integration records it) and support escalation for pending bank refunds.
6. **Publish** anonymized scam patterns only after PII redaction and per-destination consent (in-app Defend first; X, Reddit, Instagram, Facebook in later backend stages).

`TODO: Reword to 3–5 measurable CS002 objectives (e.g. accuracy thresholds) once evaluation protocol exists. No ≥85% accuracy claim is in the sources.`
