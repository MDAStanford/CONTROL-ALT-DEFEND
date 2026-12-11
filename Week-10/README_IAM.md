# Week 10 — IAM: The Automation That Got It Wrong

**Organization:** Northwind Health (simulated case study)  
**Review Date:** December 7, 2026  
**Status:** Complete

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

| Case | Possible security incident? | Escalation | Why urgent |
|---|---|---|---|
| 1 — Leah | **YES — Pending investigation.** Both accounts recorded sign-ins; validate ownership and usage. | Security/SOC, IAM, Billing manager. | Investigate immediately. Verify ownership and legitimate use of both accounts, review permissions and remove unnecessary access, monitor both accounts for unusual activity, and assign an accountable remediation owner and January deadline. Defer duplicate-account remediation only if these interim safeguards are implemented and management accepts residual risk. Contain immediately if unauthorized activity is identified. |
| 2 — Dan | **YES — Pending investigation.** Unauthorized administrative privileges; review privileged activity since December 1. | IT manager, Security/SOC, IAM, HR. | Immediately revoke Server-Admins membership under an approved freeze exception and correct the HR job code. Defer automation redesign until January. |
| 3 — Omar | **YES — Confirmed unauthorized activity.** A 2.1 GB download occurred after dismissal; external transfer and breach status remain undetermined. | Security/SOC, IAM, HR, Legal, Privacy Officer, Billing data owner. | Highest priority: initiate incident response, preserve evidence, verify complete access revocation and investigate downloaded data. Authorize an emergency automation change for immediate dismissal, with expedited approval, testing and validation. |
| 4 — Priya | **YES — Potential unauthorized activity.** Confirmed separation of duties violation; no evidence of misuse or fraud. Review transactions since November 23. | Finance and Billing managers, IAM, Security/SOC, Internal Audit. | Immediately remove conflicting Billing permissions under an approved freeze exception. Defer mover automation redesign until January. |
| 5 — Contractor | **YES — Confirmed post-contract authentication.** Investigate the extent of unauthorized access and activity. | Security/SOC, IAM, Procurement, business sponsor, GRC; Legal and Privacy as warranted. | Immediately disable account, revoke sessions, investigate activity and reconcile all contractor accounts against active contracts. Defer permanent provisioning and expiration controls until January. |
| 6 — Maria | **NO.** Automation operated according to established HR policy. | None required. | No further action required. |

**Business rationale:** The production change freeze cannot justify continued unauthorized access or delay necessary incident response. Distinguish immediate containment and investigation from permanent automation improvements. Omar is the highest priority and the only case requiring an emergency automation change. Leah's conditional deferral is subject to investigation findings and documented risk acceptance; the D1 corrective action remains the intended end state.

## D3 — Root Causes

The following assessments distinguish observed control failures from suspected underlying causes. Validation is required before assigning definitive root causes.

| Case | Proposed root cause | Validation required |
|---|---|---|
| 1 — Leah | Incorrect automation logic combined with inadequate duplicate-account validation allowed a second active identity to be created following an employee name change. | Review automation logic and identity-matching criteria to confirm the underlying technical cause. |
| 2 — Dan | Outdated HR job data, inadequate rehire validation and ineffective privileged-access approval controls resulted in unauthorized administrative access. | Review HR job-code records, rehire procedures and privileged-access approval records to determine whether controls were absent, inadequate or bypassed. |
| 3 — Omar | Inadequate automation logic for immediate dismissals, potentially compounded by ineffective HR-to-IAM priority notification procedures, resulted in unauthorized access for 8 hours and 59 minutes following termination. | Review HR notification records, event timestamps and automation logic to determine whether the failure originated with communication, automation or both. |
| 4 — Priya | Inadequate mover automation logic, ineffective separation-of-duties validation and inadequate post-provisioning review allowed obsolete Billing permissions to coexist with newly assigned Finance permissions. | Review mover automation rules, SoD policies and post-provisioning access review records. |
| 5 — Contractor | Inadequate provisioning and deprovisioning controls, potentially compounded by insufficient account ownership and ineffective Procurement-to-IAM communication, allowed contractor access to remain active beyond the authorized contractual engagement. | Review contractor sponsorship records, contract expiration dates, Procurement notifications and IAM lifecycle automation rules. |
| 6 — Maria | None identified. Automation operated in accordance with established HR policy. No control failure or security incident was identified. | No corrective action required. |

## D4 — Revised Lifecycle Rules

| Lifecycle | Mandatory controls |
|---|---|
| **Joiner and rehire** | Use permanent, non-reassignable employee IDs; prevent duplicate accounts; validate current HR data and rehire access; enforce least privilege and privileged-access approval; escalate conflicting records; verify and document provisioning outcomes. |
| **Mover** | Require HR-authorized transfers and manager approval; review existing access; remove obsolete permissions; enforce SoD before granting new access; verify resulting access. |
| **Leaver** | Validate termination dates and times; distinguish scheduled departures from immediate dismissals; require priority notification and immediate account and session revocation for dismissals; verify completion, escalate failures and preserve audit evidence. |
| **Contractor** | Require an accountable sponsor, approved least-privilege access and mandatory expiration dates; establish Procurement-to-IAM notifications for expirations, extensions and early terminations; automate account and session revocation unless an extension is authorized; conduct periodic access reviews. |
| **Leave of absence** | Require HR authorization; suspend access and revoke sessions; retain memberships according to policy; validate permissions before authorized reactivation; document changes. |

### Governance and change freeze

Address immediate security exposures now. Authorize the emergency automation change for immediate dismissals. Schedule remaining automation improvements for January, subject to documented interim controls, accountability and risk acceptance.

### Performance metrics

| Metric | Control objective |
|---|---|
| Duplicate identities | Identity integrity |
| Unapproved privileged access | Least privilege |
| Termination-to-revocation time | Timely deprovisioning |
| SoD conflicts and failed access removals | Financial integrity and access governance |
| Contractors past expiration | Third-party access governance |
| Failed lifecycle events | Automation reliability |

Assign metric owners and review exceptions to closure.

## D5 — Message to HR (100 words maximum)

Our IAM review identified five high-risk lifecycle control failures:

- Duplicate employee accounts following a name change.
- Unauthorized administrative privileges upon rehire.
- Delayed access revocation following dismissal.
- Conflicting permissions following an internal transfer.
- Continued contractor access following contract expiration.

We recommend addressing immediate security risks and collaborating with HR, IAM, Security and Procurement to develop a formal identity lifecycle governance framework as soon as possible.

We cannot eliminate every error, but standardized procedures, accountability, validation and monitoring can reduce their frequency and impact.

Please designate an HR representative by December 18 to coordinate interim controls and January governance planning.

## Bonus — Employee ID vs. Email Address

| Case | Benefit of permanent employee ID |
|---|---|
| Leah | Helps prevent duplicate identities caused by name or email changes when correctly enforced. |
| Dan | Supports accurate identity matching upon rehire. Current job-code validation remains necessary to prevent excessive privileges. |

**Conclusion:** Employee IDs establish identity. Authorization controls determine appropriate access. Both are essential.
