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

The failures are not six independent mistakes. They expose weaknesses in **identity correlation, authoritative HR data, lifecycle event handling, entitlement reconciliation and access-expiration controls**. These are proposed root causes based on the case evidence; the specific integration defects require technical validation.

| Case | Likely root cause | Failed control | Required validation |
|---|---|---|---|
| 1 — Leah | The update workflow appears to use a mutable attribute (name/email) rather than a persistent person identifier to match an existing identity. | Unique identity correlation and duplicate-account detection. | Compare HR employee ID, directory object IDs, provisioning mappings and both accounts' sign-in histories. |
| 2 — Dan | An obsolete HR job code was treated as authoritative when the rehire workflow assigned a privileged RBAC group. | HR-data validation, least-privilege role mapping and privileged-access approval. | Trace the job-code source, RBAC rule, approval history and actual privileged actions. |
| 3 — Omar | The leaver workflow relied on scheduled processing instead of a time-sensitive dismissal event. | Immediate termination trigger, session revocation and deprovisioning verification. | Examine event timestamps, queue and automation execution records, account status and download logs. |
| 4 — Priya | The mover process granted new access but did not recalculate and remove access inherited from the former position. | Role reconciliation, separation-of-duties (SoD) checks and periodic access review. | Review old/new role assignments, entitlements, SoD rules and financial transactions. |
| 5 — Contractor | The joiner process permitted a nonemployee account without a mandatory end date, owner or enforced expiration review. | Time-bound third-party access and contract-to-identity reconciliation. | Compare contract dates, account sponsorship, extension records and post-expiration sign-ins. |
| 6 — Maria | No failure evidenced: the leave workflow disabled access and retained entitlements under policy. | No failed control identified. | Confirm the leave status, HR authorization and return-to-work process; do not treat retained memberships alone as a violation. |

**Systemic finding:** Automation can execute exactly as configured and still produce unsafe outcomes when source data or business rules are wrong. A successful provisioning job is not proof of authorized access. Controls must test the **resulting identity, privileges and access state**, not just whether the workflow ran.

## D4 — Revised Lifecycle Rules

### Joiner and rehire

1. Use a **stable, non-reassignable HR employee ID** as the primary person-correlation key. Treat email, display name and job title as changeable attributes, not identity keys.
2. Before creating an account, match against active, inactive and historical identities. Flag ambiguous matches for IAM review; never silently create a second identity.
3. Validate department, manager, employment status, job code and effective date against HR's authoritative record. Reject or quarantine incomplete and conflicting records.
4. Provision a least-privilege baseline using approved role mappings; require explicit application-owner approval for nonstandard access. Administrative groups such as **Server-Admins** require separate privileged-access approval, preferably eligible/time-bound access instead of standing membership.
5. For rehires, review historical access and restore only what the **current** approved role requires. Do not automatically reinstate old privileged group memberships.
6. Record the event, source attributes, approval, provisioning outcome and post-change entitlement reconciliation as auditable evidence.

### Mover

1. On an HR-approved role change, compute the **target access state** from the new role instead of simply appending new entitlements.
2. Remove obsolete role-based access and assess any separately approved exceptions, then grant approved new access in the required sequence.
3. Run SoD checks **before** enabling the new access. Block or escalate combinations such as invoice creation plus payment approval.
4. Require the receiving manager and relevant application/data owners to validate access and document justified exceptions with an owner, end date and compensating controls.
5. Reconcile actual memberships against the approved target state after the change; generate a ticket for any failed removal or excess access.

### Leaver and immediate dismissal

1. Distinguish planned departures from **immediate involuntary dismissals**. Planned exits may use a validated effective-time schedule; immediate dismissals require a priority HR-to-IAM event, not the normal batch queue.
2. Upon the authorized immediate-dismissal event, disable all relevant accounts, revoke sessions and refresh tokens, and terminate applicable remote, privileged and application access without waiting for the next scheduled job.
3. Require a completion acknowledgment and independent verification across connected systems. Alert Security and IAM immediately if any target system fails or the event is delayed.
4. Preserve audit and access records per retention and legal-hold requirements. Investigate material post-termination activity and notify Legal/Privacy if the facts warrant.
5. Treat the Omar defect as an **emergency change** during the freeze: implement a controlled immediate-dismissal path with expedited approval, testing, rollback and post-change review.

### Contractor

1. Require a named sponsor, approved business purpose, least-privilege role, start date and **mandatory expiration date** tied to the verified contract or approved work order.
2. Enforce automatic access disablement at expiration unless Procurement and the sponsor approve a documented extension **before** expiry.
3. Review contractor access periodically and at contract milestones; reconcile identities against the current contractor roster.
4. On contract end or sponsorship withdrawal, revoke sessions and access, verify removal, preserve appropriate logs and investigate any subsequent authentication.
5. During the freeze, immediately contain the affected contractor account and reconcile active contractors. Implement durable expiration enforcement and provisioning-rule changes through the January change process.

### Leave of absence

1. HR must explicitly designate leave status and effective dates; the IAM workflow disables sign-in and sessions in accordance with approved leave policy.
2. Retain group memberships **only if policy permits** and there is no specific security, legal or business reason to remove them. Retention does not mean the user can authenticate.
3. Require HR authorization before restoring access on return; verify current role, manager and entitlements before re-enabling the account.
4. Maintain leave-event and reactivation audit records. Maria's case requires **no corrective action** on the evidence provided.

**Governance and change-freeze decision:** Containment, incident investigation and individual entitlement corrections should occur now through approved security/change channels. Only the Omar emergency automation fix requires immediate production rule modification. Structural redesigns for matching, rehire RBAC, mover reconciliation and contractor expiration should be prioritized for January, with interim safeguards and documented ownership. Leah's duplicate-account remediation is conditional on validation, compensating controls and explicit acceptance of any deferred risk.

**Validation metrics:** Track duplicate identities detected; privileged memberships lacking approval; time from immediate termination to verified revocation; mover SoD conflicts and failed removals; contractors past expiration; and unsuccessful lifecycle events. Assign owners and review exceptions to closure. Do not claim improved rates before implementation and measurement.

## D5 — Message to HR (100 words maximum)

> The IAM review found five high-risk lifecycle exceptions, primarily involving identity matching, outdated HR job data, delayed termination, access accumulation and contractor expiration. Please partner with IAM to validate unique employee IDs, job codes, effective dates, manager approvals and contract end dates. Security is handling immediate exposure, including the post-dismissal download and unauthorized privileged access. We recommend a priority notification process for immediate dismissals, plus verified access reconciliation after every role change. Maria's leave was processed according to policy and requires no correction. We can schedule permanent workflow improvements for January while documenting interim controls.

## Bonus — Employee ID vs. Email Address

A **persistent employee ID** identifies the person across name, email, department and employment-status changes. An email address can change or potentially be reassigned; it is unsuitable as the sole immutable correlation key.

1. **Leah — Duplicate identity:** A changed name/email should have updated the directory identity linked to her employee ID. Matching on email can fail and create a new account, fragmenting access history and accountability. Stable correlation would directly help prevent the duplicate, although the provisioning workflow must enforce it.
2. **Dan — Rehire with stale attributes:** Linking the returning worker to the existing employee ID would support retrieval of the correct person record and a **fresh HR role validation** rather than trusting an old record or treating the rehire as a brand-new person. This reduces stale-attribute risk; employee ID alone **does not** correct a wrong job code or prevent excessive RBAC grants. Explicit job-code validation and privileged-access approvals remain essential.

**Key distinction:** Identity correlation answers **“Who is this person?”** Authorization controls answer **“What should this person be allowed to do?”** Both must be correct.
