# GRC: The Smart Reminders Launch

**Objective:** Review the privacy and security risks of an AI-powered appointment reminder feature and establish a defensible path to launch.

**Target launch:** January 15, 2027  
**Scope:** 400 clinics; approximately 1.2 million patients.

**Status:** Scenario response and conditional launch recommendation only; no production approval, implementation, or launch outcome is represented.

## D1: Data review

**Assignment:** Evaluate every export field for necessity and identify additional information that could improve prediction.

| Data element | Decision | Justification |
| --- | --- | --- |
| Patient name | REMOVE | Direct patient identification is unnecessary for prediction. |
| Date of birth | REMOVE | Predictive necessity has not been established. |
| Mobile number | REMOVE | Required for SMS delivery, not prediction. |
| Free-text clinical notes | REMOVE | No established predictive necessity. |
| Appointment time | REDUCE | General time windows preserve potential predictive value. |
| Clinic | REDUCE | Pseudonymous clinic IDs support location-specific attendance analysis. |
| Appointment type | REDUCE | Generalized categories reduce exposure of sensitive medical information. |
| Appointment date | REDUCE | Reduce to day-of-week and month or season to preserve calendar-based predictive value while minimizing exposure of exact appointment dates. |

### Additional predictive data

| Data element | Justification |
| --- | --- |
| Historical no-show rate | Identifies previous attendance patterns. |
| Cancellation history | Distinguishes cancellations from missed appointments. |
| Pseudonymous provider ID | Identifies provider-specific attendance patterns. |
| Booking lead time | Identifies correlations between scheduling intervals and no-shows. |

A pseudonymous appointment ID is required to match returned scores to internal appointment records, rather than as a predictive variable.

All retained and proposed predictive variables are subject to demonstrated necessity and predictive value. Pseudonymization alone does not establish HIPAA-compliant de-identification.

## D2: Top five risks

| Priority | Risk statement | Rating |
| --- | --- | --- |
| 1 | Sharing patient PHI with PredictAI without an executed BAA exposes Northwind to unauthorized disclosure, HIPAA noncompliance and contractual liability. | HIGH |
| 2 | PredictAI's standard terms permitting 24-month retention of patient PHI for model improvement conflict with Northwind's existing purpose limitations, creating risks of unauthorized secondary use, contractual violations and increased breach exposure. | HIGH |
| 3 | Including sensitive medical information in SMS reminders exposes patient PHI to unauthorized viewing, potentially resulting in privacy violations and loss of patient trust. | HIGH |
| 4 | International support access to patient PHI without verified safeguards creates a risk of unauthorized disclosure and potential contractual violations. | MEDIUM |
| 5 | Commercializing patient risk scores without adequate purpose restrictions and authorization creates a risk of contractual violations, patient stigmatization, discriminatory treatment and reputational damage. | MEDIUM |

## D3: Launch conditions

### Must be true before January 15

| # | Condition | Requirement |
| --- | --- | --- |
| 1 | Contractual safeguards | Execute a BAA with PredictAI before transferring PHI. |
| 2 | Data retention and usage | Establish justified retention limits, deletion requirements and prohibit unauthorized model training. |
| 3 | SMS privacy | Remove sensitive medical information from reminders and verify patient SMS opt-in/opt-out preferences. |
| 4 | Data minimization | Implement D1 data minimization recommendations (removing direct identifiers and free-text notes and reducing appointment and clinic details) before transferring patient data. |
| 5 | Vendor security and international access | Verify security controls, access restrictions and compliance with applicable geographic contractual requirements. |
| 6 | Purpose limitation | Prohibit unauthorized commercial use of patient risk scores. |
| 7 | Model validation | Validate predictive accuracy, reliability and potential bias before deployment. |

### Can follow within 90 days

| # | Condition | Requirement |
| --- | --- | --- |
| 8 | Ongoing assurance and monitoring | Review model performance, validate continued control effectiveness and establish a documented timeline for SOC 2 Type II assurance. |

## D4: Vendor evidence requests

| # | Area | Evidence-based question |
| --- | --- | --- |
| 1 | Contractual safeguards | Can you provide your proposed BAA, SLA and recent incident response test records demonstrating your ability to meet contractual security, breach notification and recovery obligations? |
| 2 | Data retention and model training | Can you provide your data retention policy, deletion logs, backup retention and deletion records, and model-training documentation demonstrating how patient data is used, retained, deleted and excluded from unauthorized model training? |
| 3 | International access | Can you provide data residency documentation, an access control matrix, recent geographic access logs and access restriction configurations demonstrating that patient data is accessed only by authorized personnel from permitted locations? |
| 4 | Vendor security assurance | Can you provide your existing SOC 2 Type I report, recent penetration test results, vulnerability scan results, evidence of remediation for identified security findings, and documented SOC 2 Type II audit engagement and timeline? |
| 5 | Predictive model validation | Can you provide model accuracy testing results, predictive variable analysis, false-positive and false-negative rates, bias assessments and ongoing model performance records demonstrating the model's accuracy, reliability and fairness? |

## D5: Note to the Head of Product

**Decision: GO WITH CONDITIONS**

GRC supports the January 15 launch of Smart Reminders, provided all mandatory pre-launch conditions are satisfied and verified before production deployment.

We recognize the potential value to clinics and patients through improved appointment attendance and operational efficiency.

Before launch, we must address outstanding contractual obligations, data retention and usage, patient privacy, vendor security, international access safeguards, purpose limitation and predictive model validation.

GRC will collaborate with Product, Legal and PredictAI to satisfy these requirements and support the proposed launch date.

Our objective is to enable a successful launch while protecting patient information, maintaining regulatory compliance and preserving customer trust.

## Bonus: Secondary commercial use

**Concern:** Marketing's proposal labels individual patients as unreliable based on predictive scores, potentially damaging their reputations and influencing future healthcare decisions. Missed appointments may reflect socioeconomic circumstances, accessibility barriers or shortcomings of the healthcare provider rather than patient reliability.

**Recommendation:** Reject the individual patient labeling proposal but support an alternative commercial offering using aggregated, non-identifying appointment attendance analytics, subject to appropriate authorization.

Potential reporting metrics include:

- Appointment attendance trends by clinic.
- No-show rates by appointment type.
- Attendance patterns by day and time.
- Reminder effectiveness.
- Provider-level attendance trends (apply minimum cohort thresholds and suppress small cells across all reported metrics to reduce re-identification risk).

**Business value:** Generate additional revenue by helping clinics identify operational shortcomings, improve appointment attendance and allocate resources more effectively without stigmatizing individual patients.

---

*Fictional training scenario; not a production assessment. This is an independent scenario response, not a reproduction of the original challenge.*
