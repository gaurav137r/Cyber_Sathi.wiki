# Literature Review / Existing Solutions

CS002 report Chapter 5. Month 1 asks for a short review of existing approaches. Only channels named in project sources are listed. No papers, DOIs, or third-party apps are invented.

---

## Official channels named in the spec

| Existing solution | Approach | Gap this project addresses (intent) |
|---|---|---|
| National Cyber Crime Reporting Portal (NCRP) / cybercrime.gov.in | Official complaint filing (financial-fraud module and general flows) | Forms are hard to complete; CyberSathi is specified to extract fields, explain routing, and preview auto-fill — **not** to replace NCRP |
| 1930 helpline | Phone helpline for financial recovery in relevant cases | Users may not know to call; spec requires surfacing 1930 when funds moved recently |
| RBI Banking Ombudsman | Escalation when bank refund/chargeback is delayed after fraud is filed | Separate from first-file NCRP; specified as a later guided destination reusing the same case object |
| Bank / app in-app fraud reporting | Institution-specific (not detailed in sources) | `TODO: Document only after a sourced comparison` |

---

## Academic / product literature

`TODO: Add 3–5 cited papers, articles, or comparable apps (name, approach, gap) for the CS002 comparative table. None are present in the current source documents.`

Do not copy the template’s water/IoT examples.

---

## Related internal documents (not peer-reviewed literature)

- `CyberSathi_Design_Build_Spec.md` — prototype UX and routing table
- `CyberSathi_Agents_Infra_Roadmap.md` — multi-agent pipeline
- `CyberSathi_Backend_Build_Prompts.md` — staged backend build
- `README.md` — implemented stack and retention policy
