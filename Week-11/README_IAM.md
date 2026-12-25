# Week 11 — IAM: The Sign-In Rules Nobody Checked

**Organization:** Northwind Health (simulated case study)  
**Scenario date:** December 21, 2026  
**Last updated:** December 25, 2026  
**Status:** Work in progress — Deliverable 1 complete; subsequent deliverables pending.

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
| j.lee | **MEDIUM** | Password-only sign-in (S3); validate expected location, device, user recognition and the original MFA issue; escalate if compromise is indicated. |
| k.osei | **MEDIUM** | Validate employment, account status, recent activity and continued need for the MFA exception. No sign-in evidence supplied for this account. |
| p.ramos | **MEDIUM** | Validate employment, account status, recent activity and continued need for the MFA exception. No sign-in evidence supplied for this account. |
| c.nguyen-ext | **MEDIUM** | Disabled former contractor remains in the exclusions group; failed sign-in from suspicious vendor range (S6). Investigation priority is high; validate full deprovisioning and remove stale access after preserving evidence. |
| test.user1 | **HIGH** | Enabled test identity with unverified owner and business need, password last changed in 2024 and broad policy exclusions. |
| test.user2 | **HIGH** | Same exposure as test.user1; owner and continuing business need must be established. |

**Account assessment complete:** 4 High, 8 Medium and 2 Low concern. The two emergency access exclusions are accepted in principle, not recorded as security findings in themselves. Service and device identities have legitimate functions but this does not establish a need for blanket policy exclusions. Containment of active employee accounts should be proportionate to evidence; do not automatically suspend employees without validation.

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
| CA05 — Block high-risk sign-ins | On | **HIGH** | All 14 excluded accounts bypass the policy even when Entra detects high sign-in risk. Legitimate emergency exceptions do not justify blanket exclusions. The risk classifications of the supplied sign-ins are not known. |
| CA06 — Managed device requirement for patient portal admins | Off | **MEDIUM** | Disabled since creation in June; the portal admin console lacks enforcement of this device requirement. Scope is limited to portal administrators and no suspicious unmanaged-device activity is supplied. Validate compensating controls; escalate to High if inadequate controls or suspicious access are identified. |

**Policy assessment complete:** 4 High and 2 Medium. CA06 was revised from High to Medium pending validation of compensating controls. Ratings reflect current evidence and may change if investigation reveals additional exposure. Account-level and policy-level findings describe overlapping exposures and should not be counted as independent incidents.

## Remaining deliverables

- Deliverable 2 — Sign-in investigation and triage: Pending final prioritization and immediate response decisions.
- Deliverable 3 — Exclusions governance: Pending.
- Deliverable 4 — Safe change plan: Pending.
- Deliverable 5 — CIO message (maximum 120 words): Pending.
- Bonus — Phishing-resistant MFA and session theft: Pending.

*Fictional case study for professional development through Control + Alt + Defend. Not a production assessment.*
