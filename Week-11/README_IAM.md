# Week 11 — IAM: The Sign-In Rules Nobody Checked

**Organization:** Northwind Health (simulated case study)  
**Scenario date:** December 21, 2026  
**Last updated:** December 26, 2026  
**Status:** Complete — all five deliverables and bonus.

## Deliverable 1 — Conditional Access gap assessment

The objective is to validate the claim that MFA is enforced everywhere and identify gaps without disrupting legitimate business operations. Ratings reflect the current evidence and remain subject to investigation. No compromise is presumed confirmed.

### CA-Exclusions account assessment

All 14 members are excluded from CA01 (MFA), CA04 (geographic controls) and CA05 (high-risk sign-in blocking).

| Account | Risk | Finding / rationale |
|---|---|---|
| breakglass-01 | Low concern | Legitimate emergency access exception; validate credential safeguards, monitoring and periodic testing. |
| breakglass-02 | Low concern | Legitimate second emergency access exception; same validation requirements. |
| svc-scanner | **HIGH** | Legacy authentication remains possible; the account was the only successful sign-in during a suspicious series of attempts (S2). |
| svc-legacyapp | **MEDIUM** | Legitimate billing function, but broad policy exclusions require validation of authentication and business necessity. |
| svc-teams-room-1 | **MEDIUM** | Legitimate meeting room function; continued need for all three policy exclusions has not been established. |
| svc-teams-room-2 | **MEDIUM** | Legitimate meeting room function; continued need for all three policy exclusions has not been established. |
| svc-backup365 | **MEDIUM** | Broad policy exclusions for a mailbox backup identity require validation of scope and authentication controls. |
| d.whitfield | **HIGH** | Temporary CEO travel exclusion remains in place after nine months; suspicious password-only sign-in conflicts with expected location (S1). |
| j.lee | **HIGH** | Successful password-only sign-in (S3) with broad policy exclusions; validate expected location, device, user recognition and the original MFA issue; escalate if compromise is indicated. |
| k.osei | **MEDIUM** | Validate employment, account status, recent activity and continued need for the MFA exception. No sign-in evidence supplied for this account. |
| p.ramos | **MEDIUM** | Validate employment, account status, recent activity and continued need for the MFA exception. No sign-in evidence supplied for this account. |
| c.nguyen-ext | **MEDIUM** | Disabled former contractor remains in the exclusions group; failed sign-in from suspicious vendor range (S6). Investigation priority is low because the account is disabled; validate full deprovisioning and remove stale access after preserving evidence. |
| test.user1 | **HIGH** | Enabled test identity with unverified owner and business need, password last changed in 2024 and broad policy exclusions. |
| test.user2 | **HIGH** | Same exposure as test.user1; owner and continuing business need must be established. |

**Account assessment complete:** 5 High, 7 Medium and 2 Low concern. The two emergency access exclusions are accepted in principle, not recorded as security findings in themselves. Service and device identities have legitimate functions but this does not establish a need for blanket policy exclusions. Containment of active employee accounts should be proportionate to evidence; do not automatically suspend employees without validation.

### Trusted locations

All three locations bypass MFA under CA01 and count as allowed under CA04.

| Named location / range | Risk | Finding / rationale |
|---|---|---|
| Corporate office — 192.0.2.0/27 | **HIGH** | Network location alone bypasses MFA; confirmed successful sign-in without MFA (S5). |
| Corporate VPN — 192.0.2.40 | **MEDIUM** | Dedicated VPN egress is a legitimate location, but MFA bypass requires validation of VPN authentication and other compensating controls. |
| Vendor load test — 203.0.113.0/24 | **HIGH** | Hosting provider range trusted since March 2023 without established ongoing business justification; suspicious activity originated here (S2 and S6). |

**Trusted location assessment complete.**

### Conditional Access policy assessment

| Policy | State | Risk | Finding / rationale |
|---|---|---|---|
| CA01 — Require MFA for everyone | On | **HIGH** | Excessive account and trusted location exclusions undermine the primary MFA policy; S1, S3 and S5 demonstrate successful password-only or no-MFA authentication. Legitimate emergency exceptions remain necessary. Any-method MFA also leaves residual phishing exposure, addressed separately under CA03 and the bonus. |
| CA02 — Block legacy authentication | Report-only | **HIGH** | Unenforced since March 3, 2026; S2 confirms a successful legacy sign-in that the policy would have blocked. Printer dependencies must be addressed before enforcement. |
| CA03 — Phishing-resistant MFA for admins | On | **HIGH** | Seven privileged administrators across Privileged Role Administrator, Exchange Administrator and Intune Administrator roles are outside scope; S4 demonstrates SMS MFA for an Exchange Administrator. Immediate controlled remediation is warranted. |
| CA04 — Block sign-ins outside US and UK | On | **MEDIUM** | Broad group and trusted location exclusions undermine geographic restriction. The additional weakness is rated Medium as a supplementary control; the suspicious CEO sign-in and unverified hosting range are separately rated High. |
| CA05 — Block high-risk sign-ins | On | **HIGH** | All 14 excluded accounts bypass the policy even when Entra detects high sign-in risk. The two emergency accounts need a deliberate exception to prevent lockout during an incident; that does not justify blanket exclusions for other identities. The risk classifications of the supplied sign-ins are not known. |
| CA06 — Managed device requirement for patient portal admins | Off | **MEDIUM** | Disabled since creation in June; the portal admin console lacks enforcement of this device requirement. Scope is limited to portal administrators and no suspicious unmanaged-device activity is supplied. Validate compensating controls; escalate to High if inadequate controls or suspicious access are identified. |

**Policy assessment complete:** 4 High and 2 Medium. CA06 was revised from High to Medium pending validation of compensating controls. Ratings reflect current evidence and may change if investigation reveals additional exposure. Account-level and policy-level findings describe overlapping exposures and should not be counted as independent incidents.

## Deliverable 2 — Sign-in investigation and triage

| Priority | Sign-in | Risk / urgency | Immediate response |
|---|---|---|---|
| 1 | S1 — CEO | Critical; immediate | Verify sign-in legitimacy with the CEO through a trusted channel, investigate the conflicting location and preserve relevant logs. Contain unauthorized access if indicated, including revoking sessions and securing the account. |
| 2 | S2 — Legacy authentication | High; immediate investigation | Investigate the 41-account activity and successful svc-scanner authentication. Validate who initiated it, its origin and timing, the account's business purpose, operational dependencies and continuity impact before deciding on containment. A successful authentication is not proof of compromise. |
| 3 | S3 — Sales | High; urgent | Validate the password-only sign-in with the user, review location and device evidence, investigate potential compromise and contain unauthorized access if indicated. |
| 4 | S4 — Exchange Administrator | Control weakness; follow-up | The home sign-in using SMS MFA is not suspicious on the supplied evidence. Review authentication strength and extend phishing-resistant MFA to this privileged role. |
| 5 | S6 — Former contractor | Low investigation priority | The account is already disabled; no immediate containment is required. Review the failed activity in the context of the suspicious hosting-provider range, confirm whether the contractor is expected to return, and complete deprovisioning if no longer required. |
| 6 | S5 — Billing | Apparently benign sign-in; high policy risk | The office browser sign-in is consistent with the current policy configuration. No immediate incident response is warranted absent additional suspicious evidence. Remediate the trusted-location MFA bypass through controlled change. |

**Investigate today:** S1, S2 and S3, in that order. **Apparently legitimate sign-ins:** S4 and S5; both expose control weaknesses requiring remediation. S6 was blocked because the account was disabled and requires lower-priority follow-up, not immediate containment. No compromise is presumed confirmed.

## Deliverable 3 — Exclusions done right

| Accounts | Disposition | Replacement controls / justification |
|---|---|---|
| breakglass-01, breakglass-02 | Retain | Emergency access only. Retain explicit exclusions from CA01, CA03, CA04 and CA05 to avoid emergency lockout, with credential safeguards, monitoring and periodic testing. CA02 remains applicable. |
| svc-scanner, svc-legacyapp, svc-teams-room-1, svc-teams-room-2, svc-backup365 | Conditional retention | Validate dependencies and authentication methods. Replace blanket exclusions with narrowly scoped, documented exceptions or suitable alternative non-interactive authentication where supported. |
| d.whitfield | Remove | Travel does not justify bypassing MFA. Validate a suitable MFA method and enforce it. |
| j.lee, k.osei, p.ramos | Remove | Resolve MFA difficulties using approved alternative methods before removing exclusions. |
| c.nguyen-ext | Remove | Maintain disabled status, confirm contractor status, and deprovision if no longer required, subject to retention requirements. |
| test.user1, test.user2 | Disable and remove exclusions pending validation | Disable both accounts and remove their blanket exclusions until ownership and business need are verified. Re-enable only for approved testing with restricted permissions, a designated owner, narrowly scoped controls and an expiration date. |

**Exclusion governance:** Every exception must have a documented business justification, designated owner, formal approval, minimum necessary scope, compensating controls, periodic review and an expiration date where applicable.

## Deliverable 4 — Safe change plan

Use a risk-based combination of immediate remediation for urgent security exposures and phased implementation for changes affecting business-critical services.

| Required change | Validation and implementation |
|---|---|
| Enable CA02 — block legacy authentication | Review legacy authentication and report-only logs, identify scanner and other service dependencies, and test alternative authentication with business owners. CA02 applies to all users with no exclusions: before full enforcement, migrate svc-scanner off legacy IMAP/SMTP and verify scan-to-email functionality. If migration cannot be completed first, approve a narrowly scoped, time-limited svc-scanner exception on CA02 with compensating controls and a migration deadline. Resolve other legitimate legacy dependencies, pilot enforcement, verify functionality and then enable CA02 for its intended scope. |
| Remove 203.0.113.0/24 from Trusted IPs | Identify any affected legitimate services using sign-in logs, simulate the impact of removing trust under the applicable policies, test with pilot users and remove the trusted designation. Verify that affected sign-ins receive the intended controls. |
| Remove CEO and Sales MFA exclusions | Validate MFA enrollment and suitable alternative methods, notify affected users, test sign-ins and remove the exclusions. Verify successful MFA and continued legitimate business access. |

**Testing tools:** Conditional Access What If, Entra sign-in logs, report-only mode and pilot groups.

**Implementation workflow:** Validate → Test → Implement → Verify.

**Rollback:** Restore the previous policy configuration if unacceptable operational disruption occurs, subject to security approval and appropriate compensating controls.

## Deliverable 5 — CIO communication

No. Our assessment has identified significant gaps in MFA coverage, including 14 excluded accounts, an unjustified trusted hosting-provider IP range, and an unenforced legacy authentication policy.

Our immediate priorities are investigating the suspicious CEO sign-in, the legacy authentication attempts targeting 41 accounts, including a successful scanner service account sign-in, and the password-only Sales sign-in.

We will remove unjustified MFA exemptions, revoke trust in the hosting-provider IP range, and enforce legacy authentication restrictions after validating critical service dependencies.

We will stage and validate changes based on urgency and business impact to minimize operational disruption, protect critical services, and maintain business continuity.

## Bonus — Phishing-resistant MFA

We recommend extending CA03 to the entire organization through a phased rollout, prioritizing privileged and high-risk users. Phishing-resistant MFA methods, such as passkeys and security keys, bind authentication to the legitimate website, making fraudulent sign-in pages and associated session theft significantly harder.

*Fictional case study for professional development through Control + Alt + Defend. Not a production assessment.*
