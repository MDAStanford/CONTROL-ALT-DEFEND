# Week 11 — GRC Capstone: Are We OK?

**Organization:** Brightline Dental (fictional US dental group)  
**Scope:** 3 clinics, 45 staff; HIPAA-regulated patient information  
**Role:** GRC Analyst  
**Assessment date:** December 19, 2026  
**Available funding:** $25,000  
**Status:** Assessment complete — five prioritized risks, board summary, vendor questionnaire and risk exposure visualization completed; two-page submission prepared and verified.

## Scenario

As Brightline Dental's first GRC analyst, evaluate the findings from the first two weeks and brief the owner and board in January. Answer two questions: "Are we OK?" and "What is the one initiative we should fund next year?"

## Executive Risk Overview — Current Risk Exposure

![Brightline Dental current risk exposure: three critical risks (R02, R03 and R05) and two high risks (R01 and R04)](assets/risk-heat-map.png)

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

## D1 — Top Five Risk Register

Five prioritized risk entries; F04 and F05 are consolidated, and F07 is addressed as a separate governance action. Risk score = likelihood × impact, each rated 1–5. Qualitative planning estimates for the coming year, subject to validation. Proposed severity bands: Low 1–4; Medium 5–9; High 10–15; Critical 16–25. Scores represent adverse-event exposure under current controls, not the probability that a confirmed finding exists.

| Risk ID | Finding(s) | Business risk | Likelihood | Impact | Score | Owner | Treatment | Rough cost |
|---|---|---|---:|---:|---:|---|---|---:|
| R03 | F03 | Personal WhatsApp use exposes PHI to unauthorized disclosure, uncontrolled retention and limited incident investigation. | 4 | 5 | 20 | Compliance/Privacy Officer | Mitigate: stop personal WhatsApp use; implement approved secure messaging, policy and staff training; assess past exposure. | $4,000 (year 1) |
| R05 | F06 | Unrestricted contractor administrative access and inadequate contractual safeguards expose Brightline to PHI compromise, unauthorized changes and operational dependency. | 4 | 5 | 20 | Operations Manager | Mitigate: least privilege, separate admin accounts, MFA, time-limited privileges, logging, emergency access and contractual security clauses. | $5,500 |
| R02 | F02 | Shared credentials undermine accountability, increasing exposure to unauthorized PHI access, ineffective offboarding and unreliable incident investigations. | 4 | 4 | 16 | Clinic Operations Manager | Mitigate: individual accounts, RBAC, MFA and formal access lifecycle procedures; IT implements with Compliance oversight. | $5,000 |
| R01 | F01 | Potential HIPAA noncompliance and inadequate vendor contractual assurance for PHI, with regulatory, financial and continuity exposure. | 3 | 5 | 15 | Compliance/Privacy Officer | Mitigate: immediately locate and validate the BAA or execute a new one; business owner approves contract. | $2,500 |
| R04 | F04, F05 | Inadequately protected backups and untested recovery expose Brightline to data loss, unauthorized PHI disclosure and prolonged interruption of clinical operations. | 3 | 4 | 12 | Operations Manager | Mitigate: secure and encrypt local backups, establish protected off-site backups, validate DentaCloud recovery capabilities and periodically test restores. | $6,000 (year 1) |

### F01 — Assessment rationale

- Likelihood 3 (Possible): inability to locate the BAA is confirmed; absence of an executed agreement and resulting adverse events are not confirmed.
- Impact 5 (Severe): significant regulatory and financial exposure, with potential patient-care disruption if broader vendor contractual uncertainty compromises continued access to patient records. A missing BAA does not by itself establish service disruption.
- Score 15/25 (High under the proposed scale).
- Cost: $2,500 market-based allowance for external legal review, drafting or negotiation, including contingency; not a quote. Actual incremental expense may be lower if an existing agreement is located. Published pricing benchmarks: [General Legal BAA services](https://general.legal/services/hipaa-baas), [commercial legal service pricing](https://reco.legal/pricing).

### F02 — Assessment rationale

- Likelihood 4 (Likely): shared credentials are an ongoing practice at all three clinics; misuse or unauthorized access is not confirmed.
- Impact 4 (Major): loss of accountability, potentially unauthorized PHI access and impaired investigation or offboarding.
- Score 16/25 (Critical under the proposed scale).
- Operations owns business access decisions; IT implements approved controls and Compliance monitors effectiveness.
- Cost: estimated 32 hours at $125/hour ($4,000) plus $1,000 contingency for configuration, provisioning, documentation, training and testing. One-time implementation allowance assumes required features are included in the current subscription; incremental recurring licensing remains unverified. Benchmark: [Clutch IT services pricing](https://clutch.co/it-services/msp/pricing). Estimated hours are planning assumptions, not a quote.
- Vendor validation: availability and incremental licensing costs of individual identities, RBAC and MFA.

### F03 — Assessment rationale

- Likelihood 4 (Likely): recurring patient communications through personal accounts across an unmanaged channel create persistent exposure to misdirection, uncontrolled retention or device compromise; an unauthorized disclosure has not been established. Rating increased during final consistency review.
- Impact 5 (Severe): credible severe PHI exposure scenario affecting sensitive X-rays, patient trust and regulatory exposure; not a confirmed breach.
- Score 20/25 (Critical under the proposed scale).
- Compliance/Privacy Officer owns the risk; Operations enforces approved practices; IT implements controls. DentaCloud is not presumed responsible for employee use of personal messaging.
- Cost: $4,000 first-year allowance: six assumed authorized users (two front-desk/reception staff per clinic responsible for patient communications) × $24/month × 12 = $1,728; $1,000 configuration/testing; $1,000 policy/training; $272 contingency. Recurring base licensing $1,728/year before fees and taxes; seat count, secure imaging exchange, existing DentaCloud features, BAA and final pricing must be validated. Benchmark: [Spruce Health published plans](https://sprucehealth.com/plans). Use approved secure messaging rather than ordinary SMS for sensitive images.
- Review prior communications for potential unauthorized disclosures, preserve relevant evidence and use an approved interim patient communication workflow.

### F04 + F05 — Assessment rationale

- Both findings are consolidated as a single backup protection and recovery risk while retaining traceability.
- Likelihood 3 (Possible): controls are deficient or unverified; loss, theft and recovery failure are not established.
- Impact 4 (Major): significant clinic disruption, potential data loss or PHI disclosure; catastrophic or permanent loss is not assumed.
- Score 12/25 (High under the proposed scale).
- Operations Manager owns the combined backup protection and recovery risk and defines acceptable downtime and data loss; IT executes backup safeguards and recovery testing; Compliance/Privacy Officer verifies PHI protection requirements; DentaCloud provides cloud recovery evidence.
- Immediately physically secure the USB backup; maintain recoverability until a validated replacement exists. Verify encryption, access restrictions, protected off-site copies and recovery objectives; document restore results periodically.
- Cost: $6,000 first-year estimate: $1,000 local hardware, $500 cloud storage, $500 backup software, $2,000 configuration/initial restore tests, $1,500 recovery procedures/periodic testing, $500 contingency. Cloud and software allowances recur; ongoing testing labor also needs funding. Sizing, retention, compatibility, BAA and final costs remain subject to validation. Cloud benchmark: [Backblaze B2 pricing](https://www.backblaze.com/cloud-storage/pricing) and [BAA eligibility](https://www.backblaze.com/cloud-storage/compliance); other line items are preliminary planning allowances.

### F06 — Assessment rationale

- Likelihood 4 (Likely): concentrated unrestricted administrative access and absent security clauses increase exposure to human error, credential compromise or misuse; no malicious activity is established.
- Impact 5 (Severe): privileged access creates an organization-wide potential blast radius, including PHI and clinic operations.
- Score 20/25 (Critical under the proposed scale).
- Operations owns business access authorization; business owner approves contract changes; Compliance defines safeguards; IT implements approved controls under independent oversight. Contractor cannot approve their own access.
- Immediately review and restrict unnecessary privileges through controlled changes that preserve service continuity; maintain independent emergency administrative access.
- Cost: $5,500 one-time planning allowance: $1,000 access assessment, $1,500 admin/MFA/logging configuration, $1,000 access approvals/emergency access/testing, $1,500 contract/legal review, $500 contingency. Assumes 28 IT hours at $125/hour and existing tooling; incremental PAM licensing and ongoing administration remain unverified. IT and legal benchmarks are cited above.

**Current estimated first-year treatment total:** $23,000; $2,000 nominal headroom before unverified incremental license costs. This is a planning total, not approved spending or a binding quote. F07 is addressed separately below; the coordinated remediation program is the selected funding recommendation.

### F07 — Governance action (outside top five)

The last risk assessment was conducted in 2023. A stale assessment can leave emerging threats, control changes and compliance gaps unidentified. Important but lower immediate urgency than the five identified operational and privacy risks; no evidence of an incident solely from the assessment date.

- Owner: Compliance/Privacy Officer.
- Treatment: complete a comprehensive, documented risk assessment within 30–60 days; establish a recurring review cadence and reassess following significant changes.
- Cost: perform internally where feasible; incremental external expense not yet estimated, and internal staff time is not free.
- This initial two-week assessment is a starting point, not a substitute for a comprehensive assessment.

## D2 — Executive Board Summary

**We are not OK today, but we can get there.** Our current security and compliance deficiencies expose Brightline to patient privacy violations, operational disruption and regulatory consequences. With a targeted $23,000 remediation program, we can materially reduce these risks and strengthen our ability to deliver uninterrupted patient care.

**Funding recommendation:** Approve one coordinated security and compliance remediation program, with privileged access modernization and secure patient communications as immediate priorities, followed by the remaining coordinated workstreams. Three of the five assessed risks are critical: unrestricted contractor access (20/25), personal patient messaging (20/25) and shared credentials (16/25). Two are high: vendor contractual assurance (15/25) and backup protection/recovery (12/25). These are assessed exposures, not confirmed breaches.

**The ONE capability to fund first: Identity and Access Management (IAM) — $10,500.**

- Individual accounts, RBAC, MFA and access lifecycle management (R02): $5,000.
- Privileged access modernization and contractor safeguards (R05): $5,500.

> For 42% of the available budget, successful implementation is projected to reduce the number of critical risks from three to one (67% reduction by count). Other immediate containment and required compliance corrections must proceed.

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

## D3 — DentaCloud Vendor Questionnaire

Five questions approved by the analyst. Request written responses, supporting evidence and pricing where applicable; no vendor capabilities or responses are assumed.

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

## Supplemental Analysis — Projected Residual Risk

Analyst-approved qualitative targets conditional on successful implementation and effectiveness testing. Impact remains unchanged; projected likelihood reflects expected prevention and assurance improvements, not measured incident probabilities.

| Risk | Current L | Current I | Current score | Target L | Target I | Target score | Target severity |
|---|---:|---:|---:|---:|---:|---:|---|
| R05 / F06 — Contractor privileges | 4 | 5 | 20 | 2 | 5 | 10 | High |
| R03 / F03 — Personal WhatsApp | 4 | 5 | 20 | 2 | 5 | 10 | High |
| R02 / F02 — Shared credentials | 4 | 4 | 16 | 2 | 4 | 8 | Medium |
| R01 / F01 — Missing BAA | 3 | 5 | 15 | 1 | 5 | 5 | Medium |
| R04 / F04 + F05 — Backup and recovery | 3 | 4 | 12 | 2 | 4 | 8 | Medium |

Current: 3 critical and 2 high. Projected: 0 critical, 2 high and 3 medium. Targets are conditional; management must reassess and determine acceptance of remaining exposure after validating controls. The ordinal scores are not financial-loss estimates or measured probabilities.

## Supplemental Portfolio Material — Google Sheets

The [Google Sheets risk register and heat map](https://docs.google.com/spreadsheets/d/1FQfXcsOPgnStiKk6kcYmVGcsj4ynP2QcBqimx8Yjf2s/edit) provide the working data and formula-driven risk exposure report (access subject to existing sharing permissions). The embedded image above is a static snapshot for portfolio readers. The heat map is the sole supplemental visualization; no additional reports are required. Residual risk targets are approved for planning; control implementation and validation remain pending.

## Submission

The official two-page assessment is prepared separately for blind marking: a concise top-five risk register and five vendor questions on page one, with the board summary on page two. The rendered PDF has been checked for page count, readability and the direct answer to “Are we OK?” within the first three lines of the board summary. Detailed rationales, residual risk analysis, pricing benchmarks and the Google Sheets risk register and heat map are supplemental portfolio materials.

*Fictional training case for Control + Alt + Defend; not a production assessment.*
