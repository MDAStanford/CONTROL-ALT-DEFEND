# Week 11 — GRC Capstone: Are We OK?

**Organization:** Brightline Dental (fictional US dental group)  
**Scope:** 3 clinics, 45 staff; HIPAA-regulated patient information  
**Role:** GRC Analyst  
**Assessment date:** December 19, 2026  
**Available funding:** $25,000  
**Status:** Work in progress — findings recorded; risk assessment in progress

## Scenario

As Brightline Dental's first GRC analyst, evaluate the findings from the first two weeks and brief the owner and board in January. Answer two questions: "Are we OK?" and "What is the one initiative we should fund next year?"

## Initial findings

| ID | Finding | GRC domain |
|---|---|---|
| F01 | A signed Business Associate Agreement (BAA) with DentaCloud cannot be located. | Third-party risk / HIPAA |
| F02 | All staff at each clinic share one DentaCloud login. | IAM / Accountability |
| F03 | Receptionists use personal WhatsApp accounts to send appointment reminders and sometimes patient X-rays. | Privacy / Data protection |
| F04 | DentaCloud reportedly handles backups; no restore has been tested. | Business continuity / Disaster recovery |
| F05 | Clinic 2's X-ray imaging server is backed up to a USB drive kept on the front desk. | Physical security / Data protection |
| F06 | A part-time IT contractor has administrative access to everything and no contractual security clauses. | Privileged access / Third-party risk |
| F07 | The last risk assessment was conducted in 2023. | Governance / Risk management |

## D1 — Top Five Risk Register

Assessment in progress; entries are provisional until top-five prioritization. Risk score = likelihood × impact, each rated 1–5.

| Risk ID | Finding(s) | Business risk | Likelihood | Impact | Score | Owner | Treatment | Rough cost |
|---|---|---|---:|---:|---:|---|---|---:|
| R01 | F01 | Potential HIPAA noncompliance and inadequate vendor contractual assurance for PHI, with regulatory, financial and continuity exposure. | 3 | 5 | 15 | Compliance/Privacy Officer | Mitigate: immediately locate and validate the BAA or execute a new one; business owner approves contract. | $2,500 |
| R02 | TBD | TBD | — | — | — | TBD | TBD | — |
| R03 | TBD | TBD | — | — | — | TBD | TBD | — |
| R04 | TBD | TBD | — | — | — | TBD | TBD | — |
| R05 | TBD | TBD | — | — | — | TBD | TBD | — |

### F01 — Assessment rationale

- Likelihood 3 (Possible): inability to locate the BAA is confirmed; absence of an executed agreement and resulting adverse events are not confirmed.
- Impact 5 (Severe): significant regulatory and financial exposure, with potential patient-care disruption if broader vendor contractual uncertainty compromises continued access to patient records. A missing BAA does not by itself establish service disruption.
- Score 15/25 (High under the proposed scale).
- Cost: $2,500 market-based allowance for external legal review, drafting or negotiation, including contingency; not a quote. Actual incremental expense may be lower if an existing agreement is located. Published pricing benchmarks: [General Legal BAA services](https://general.legal/services/hipaa-baas), [commercial legal service pricing](https://reco.legal/pricing).

## D2 — Executive Board Summary

Pending risk assessment and funding decision. Answer "Are we OK?" in the first three lines; recommend one initiative within the $25,000 ceiling and explain why it takes priority.

## D3 — DentaCloud Vendor Questionnaire

Five evidence-oriented questions pending risk assessment.

## Supplemental Portfolio Material — Tableau

Planned: executive risk dashboard built from the approved risk register, including a likelihood-impact heat map, ranked risks, risk details and funding context. No illustrative scores will be treated as assessment results.

## Submission

The official assessment will be limited to two pages. Tableau and source data will be supplemental portfolio materials.

*Fictional training case for Control + Alt + Defend; not a production assessment.*
