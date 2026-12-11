# Week 10 — IAM: The Automation That Got It Wrong

**Organization:** Northwind Health (simulated case study)  
**Review Date:** December 7, 2026  
**Status:** Work in progress

## D1 — Case Assessment

| Case | Finding | Risk | Rationale | Immediate fix |
|---|---|---|---|---|
| 1 — Leah | Automation created a duplicate account instead of updating the existing identity following a name and email change. | **HIGH** | Two active accounts associated with one employee undermine identity accountability, access governance and audit traceability. Both accounts have recorded sign-in activity. | Verify account ownership, preserve and review sign-in logs, disable the duplicate account, and update the original account's name and email address after validating dependencies. |
| 2 — Dan | An outdated HR job code triggered incorrect RBAC provisioning, granting unauthorized Server-Admins membership upon rehire. | **HIGH** | Unauthorized administrative privileges violate least privilege and expose server infrastructure to unauthorized changes, data access and operational disruption. | Immediately revoke Server-Admins membership, invalidate affected sessions, review privileged activity, coordinate with HR to correct the job code and provision manager-approved password-reset permissions. |
| 3 — Omar | Scheduled account disablement failed to accommodate an immediate dismissal, leaving Omar with unauthorized access for 8 hours and 59 minutes. | **HIGH** | Continued access following dismissal exposed Northwind to potential data theft, destruction and retaliation. File logs confirm a 2.1 GB download following termination. | Verify account disablement across all systems, revoke active sessions and tokens, preserve audit logs, escalate to Security and investigate the scope and destination of the downloaded data. |
| 4 — Priya | The mover process added Finance entitlements without removing obsolete Billing entitlements, resulting in access creep and a separation of duties violation. | **HIGH** | The ability to create invoices and approve payments circumvents independent financial oversight, creating significant exposure to fraud, unauthorized payments and financial reporting errors. | Remove conflicting Billing entitlements, conduct a manager-approved access review, validate appropriate Finance permissions and review financial transactions since November 23. |
| 5 — Contractor | Contractor access was provisioned without a mandatory expiration date or scheduled access review, allowing access beyond the contractual engagement. | **HIGH** | Successful authentication after contract expiration indicates potential unauthorized access to Northwind resources. The extent of access and activity remains unknown. | Disable the account, revoke active sessions, preserve audit logs, confirm contract termination with Procurement and investigate activity following November 30. |
| 6 — Maria | Nothing. Automation operated according to established HR policy. | **LOW** | Account access was disabled while group memberships were retained in accordance with Northwind policy. No unusual activity was identified. | None required. |

**Summary:** Five of six sampled cases were rated High and one Low. These findings are limited to the sampled cases. Evidence of account activity or conflicting permissions does not by itself establish malicious intent or confirmed data exfiltration.

## D2 — Urgent Security Incidents and Freeze Exceptions

| Case | Possible incident | Escalation | Why urgent |
|---|---|---|---|
| 1 — Leah | **YES — Pending investigation.** Both accounts recorded sign-ins; validate ownership and usage. | Security/SOC, IAM, Billing manager. | Investigate immediately. Duplicate account remediation may be deferred until January only if legitimate usage is verified, interim safeguards are implemented and management accepts residual risk. Contain immediately if unauthorized activity is identified. |
| 2 — Dan | **YES — Pending investigation.** Unauthorized administrative privileges; review privileged activity since December 1. | IT manager, Security/SOC, IAM, HR. | Immediately revoke Server-Admins membership under an approved freeze exception and correct the HR job code. Defer automation redesign until January. |
| 3 — Omar | **YES — Confirmed unauthorized activity.** A 2.1 GB download occurred after dismissal; external transfer and breach status remain undetermined. | Security/SOC, IAM, HR, Legal, Privacy Officer, Billing data owner. | Highest priority: initiate incident response, preserve evidence, verify complete access revocation and investigate downloaded data. Authorize an emergency automation change for immediate dismissal, with expedited approval, testing and validation. |
| 4 — Priya | **YES — Potential unauthorized activity.** Confirmed separation of duties violation; no evidence of misuse or fraud. Review transactions since November 23. | Finance and Billing managers, IAM, Security/SOC, Internal Audit. | Immediately remove conflicting Billing permissions under an approved freeze exception. Defer mover automation redesign until January. |
| 5 — Contractor | **YES — Confirmed post-contract authentication.** Investigate the extent of unauthorized access and activity. | Security/SOC, IAM, Procurement, business sponsor, GRC; Legal and Privacy as warranted. | Immediately disable account, revoke sessions, investigate activity and reconcile all contractor accounts against active contracts. Defer permanent provisioning and expiration controls until January. |
| 6 — Maria | **NO.** Automation operated according to established HR policy. | None required. | No further action required. |

**Business rationale:** The production change freeze cannot justify continued unauthorized access or delay necessary incident response. Distinguish immediate containment and investigation from permanent automation improvements. Omar is the highest priority and the only case requiring an emergency automation change. Leah's conditional deferral is subject to investigation findings and documented risk acceptance; the D1 corrective action remains the intended end state.

## D3 — Root Causes

## D4 — Revised Lifecycle Rules

### Joiner and rehire

### Mover

### Leaver and immediate dismissal

### Contractor

### Leave of absence

## D5 — Message to HR (100 words maximum)

## Bonus — Employee ID vs. Email Address

Identify two problems in the case table that stable identity correlation would prevent or help prevent.
