# GRC Capstone: Are We OK?

**Organization:** Brightline Dental (fictional US dental group)  
**Scope:** 3 clinics, 45 staff; HIPAA-regulated patient information  
**Role:** GRC Analyst  
**Assessment date:** December 19, 2026  
**Available funding:** $25,000  

**Status:** Scenario-based risk assessment; findings, costs, and remediation proposals are illustrative. No remediation implementation or compliance determination is claimed.

## Executive Risk Overview — Current Risk Exposure

![Brightline Dental current risk exposure: three critical risks (R02, R03 and R05) and two high risks (R01 and R04)](assets/risk-heat-map.png)

[Google Sheets risk register and heat map](https://docs.google.com/spreadsheets/d/1FQfXcsOPgnStiKk6kcYmVGcsj4ynP2QcBqimx8Yjf2s/edit) (subject to access permissions).

**Business interpretation:** Three of the five prioritized risks are critical and two are high. The concentration of exposure in unrestricted contractor access, personal patient messaging and shared credentials calls for immediate corrective action to protect patient information and continuity of care.

*Supplemental Google Sheets visualization; assessment snapshot as of December 19, 2026. Scores represent qualitative exposure, not confirmed incidents.*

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

## Deliverable 1 — Top Five Risk Register

Risk score = likelihood × impact (1–5 each). Low: 1–4; Medium: 5–9; High: 10–15; Critical: 16–25.

| Risk ID | Finding(s) | Business risk | Likelihood | Impact | Score | Owner | Treatment | Rough cost |
|---|---|---|---:|---:|---:|---|---|---:|
| R03 | F03 | Personal WhatsApp use exposes PHI to unauthorized disclosure, uncontrolled retention and limited incident investigation. | 4 | 5 | 20 | Compliance/Privacy Officer | Mitigate: stop personal WhatsApp use; implement approved secure messaging, policy and staff training; assess past exposure. | $4,000 (year 1) |
| R05 | F06 | Unrestricted contractor administrative access and inadequate contractual safeguards expose Brightline to PHI compromise, unauthorized changes and operational dependency. | 4 | 5 | 20 | Operations Manager | Mitigate: least privilege, separate admin accounts, MFA, time-limited privileges, logging, emergency access and contractual security clauses. | $5,500 |
| R02 | F02 | Shared credentials undermine accountability, increasing exposure to unauthorized PHI access, ineffective offboarding and unreliable incident investigations. | 4 | 4 | 16 | Clinic Operations Manager | Mitigate: individual accounts, RBAC, MFA and formal access lifecycle procedures; IT implements with Compliance oversight. | $5,000 |
| R01 | F01 | Potential HIPAA noncompliance and inadequate vendor contractual assurance for PHI, with regulatory, financial and continuity exposure. | 3 | 5 | 15 | Compliance/Privacy Officer | Mitigate: immediately locate and validate the BAA or execute a new one; business owner approves contract. | $2,500 |
| R04 | F04, F05 | Inadequately protected backups and untested recovery expose Brightline to data loss, unauthorized PHI disclosure and prolonged interruption of clinical operations. | 3 | 4 | 12 | Operations Manager | Mitigate: secure and encrypt local backups, establish protected off-site backups, validate DentaCloud recovery capabilities and periodically test restores. | $6,000 (year 1) |

### Risk and cost assumptions

Estimates are first-year planning allowances, not quotes. Confirm licensing, recurring costs and vendor capabilities before committing funds.

| Risk | Scoring rationale | Cost basis |
|---|---|---|
| R03 | Ongoing personal messaging exposes sensitive PHI; no breach confirmed. | $1,728 licensing (6 users), $2,000 setup/training, $272 contingency. [Pricing](https://sprucehealth.com/plans). |
| R05 | Unrestricted administrative access presents organization-wide exposure; no misuse confirmed. | $3,500 implementation, $1,500 legal review, $500 contingency; assumes existing tools. |
| R02 | Shared accounts are an ongoing practice and undermine accountability; no unauthorized access confirmed. | $4,000 implementation (32 hours × $125), $1,000 contingency; assumes existing features. [IT pricing benchmark](https://clutch.co/it-services/msp/pricing). |
| R01 | BAA cannot be located; its absence is not confirmed. Potential regulatory and contractual exposure is severe. | $2,500 legal review and negotiation. [BAA pricing](https://general.legal/services/hipaa-baas), [legal services benchmark](https://reco.legal/pricing). |
| R04 | Backup safeguards and recovery are unverified; data loss or disruption is not confirmed. | $2,000 hardware/storage/software, $3,500 implementation/testing, $500 contingency. [Cloud pricing](https://www.backblaze.com/cloud-storage/pricing), [BAA eligibility](https://www.backblaze.com/cloud-storage/compliance). |

**F07:** Compliance should update the 2023 risk assessment within 30–60 days; incremental costs remain unestimated.

## Deliverable 2 — Executive Board Summary

**WE ARE NOT OK TODAY, BUT WE ARE WELL POSITIONED TO GET THERE.** Our current security and compliance deficiencies expose Brightline to patient privacy violations, operational disruption and regulatory consequences. With a targeted $23,000 remediation program, we can materially reduce these risks and strengthen our ability to deliver uninterrupted patient care.

**Funding recommendation:** Approve one coordinated security and compliance remediation program, with privileged access modernization and secure patient communications as immediate priorities, followed by the remaining coordinated workstreams. Three of the five assessed risks are critical: unrestricted contractor access (20/25), personal patient messaging (20/25) and shared credentials (16/25). Two are high: vendor contractual assurance (15/25) and backup protection/recovery (12/25). These are assessed exposures, not confirmed breaches.

**The ONE capability to fund first: Identity and Access Management (IAM) — $10,500.**

- Individual accounts, RBAC, MFA and access lifecycle management (R02): $5,000.
- Privileged access modernization and contractor safeguards (R05): $5,500.

> For 42% of the available budget, successful implementation is projected to reduce the number of critical risks from three to one (67% reduction by count). Other immediate containment and required compliance corrections must proceed.

Projection: R02 16 → 8; R05 20 → 10; R03 remains critical until separately treated.

| Program workstream | Estimated first-year cost |
|---|---:|
| Identity and privileged access modernization | $10,500 |
| Secure patient communications | $4,000 |
| Backup protection and validated recovery | $6,000 |
| Vendor contractual assurance | $2,500 |
| **Total** | **$23,000** |
| **Unallocated budget** | **$2,000** |

**Why fund it:** Protect patient information and continuity of care across all three clinics while addressing regulatory assurance and reducing dependency on a single privileged contractor. Coordinating these workstreams under one program enables accountable ownership, sequenced changes, and evidence-based verification instead of disconnected purchases.

**Execution and assurance:** Immediately initiate low-cost containment and compliance corrections; do not defer them until next year's funding. Prioritize review and restriction of excessive privileges, individual staff accounts and discontinuation of personal messaging for PHI. Verify the BAA and restore capability, secure the exposed backup media, and complete an updated risk assessment within 30–60 days. Operations owns business access decisions and business continuity risk; Compliance oversees PHI safeguards; IT carries out approved changes and recovery testing. Report progress through evidence of individual account coverage, privileged access review, approved messaging adoption, executed BAA verification, and successful restore testing.

**Budget and residual exposure:** $23,000 is a first-year planning estimate, not a vendor quote or guaranteed compliance outcome. Incremental licensing, recurring expenses, internal assessment time, and vendor capability must be validated before commitments. The $2,000 unallocated amount provides limited headroom; escalate material changes to management. Funding alone will not establish compliance or eliminate all risk; verify control effectiveness and reassess residual risk after implementation.

## Deliverable 3 — DentaCloud Vendor Questionnaire

Request written responses, supporting evidence and pricing where applicable.

1. **BAA and contractual assurance (F01):** Can you provide our executed Business Associate Agreement, together with the contractual terms governing patient data export, return and deletion upon service termination?
   - **Purpose:** Validate HIPAA contractual assurance and address vendor dependency and business continuity.
2. **Identity and access management (F02):** Can you provide documentation and an itemized quote for individual user accounts, role-based access control, MFA and user provisioning/deprovisioning for up to 45 staff across three clinics?
   - **Purpose:** Validate proposed IAM controls and the $5,000 implementation estimate against additional licensing requirements.
3. **Secure patient communications (F03):** What secure patient messaging and diagnostic-image sharing capabilities are available within DentaCloud, including access controls, retention policies and associated licensing costs? Please provide supporting documentation.
   - **Purpose:** Determine whether Brightline can eliminate personal WhatsApp use through existing DentaCloud functionality, potentially reducing the $4,000 remediation estimate.
4. **Backup and disaster recovery (F04; cloud component of F04 + F05):** Can you provide your backup policy, data retention periods, recovery time and recovery point objectives, evidence of recent successful restore testing, and the procedure for Brightline to independently validate recovery of its patient records? Please also describe your infrastructure redundancy (including warm-site or equivalent cloud failover arrangements where applicable), disaster recovery failover capabilities, emergency power arrangements and evidence of successful failover testing.
   - **Purpose:** Verify recoverability and operational resilience to protect continuity of care. Clinic-level power arrangements and the local USB backup remain Brightline's responsibility; no clinic power deficiency is assumed.
5. **Privileged access and audit logging (F06):** What controls does DentaCloud support for separate administrative accounts, least privilege, time-limited privileged access, MFA and audit logging? Please provide supporting documentation, sample redacted audit logs and associated licensing costs.
   - **Purpose:** Validate the technical feasibility and cost of restricting contractor privileges while maintaining operational continuity and individual accountability.

*Fictional training case for Control + Alt + Defend; not a production assessment.*
