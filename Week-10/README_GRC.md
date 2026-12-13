# Week 10 — GRC: Is It a Breach?

**Organization:** Northwind Health (simulated case study)  
**Review Date:** December 7, 2026  
**Status:** Case study complete; executive dashboard published

## Executive Dashboard | Privacy Risk & Breach Response

This interactive Tableau dashboard translates the Week 10 GRC assessment into executive-level reporting on patient records involved, breach determinations, contractual notification deadlines and remediation priorities.

[![Northwind Health — Week 10 Executive Dashboard](dashboards/Dashboard%201.png)](https://public.tableau.com/views/NorthwindHealthWeek10PrivacyRiskBreachResponse/Dashboard1)

**[View Interactive Tableau Dashboard](https://public.tableau.com/views/NorthwindHealthWeek10PrivacyRiskBreachResponse/Dashboard1)**

- 4 privacy incidents; 3,479 incident-associated patient records; 2 breach notifications recommended, subject to Legal.
- Incident D: 36.1% (412 of 1,140 patients) were covered by reports with recorded external access; the remaining 728 require continued investigation.

[Source dataset](data/GRC_Incident_Register.csv) · [Dashboard workspace](dashboards/README.md)

## D1 — Breach Determinations

### A — Stolen laptop

**Verdict: Need more facts**

Although the stolen laptop contained PHI belonging to 2,300 patients, device management records indicate that full-disk encryption was enabled at the last check-in. Under HIPAA's secured-PHI rule, the incident would not be reportable if the encryption meets government standards, was active at the time of theft and the encryption key was not compromised. Northwind must validate these conditions and determine whether the remote wipe was successful. Until verification is complete, Northwind should treat the incident as a suspected breach.

### B — Wrong clinic

**Verdict: Not reportable under HIPAA, subject to Legal; contractual notice required**

The spreadsheet contained identifiable PHI belonging to 38 Lakeside patients and was opened by an unauthorized recipient. However, the recipient was a healthcare practice manager who promptly reported the error, deleted the spreadsheet and provided written confirmation that no copy was retained. Based on the four-factor assessment, these circumstances support a low probability of compromise, subject to Legal's final determination. Northwind should document the assessment and notify Lakeside under the contractual suspected-breach requirement, which applies independently of the final HIPAA breach determination.

### C — Former partner

**Verdict: Reportable breach**

The engineer accessed his former partner's identifiable PHI six times without a documented business justification, violating the patient's right to privacy and the principle of authorized use. The access logs confirm repeated viewing of sensitive patient information. No evidence supports a good-faith exception or a low probability of compromise, and no mitigation has been documented. Northwind should notify the affected clinic and initiate a formal investigation, subject to Legal's final determination.

### D — Public report links

**Verdict: Reportable breach for 412 patients; need more facts for the remaining population**

The unauthenticated report-sharing feature exposed PHI belonging to 1,140 patients across three clinics for nine days. Four links covering 412 patients were accessed from unknown IP addresses, including search engine crawlers, and there is insufficient evidence to establish a low probability of compromise. Although the feature has been disabled and the remaining 13 links show no recorded external access, Northwind must conduct a comprehensive audit to validate log integrity, identify the full extent of exposure and investigate potential indexing or caching. Northwind should notify all three clinics under its contractual obligations without waiting for the audit to conclude.

Assess the four HIPAA risk factors or identify the applicable exception or secured-data rule. Legal makes the final determination.

## D2 — Notification Obligations

| Incident | Discovery | Verdict | Clinic notification deadline | Patient notification owner |
|---|---|---|---|---|
| A | Dec 3 | Need more facts | Dec 10 | Lakeside, if required |
| B | Dec 4 | Not reportable under HIPAA, subject to Legal; contractual notice required | Dec 11 | Not required if Legal approves |
| C | Dec 7 | Reportable, subject to Legal | Dec 14 | Affected clinic |
| D | Dec 5 | Reportable for 412 patients; more facts needed for remaining population | Dec 11 | Affected clinics |

### D2-A — Stolen laptop

| Item | Decision |
|---|---|
| Notification owner | Northwind |
| Recipient | Lakeside |
| Internal investigation deadline | Wednesday, December 9 |
| Contractual deadline | Thursday, December 10 |
| Strategy | Gather and validate evidence before issuing notice; if incomplete, issue preliminary notice by the contractual deadline. |
| Patient notification | Lakeside, if required following Legal's determination. |

### D2-B — Wrong clinic

| Item | Decision |
|---|---|
| Notification owner | Northwind |
| Formal notification recipient | Lakeside Clinic |
| Notification basis | Contractual suspected-breach notice, independent of the final HIPAA determination |
| Additional communication | Brookfield Clinic |
| Contractual deadline | Friday, December 11 |
| Recommended notification date | Monday, December 7 |
| Internal stakeholders | Privacy, Legal, Security and Billing |
| Patient notification | Not required if Legal approves the low-probability-of-compromise assessment |
| Closure requirements | Document evidence, obtain Legal's determination and confirm corrective action |

### D2-C — Former partner

| Item | Decision |
|---|---|
| Notification owner | Northwind |
| External recipient | Affected patient's clinic |
| Recommended notification date | Immediately — Monday, December 7 |
| Contractual deadline | Monday, December 14 |
| Internal stakeholders | HR, Privacy, Legal and Security |
| Patient notification | Affected clinic |
| Law enforcement | Legal to assess necessity |
| Immediate containment | Suspend engineer's access, revoke active sessions and preserve audit evidence |
| Additional consideration | Assess potential patient safety risks |

Contractual deadlines assume five business days after discovery, counting Monday through Friday. HIPAA business associate notification must occur without unreasonable delay and no later than 60 days after discovery; the shorter contractual deadline governs this case.

### D2-D — Public report links

| Item | Decision |
|---|---|
| Notification owner | Northwind |
| Internal stakeholders | Privacy, Legal, Security and Engineering |
| Clinics 1 and 2 | Breach notification |
| Clinic 3 | Preliminary suspected-breach notification |
| Recommended timing | Immediately |
| Contractual deadline | Friday, December 11 |
| Patient notification owner | Affected clinics |
| Initial patient notification scope | 412 patients, subject to Legal's determination |
| Investigation scope | All 17 report links covering 1,140 patients |
| Follow-up | Provide clinics with updates as investigation findings become available |

**Strategy:** Notify promptly, communicate transparently, investigate comprehensively and expand notification as warranted by the evidence.

## D3 — Root Cause and Remediation

### D3-A — Stolen laptop

**Root cause:** Local storage of sensitive patient information created unnecessary exposure when a company laptop was stolen.

**Corrective action:** Implement technically enforced restrictions on downloading and storing PHI on local endpoints, requiring employees to use approved secure storage environments, with controlled exceptions for legitimate business needs.

**Qualification:** Review existing SOPs and business requirements before implementation.

### D3-B — Wrong clinic

**Root cause:** Human error resulted in the disclosure of PHI, and existing outbound email controls did not prevent transmission to an unauthorized clinic.

**Corrective action:** Implement clinic-specific DLP policies that identify sensitive patient information and restrict transmission to authorized recipients based on clinic affiliation.

**Qualification:** Review existing DLP configurations and data classification capabilities before determining whether the control was absent, inadequate or misconfigured.

### D3-C — Former partner

**Root cause:** Insufficient access restrictions allowed a support engineer to access patient records without a documented business justification.

**Corrective action:** Implement ticket-based just-in-time (JIT) access requiring validated business justification, appropriate authorization, limited access scope and automatic expiration.

**Qualification:** Review existing IAM policies and application capabilities to determine whether the control was absent, inadequate or bypassed.

### D3-D — Public report links

**Root cause:** The report-sharing feature lacked authentication and authorization controls, allowing anyone possessing a report link to access PHI.

**Corrective action:** Redesign the report-sharing feature to require authenticated access with MFA, role-based authorization and clinic-specific data isolation. Validate authorization on every report request before restoring the feature.

**Qualification:** Engineering and Security must test and validate these controls before approving the feature for production.

## D4 — Clinic Notice: Incident D (150 words maximum)

**Subject: Data Breach Notification — Northwind Health**

Dear Clinic Leadership,

On December 5, Northwind identified unauthorized external access to reports containing protected health information belonging to patients at your clinic. The report-sharing feature allowed access through unauthenticated links for nine days. We are determining the number of affected patients at your clinic.

Northwind has contained the incident by disabling the affected report-sharing feature. A comprehensive audit is underway to determine the full extent of the exposure.

We will securely provide available details of affected patients within your clinic and request your assistance in validating patient records and coordinating patient notifications.

We will provide updates as additional findings become available.

Please direct questions to Northwind's Security team or Privacy Officer.

Thank you for your cooperation.

Northwind Health  
Governance, Risk and Compliance

## D5 — CEO Briefing (100 words maximum)

All four incidents warrant contractual suspected-breach notices. Incidents C (former partner) and D (public report links) warrant breach notification, subject to Legal's final determination. The stolen laptop requires further investigation, while the misdirected email presents a low probability of compromise.

The report-sharing vulnerability alone potentially exposed 1,140 patients, with evidence of external access to reports covering 412 patients.

Containment and investigation efforts are ongoing.

GRC recommends prioritizing remediation of the identified control weaknesses. We request executive approval to defer noncritical product development as necessary to provide Security and Engineering with sufficient capacity to complete remediation.

## Bonus — Evidence Supporting or Undercutting the Engineer's Explanation

| Stakeholder | Evidence requested |
|---|---|
| Billing | Evidence of an outstanding billing issue, address verification request or authorization. |
| IT Support | Support tickets, work assignments and documented business justification. |
| Security | Audit logs, access timestamps, information viewed and any record modifications. |
| HR | Job description, assigned duties and responsibilities, and any relevant conflict-of-interest disclosures or documented personal relationship with the patient, subject to applicable privacy safeguards. |
| Privacy | Policies governing authorized access to patient information. |
| Engineering manager | Confirmation of work assignments and authorized responsibilities. |

**Evidence supporting his explanation:** A documented billing request, authorized work assignment and access activity consistent with address verification.

**Evidence undermining his explanation:** No billing request, no authorized assignment, access outside his job responsibilities or repeated viewing of information unrelated to billing. Six accesses over three weeks without a support ticket warrant scrutiny against the claimed address-verification task. Any applicable conflict-of-interest disclosure or recusal requirements should also be reviewed; a personal relationship alone does not establish misconduct.

**Conclusion:** Northwind should independently validate the engineer's explanation before reaching a determination regarding employee misconduct. A legitimate billing issue alone does not establish that the engineer was authorized to access the patient's record.

