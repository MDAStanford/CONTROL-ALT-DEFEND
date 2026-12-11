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
