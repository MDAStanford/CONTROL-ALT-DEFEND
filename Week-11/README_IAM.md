# Week 11 — IAM: The Sign-In Rules Nobody Checked

**Organization:** Northwind Health (simulated case study) · **Scenario date:** December 21, 2026 · **Last updated:** December 26, 2026

**Type:** Fictional case study for professional development through Control + Alt + Defend; not a production assessment.

## Executive summary

The assessment found material gaps in Northwind Health's Conditional Access coverage. MFA is not consistently enforced: policy exclusions, trusted network locations and report-only or disabled policies leave exposure across user, service and privileged accounts. The evidence supports urgent investigation and controlled remediation; it does **not** establish that any account was compromised.

| Assessment area | Current assessment |
|---|---|
| Excluded accounts | 5 High, 7 Medium and 2 Low concern. The two emergency access accounts are accepted in principle; their safeguards still need validation. |
| Conditional Access policies | 4 High and 2 Medium. Findings overlap with account and location exposures and should not be counted as separate incidents. |
| Sign-in evidence | S1, S2, S3 and S5 merit prompt investigation or remediation. S4 and S6 warrant follow-up, but not immediate incident response on the evidence supplied. |

### Decisions and priorities

1. **Investigate the highest-concern sign-ins first.** Verify the CEO sign-in (S1) through a trusted channel, investigate the legacy-authentication activity and successful `svc-scanner` sign-in (S2), and validate the Sales password-only sign-in (S3). Preserve relevant logs; contain access if unauthorized activity is indicated.
2. **Close demonstrated MFA bypasses.** Validate the office sign-in without MFA (S5), then remove the office network's MFA bypass through a tested policy change. Validate MFA enrollment and suitable methods before removing the CEO and Sales exclusions.
3. **Reduce privileged and legacy-authentication exposure.** Extend phishing-resistant MFA to the seven privileged administrators outside CA03's current scope. Pilot CA02 enforcement only after identifying and testing scanner, printer and other service dependencies.
4. **Govern exceptions and trusted locations.** Retain emergency access only with validated safeguards; narrow or remove other exclusions based on business need. Investigate and remove the vendor load-test range from trusted locations after impact testing.

### Implementation approach

Use **Validate → Test → Implement → Verify**. Start with evidence preservation and identity validation; pilot policy changes with affected users and service owners; verify intended authentication and business function. Roll back only for unacceptable operational disruption, with security approval and compensating controls. Do not automatically suspend active employees or block business-critical services without validating the evidence and impact.

**Detailed evidence, disposition rationale, triage and change steps are in the appendices below.**

## Appendix A — Conditional Access gap assessment

The objective is to validate the claim that MFA is enforced everywhere and identify gaps without disrupting legitimate business operations. Ratings reflect the current evidence and remain subject to investigation. No compromise is presumed confirmed.

### Excluded-account assessment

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
| CA05 — Block high-risk sign-ins | On | **HIGH** | All 14 excluded accounts bypass the policy even when Entra detects high sign-in risk. Legitimate emergency exceptions do not justify blanket exclusions. The risk classifications of the supplied sign-ins are not known. |
| CA06 — Managed device requirement for patient portal admins | Off | **MEDIUM** | Disabled since creation in June; the portal admin console lacks enforcement of this device requirement. Scope is limited to portal administrators and no suspicious unmanaged-device activity is supplied. Validate compensating controls; escalate to High if inadequate controls or suspicious access are identified. |

**Policy assessment complete:** 4 High and 2 Medium. CA06 was revised from High to Medium pending validation of compensating controls. Ratings reflect current evidence and may change if investigation reveals additional exposure. Account-level and policy-level findings describe overlapping exposures and should not be counted as independent incidents.

## Appendix B — Sign-in investigation and triage

| Priority | Sign-in | Risk / urgency | Immediate response |
|---|---|---|---|
| 1 | S1 — CEO | Critical; immediate | Verify sign-in legitimacy with the CEO through a trusted channel, investigate the conflicting location and preserve relevant logs. Contain unauthorized access if indicated, including revoking sessions and securing the account. |
| 2 | S2 — Legacy authentication | High; immediate investigation | Investigate the 41-account activity and successful svc-scanner authentication. Validate who initiated it, its origin and timing, the account's business purpose, operational dependencies and continuity impact before deciding on containment. A successful authentication is not proof of compromise. |
| 3 | S3 — Sales | High; urgent | Validate the password-only sign-in with the user, review location and device evidence, investigate potential compromise and contain unauthorized access if indicated. |
| 4 | S5 — Billing | High; prompt | Investigate the office sign-in without MFA and verify legitimate activity and authentication controls. Remediate the trusted-location MFA bypass through controlled change. |
| 5 | S4 — Exchange Administrator | Lower immediate concern; follow-up | No immediate incident response warranted on the supplied evidence. Review the use of SMS MFA and extend phishing-resistant coverage to this role. |
| 6 | S6 — Former contractor | Low investigation priority | The account is already disabled; no immediate containment is required. Review the failed activity, confirm whether the contractor is expected to return, and complete deprovisioning if no longer required. |

S4 and S6 do not warrant immediate incident response based on the available evidence, although both warrant follow-up. No compromise is presumed confirmed.

## Appendix C — Exclusion disposition and governance

| Accounts | Disposition | Replacement controls / justification |
|---|---|---|
| breakglass-01, breakglass-02 | Retain | Emergency access only, with credential safeguards, monitoring and periodic testing. |
| svc-scanner, svc-legacyapp, svc-teams-room-1, svc-teams-room-2, svc-backup365 | Conditional retention | Validate dependencies and authentication methods. Replace blanket exclusions with narrowly scoped, documented exceptions or suitable alternative non-interactive authentication where supported. |
| d.whitfield | Remove | Travel does not justify bypassing MFA. Validate a suitable MFA method and enforce it. |
| j.lee, k.osei, p.ramos | Remove | Resolve MFA difficulties using approved alternative methods before removing exclusions. |
| c.nguyen-ext | Remove | Maintain disabled status, confirm contractor status, and deprovision if no longer required, subject to retention requirements. |
| test.user1, test.user2 | Conditional retention | Require documented testing needs, restricted permissions, a designated owner and an expiration date; remove exclusions when testing ends. |

**Exclusion governance:** Every exception must have a documented business justification, designated owner, formal approval, minimum necessary scope, compensating controls, periodic review and an expiration date where applicable.

## Appendix D — Safe change plan

Use a risk-based combination of immediate remediation for urgent security exposures and phased implementation for changes affecting business-critical services.

| Required change | Validation and implementation |
|---|---|
| Enable CA02 — block legacy authentication | Review legacy authentication and report-only logs, identify scanner and other service dependencies, and test alternative authentication with the business owners. Pilot enforcement and validate scan-to-email functionality before switching on the policy for all users. |
| Remove 203.0.113.0/24 from Trusted IPs | Identify any affected legitimate services using sign-in logs, simulate the impact of removing trust under the applicable policies, test with pilot users and remove the trusted designation. Verify that affected sign-ins receive the intended controls. |
| Remove CEO and Sales MFA exclusions | Validate MFA enrollment and suitable alternative methods, notify affected users, test sign-ins and remove the exclusions. Verify successful MFA and continued legitimate business access. |

**Testing tools:** Conditional Access What If, Entra sign-in logs, report-only mode and pilot groups.

**Implementation workflow:** Validate → Test → Implement → Verify.

**Rollback:** Restore the previous policy configuration if unacceptable operational disruption occurs, subject to security approval and appropriate compensating controls.

## Appendix E — Stakeholder-ready communication

Our assessment has identified gaps in MFA coverage, presenting an opportunity to reduce our attack surface and strengthen our overall security posture. We have identified and prioritized risks and developed a remediation plan based on urgency and business impact. We will stage and validate changes to minimize operational disruption and maintain business continuity.

## Appendix F — Phishing-resistant MFA recommendation

We recommend extending CA03 to the entire organization through a phased rollout, prioritizing privileged and high-risk users. Phishing-resistant MFA methods, such as passkeys and security keys, bind authentication to the legitimate website, making fraudulent sign-in pages and associated session theft significantly harder.
