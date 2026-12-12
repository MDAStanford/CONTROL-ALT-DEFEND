# Week 10 — GRC: Is It a Breach?

**Organization:** Northwind Health (simulated case study)  
**Review Date:** December 7, 2026  
**Status:** Work in progress

## D1 — Breach Determinations

### A — Stolen laptop

**Verdict: Need more facts**

Although the stolen laptop contained PHI belonging to 2,300 patients, device management records indicate that full-disk encryption was enabled at the last check-in. Under HIPAA's secured-PHI rule, the incident would not be reportable if the encryption meets government standards, was active at the time of theft and the encryption key was not compromised. Northwind must validate these conditions and determine whether the remote wipe was successful. Until verification is complete, Northwind should treat the incident as a suspected breach.

### B — Wrong clinic

**Verdict: Not reportable**

The spreadsheet contained identifiable PHI belonging to 38 Lakeside patients and was opened by an unauthorized recipient. However, the recipient was a healthcare practice manager who promptly reported the error, deleted the spreadsheet and provided written confirmation that no copy was retained. Based on the four-factor assessment, these circumstances support a low probability of compromise, subject to Legal's final determination. Northwind should document the assessment and notify Lakeside in accordance with its contractual obligations for suspected breaches.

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
| B | Dec 4 | Not reportable, subject to Legal | Dec 11 | Not required if Legal approves |
| C | Dec 7 | Reportable, subject to Legal | Dec 14 | Affected clinic |
| D | Dec 5 | Pending D2 review | | |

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

*Pending review.*

## D3 — Root Cause and Remediation

| Incident | Root cause | Proposed fix |
|---|---|---|
| A | | |
| B | | |
| C | | |
| D | | |

## D4 — Clinic Notice: Incident D (150 words maximum)

## D5 — CEO Briefing (100 words maximum)

## Bonus — Evidence Supporting or Undercutting the Engineer's Explanation

## Executive Dashboard

[Source dataset](data/GRC_Incident_Register.csv) · [Dashboard workspace](dashboards/README.md)
