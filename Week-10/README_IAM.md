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
| 1 — Leah | **YES — Pending investigation.** Both accounts recorded sign-ins; validate ownership and usage. | Security/SOC, IAM, Billing manager. | Investigate immediately, preserve sign-in logs and verify account ownership and dependencies. Disable the duplicate account and update the original identity once verified; revoke duplicate-account sessions. Monitor both accounts until cleanup is complete. Defer only the permanent identity-matching rule redesign until January. |
| 2 — Dan | **YES — Pending investigation.** Unauthorized administrative privileges; review privileged activity since December 1. | IT manager, Security/SOC, IAM, HR. | Immediately revoke Server-Admins membership under an approved freeze exception and correct the HR job code. Defer automation redesign until January. |
| 3 — Omar | **YES — Confirmed unauthorized activity.** A 2.1 GB download occurred after dismissal; external transfer and breach status remain undetermined. | Security/SOC, IAM, HR, Legal, Privacy Officer, Billing data owner. | Highest priority: initiate incident response, preserve evidence, verify complete access revocation and investigate downloaded data. Authorize an emergency automation change for immediate dismissal, with expedited approval, testing and validation. |
| 4 — Priya | **YES — Potential unauthorized activity.** Confirmed separation of duties violation; no evidence of misuse or fraud. Review transactions since November 23. | Finance and Billing managers, IAM, Security/SOC, Internal Audit. | Immediately remove conflicting Billing permissions under an approved freeze exception. Defer mover automation redesign until January. |
| 5 — Contractor | **YES — Confirmed post-contract authentication.** Investigate the extent of unauthorized access and activity. | Security/SOC, IAM, Procurement, business sponsor, GRC; Legal and Privacy as warranted. | Immediately disable account, revoke sessions, investigate activity and reconcile all contractor accounts against active contracts. Defer permanent provisioning and expiration controls until January. |
| 6 — Maria | **NO.** Automation operated according to established HR policy. | None required. | No further action required. |

**Business rationale:** The production change freeze cannot justify continued unauthorized access or delay necessary incident response. Distinguish immediate containment and investigation from permanent automation improvements. Omar is the highest priority and the only case requiring an emergency automation change. Leah's account cleanup occurs this week once ownership and dependencies are verified; only the permanent rule redesign is deferred.

## D3 — Root Causes

Five systemic rule flaws are established by the scenario. Additional contributing process failures require validation.

| Systemic flaw | Affected case | Required correction |
|---|---|---|
| Email-based identity matching | #1 — Leah | Match by permanent employee ID and check for existing accounts. |
| Automatic access based on unvalidated job codes | #2 — Dan | Validate current roles on rehire and require separate administrative-access approval. |
| Fixed end-of-day termination schedule | #3 — Omar | Bypass scheduled processing for immediate dismissals. Verify HR notification timing separately. |
| Add-only department access rules | #4 — Priya | Remove obsolete access and check for conflicting duties before granting new permissions. |
| Optional contractor expiration dates | #5 — Contractor | Require expiration dates, automatic access removal and Procurement notifications. |

**#6 — Maria:** No rule failure; the automation followed approved leave policy.

## D4 — Revised Lifecycle Rules

| Lifecycle | Mandatory controls |
|---|---|
| **Joiner and rehire** | Use permanent HR employee IDs that are never reused; prevent duplicate accounts; validate current HR data and rehire access; enforce least privilege and privileged-access approval; escalate conflicting records; verify and document account and access changes. |
| **Mover** | Require HR-authorized transfers and manager approval; review existing access; remove obsolete permissions; prevent conflicting duties (such as creating invoices and approving payments) before granting new access; verify resulting access. |
| **Leaver** | Validate termination dates and times. For immediate dismissals, HR sends an urgent notification; IAM bypasses the 23:00 nightly sync and 23:59 disablement schedule, disables accounts immediately and revokes active sessions and tokens. Verify completion, escalate failures and preserve audit evidence. |
| **Contractor** | Require an accountable sponsor, approved least-privilege access and mandatory expiration dates; establish Procurement-to-IAM notifications for expirations, extensions and early terminations; automatically disable accounts and end active sessions at contract expiration unless an extension is authorized; conduct periodic access reviews. |
| **Leave of absence** | Require HR authorization; suspend access and revoke sessions; retain memberships according to policy; validate permissions before restoring access with HR approval; document changes. |

### Governance and change freeze

Address immediate security exposures now. Authorize the emergency automation change for immediate dismissals. Schedule remaining automation improvements for January, subject to documented interim controls, accountability and risk acceptance.

### Performance metrics

| Metric | Control objective |
|---|---|
| Duplicate identities | Identity integrity |
| Unapproved privileged access | Least privilege |
| Termination-to-revocation time | Timely access removal |
| Conflicting duties and failed access removals | Financial integrity and access governance |
| Contractors past expiration | Third-party access governance |
| Failed lifecycle events | Automation reliability |

Assign metric owners and review exceptions to closure.

## D5 — Message to HR (100 words maximum)

Our recent IAM review identified duplicate accounts, unauthorized administrative access and data downloads after dismissal.

We would appreciate HR's partnership in establishing a validated, timely notification process for employment changes. Confirming employee IDs, current job codes and effective dates, along with immediate dismissal notifications, would help us reduce errors and strengthen security.

Could you please confirm by December 18 whether HR can support this initiative?

Thank you for your collaboration.

## Bonus — Employee ID vs. Email Address

| Case | Benefit of permanent employee ID |
|---|---|
| #1 — Leah | Prevents a second account after a name or email change when the matching rule is correctly enforced. |
| #2 — Dan | Preserves identity continuity on rehire and prevents treating a returning employee as a different person. Current job-code validation and administrative-access approval are still required; employee ID alone would not prevent the excessive privileges observed. |

**Conclusion:** Employee IDs establish identity. Authorization controls determine appropriate access. Both are essential.
