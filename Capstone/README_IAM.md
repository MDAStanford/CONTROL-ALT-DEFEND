# IAM Capstone: Pre-Audit Access Review

**Organization:** Fictional 150-person company  
**Review date:** December 14, 2026  
**Status:** Assessment complete; proposed remediation

Containment actions described below are assumptions within this fictional exercise, not verified production changes.

## D1 — Ranked Account Findings

| Rank / Account | Finding | Risk and justification | Remediation | Owner |
|---|---|---|---|---|
| **1. d.grant** | Privileged account enabled after termination; sign-in recorded December 2. | **High:** Suspected security incident; potential unauthorized access and data exfiltration. | Immediately disable account, revoke sessions, preserve logs and initiate incident response. Investigate activity since termination. | IAM / InfoSec / HR |
| **2. svc-backup** | Domain Admin privileges; non-expiring password unchanged since 2019. | **High:** Domain-wide compromise possible due to Domain Admin privileges and stale credential. | Validate dependencies, enforce least privilege and establish credential rotation through approved change management. | IT Infrastructure / Backup Owner |
| **3. r.lee** | Legacy Finance and payment approval access after Sales transfer. | **High:** Excessive access and potential SoD conflict. | Validate and revoke legacy permissions, preserve Sales access and review payment approval activity since September. | Finance / Sales Managers / IAM |
| **4. c.ortiz** | Privileged contractor account without documented expiration. | **High:** Continued authorization unconfirmed; significant potential blast radius. | Validate contract status and approved privileges. Establish expiration date; escalate and suspend if authorization cannot be confirmed. | IT Manager / Contractor Sponsor / IAM |
| **5. reception-shared** | Four employees share credentials without MFA. | **Medium:** Lack of individual accountability and authentication protection. | Provision individual identities, assign shared resource permissions, enforce MFA, validate access and retire shared account. | Operations Manager / IAM |
| **6. t.moore** | MFA not enabled. | **Medium:** Exposure to credential compromise; limited apparent privileges. | Review sign-in logs, enforce MFA and document results. Contain and initiate incident response if suspicious activity is identified. Review Marketing's MFA coverage; expand if warranted. | Marketing Manager / IAM |
| **7. a.khan** | Payment approval role pending periodic recertification. | **Low:** Department-aligned access; authorization and SoD not yet verified. | Confirm business need, access duration and SoD. Evaluate time-limited access where appropriate. | Finance Manager / IAM |
| **8. m.singh** | No apparent deficiency. | **Low:** Account disabled during long-term leave. | Document review; confirm HR authorization before reactivation. | HR / IAM |
| **9. j.wu** | No apparent deficiency. | **Low:** Department-aligned access and MFA enabled. | Document review outcome. | IAM |

**Remediation timeline:** Contain #1 immediately. Address #2–6 before Christmas. Complete validation and documentation for #7–9 before the January audit handover. Document remediation evidence and disclose outstanding risks with assigned owners and deadlines.

## D2 — Manager Escalation

**Subject: Urgent IAM Finding — d.grant**

Our access review identified an enabled privileged account, `d.grant`, belonging to an employee who left the company on October 30. The account last recorded a sign-in on December 2.

Given its administrative and VPN privileges, my primary concern is potential unauthorized access to and exfiltration of sensitive company information.

In this scenario, the account has been disabled, active sessions revoked, and audit logs preserved under authorized emergency containment procedures. I am requesting approval today to proceed with a formal Information Security investigation of post-termination activity.

Given the additional deficiencies identified, I recommend a targeted company-wide access review before the January audit, with department head sign-off and documentation of remediation and outstanding risks.

## D3 — Service Account Due Diligence

| Question | Why it matters |
|---|---|
| What are the service account's required permissions and operational scope? | Enforce least privilege without disrupting authorized backup operations. |
| Which systems depend on the current credential, and how and when will the new password take effect? | Coordinate password rotation and synchronization to prevent authentication failures and business interruption. |

## D4 — JML Process Improvements

**Joiner:** Require approved, role-based access. Contractor accounts must have an enforced expiration date, with sponsor approval required for extensions. Service and shared accounts require a named owner, review date and expiration where applicable.

**Mover:** Review and revoke permissions no longer required before assigning new role-based access. Validate least privilege and SoD. Any necessary transitional access must be explicitly approved and time-limited.

**Leaver:** Establish formal offboarding procedures. The manager initiates the request, HR confirms the effective termination time, and IAM revokes access and validates completion. Retain evidence for audit.

*Proposed ownership roles require organizational confirmation. Emergency containment authority and completed containment actions are assumed for this fictional exercise. Potential unauthorized activity is not confirmed compromise.*
